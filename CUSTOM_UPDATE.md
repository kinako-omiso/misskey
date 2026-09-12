# dopa カスタム版の更新手順

公式更新の統合・検証はローカルで行い、VPS は検証済みの fork ブランチを取得する。
今回の対象は `custom-2026.9.0`。`origin` は `kinako-omiso/misskey`、
`upstream` は `misskey-dev/misskey`。VPS 上で公式ブランチへ直接 pull/rebase しない。

## ローカルでの公式更新

次回は作業ツリーが clean であることを確認し、現在のカスタムブランチから
新しいリリース用ブランチを作る。バックアップブランチはそのまま残す。

```bash
git status
git fetch origin
git fetch upstream
# <次のバージョン> は実際に更新するリリースに置き換える
git switch custom-2026.9.0
git switch -c custom-<次のバージョン>
git rebase <公式リリースタグまたは確認済みのupstream/master>
```

rebase の競合では `ours` / Current が更新先の公式版、`theirs` / Incoming が
再適用するカスタムコミットを指す。エディターの表示ラベルだけでなくコミットも確認する。
`MkNote.vue` と `use-note.ts` は公式側を基本に、以下だけを再移植する。

- 通常のリアクションボタンの左隣の dopa ボタン。
- `dopa_dark.png` / `dopa_light.png` によるテーマ別の未選択画像、選択時の dopa 絵文字。
- `toggleCustomReaction` とその公開・呼び出し。ログイン確認、ノート購読、追加／解除。
- `.gitignore` の `fluent-emojis/`。

公式側のミュート処理、メディアの props、リアクション API、導出値の扱いは古い版へ戻さない。
2026.9.0 の `pleaseLoginContext` は通常のオブジェクトなので `.value` は不要。

検証には package.json 指定の pnpm を使用する。

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm --filter frontend typecheck
pnpm --filter frontend test test/unit/note.test.ts
node scripts/check-shipping.mjs --base upstream/master
git diff --check
git add packages/frontend/src/components/MkNote.vue packages/frontend/src/composables/use-note.ts
git rebase --continue
git status
git log --oneline --decorate -5
git push -u origin custom-<次のバージョン>
```

エラーが出たらその段階で止まり、原因を確認する。push は検証後に行い、force-push は使わない。
既存テストだけでは dopa の操作は検証できないため、実画面でも以下を確認する。

- ライト／ダーク両テーマでボタンが表示される。
- dopa の追加・解除が表示と一致し、通常の「＋」も動く。
- ほかのリアクションからの切り替え、リノート内のノート、リアルタイム更新を無効にした状態。
- 「いいねのみ」のノートではサーバー側の受け入れ制限に従う。

## VPS への初回反映・以後の更新

この手順は systemd で運用する `/home/misskey/misskey` 向け。
サービス名、バックアップ方法、Node.js の対応バージョンを実機で確認してから実行する。
サービス名や DB 名は環境依存のため、以下では固定しない。

1. `misskey` ユーザーで `git status` を確認する。以前試した rebase が継続中なら、
   その試行を破棄してよいことと、カスタム変更がバックアップブランチにあることを確認して
   `git rebase --abort` する。それ以外の未保存変更があれば退避してから進める。
2. `git remote -v` で `origin` が自分の fork であることを確認する。
3. 管理者として対象の Misskey サービスを停止する。停止できたことを確認する。
4. DB の復元可能なバックアップと `.config`、ローカル保存の `files/` を退避する。
   外部オブジェクトストレージを使用している場合はそちらの保護も確認する。
   バックアップには更新前の `git rev-parse HEAD` を記録する。バックアップを確認できるまで進めない。
5. 所有者を確認し、必要なら管理者で次を実行する。リポジトリ全体への再帰的変更なので
   対象パスが正しいことを確認する。アクセス権を `777` にする必要はない。

```bash
chown -R misskey:misskey /home/misskey/misskey
```

6. `misskey` ユーザーのログイン環境で、以下をひとまとまりで実行する。
   通常運用の `.config/default.yml` を使う例。別の設定を使用するサービスでは、
   `MISSKEY_CONFIG_YML` と下記の設定ファイル検査を実際のサービス設定に合わせる。

```bash
bash <<'BASH'
set -euo pipefail
cd /home/misskey/misskey
test "$(id -un)" = misskey
test -z "$(git status --porcelain)"
test ! -d "$(git rev-parse --git-path rebase-merge)"
test ! -d "$(git rev-parse --git-path rebase-apply)"
test ! -f "$(git rev-parse --git-path MERGE_HEAD)"
test -s .config/default.yml
test -z "${MISSKEY_CONFIG_YML:-}"
test "${NODE_ENV:-production}" != test

git fetch origin
if git show-ref --verify --quiet refs/heads/custom-2026.9.0; then
    git switch custom-2026.9.0
else
    git switch --track -c custom-2026.9.0 origin/custom-2026.9.0
fi
git merge --ff-only origin/custom-2026.9.0
# VPS 独自の未公開コミットがあれば停止する。
test "$(git rev-parse HEAD)" = "$(git rev-parse origin/custom-2026.9.0)"

pnpm install --frozen-lockfile
pnpm build
test -s packages/backend/built/config.js
test -s packages/backend/built/entry.js
pnpm migrate
git log -1 --oneline
echo 'ビルドとmigrationが完了しました。サービスの起動と動作確認へ進めます。'
BASH
```

`set -euo pipefail` により fetch、統合、install、build の失敗後に migration へ進まない。
失敗時はサービスを停止したまま原因を修正する。Xserver の `update_misskey` を重ねて実行しない。
次回は上のブランチ名を検証済みの新しいブランチ名へ置き換える。

7. 上のブロックが成功した場合だけ、管理者として確認済みのサービスを起動する。
   `systemctl status <サービス名>` と `journalctl -u <サービス名> -n 100 --no-pager`、
   ブラウザーでログイン・タイムライン・dopa の追加／解除を確認する。

migration 後に問題が発生した場合、コードだけ古い版へ戻して起動しない。
新しい DB スキーマとの互換性を確認するか、サービス停止のまま更新前の DB バックアップと
対応するコード・設定・ファイルを組にして復元する。未確認の `pnpm revert` は実行しない。
