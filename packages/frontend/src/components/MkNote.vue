<!--
SPDX-FileCopyrightText: syuilo and misskey-project
SPDX-License-Identifier: AGPL-3.0-only
-->

<template>
<div
	v-if="!hardMuted && !hideByPlugin && muted === false"
	ref="rootEl"
	v-hotkey="keymap"
	:class="[$style.root, { [$style.showActionsOnlyHover]: prefer.s.showNoteActionsOnlyHover, [$style.skipRender]: prefer.s.skipNoteRender }]"
	tabindex="0"
>
	<MkNoteSub v-if="appearNote.replyId && !renoteCollapsed" :note="appearNote?.reply ?? null" :class="$style.replyTo"/>
	<div v-if="pinned" :class="$style.tip"><i class="ti ti-pin"></i> {{ i18n.ts.pinnedNote }}</div>
	<div v-if="isRenote" :class="$style.renote">
		<div v-if="note.channel" :class="$style.colorBar" :style="{ background: note.channel.color }"></div>
		<MkAvatar :class="$style.renoteAvatar" :user="note.user" link preview/>
		<i class="ti ti-repeat" style="margin-right: 4px;"></i>
		<I18n :src="i18n.ts.renotedBy" tag="span" :class="$style.renoteText">
			<template #user>
				<MkA v-user-preview="note.userId" :class="$style.renoteUserName" :to="userPage(note.user)">
					<MkUserName :user="note.user"/>
				</MkA>
			</template>
		</I18n>
		<div :class="$style.renoteInfo">
			<button ref="renoteTime" :class="$style.renoteTime" class="_button" @mousedown.prevent="showRenoteMenu()">
				<i class="ti ti-dots" :class="$style.renoteMenu"></i>
				<MkTime :time="note.createdAt"/>
			</button>
			<span v-if="note.visibility !== 'public'" style="margin-left: 0.5em;" :title="i18n.ts._visibility[note.visibility]">
				<i v-if="note.visibility === 'home'" class="ti ti-home"></i>
				<i v-else-if="note.visibility === 'followers'" class="ti ti-lock"></i>
				<i v-else-if="note.visibility === 'specified'" ref="specified" class="ti ti-mail"></i>
			</span>
			<span v-if="note.localOnly" style="margin-left: 0.5em;" :title="i18n.ts._visibility['disableFederation']"><i class="ti ti-rocket-off"></i></span>
			<span v-if="note.channel" style="margin-left: 0.5em;" :title="note.channel.name"><i class="ti ti-device-tv"></i></span>
		</div>
	</div>
	<div v-if="isRenote && note.renote == null" :class="$style.deleted">
		{{ i18n.ts.deletedNote }}
	</div>
	<div v-else-if="renoteCollapsed" :class="$style.collapsedRenoteTarget">
		<MkAvatar :class="$style.collapsedRenoteTargetAvatar" :user="appearNote.user" link preview/>
		<Mfm :text="getNoteSummary(appearNote)" :plain="true" :nowrap="true" :author="appearNote.user" :nyaize="'respect'" :class="$style.collapsedRenoteTargetText" @click="renoteCollapsed = false"/>
	</div>
	<article v-else :class="$style.article" @contextmenu.stop="onContextmenu">
		<div v-if="appearNote.channel" :class="$style.colorBar" :style="{ background: appearNote.channel.color }"></div>
		<MkAvatar :class="[$style.avatar, prefer.s.useStickyIcons ? $style.useSticky : null]" :user="appearNote.user" :link="!mock" :preview="!mock"/>
		<div :class="$style.main">
			<MkNoteHeader :note="appearNote" :mini="true"/>
			<MkInstanceTicker v-if="showTicker" :host="appearNote.user.host" :instance="appearNote.user.instance"/>
			<div style="container-type: inline-size;">
				<p v-if="appearNote.cw != null" :class="$style.cw">
					<Mfm
						v-if="appearNote.cw != ''"
						:text="appearNote.cw"
						:author="appearNote.user"
						:nyaize="'respect'"
						:enableEmojiMenu="true"
						:enableEmojiMenuReaction="true"
					/>
					<MkCwButton v-model="showContent" :text="appearNote.text" :renote="appearNote.renote" :files="appearNote.files" :poll="appearNote.poll" style="margin: 4px 0;"/>
				</p>
				<div v-show="appearNote.cw == null || showContent" :class="[{ [$style.contentCollapsed]: collapsed }]">
					<div :class="$style.text">
						<span v-if="appearNote.isHidden" style="opacity: 0.5">({{ i18n.ts.private }})</span>
						<MkA v-if="appearNote.replyId" :class="$style.replyIcon" :to="`/notes/${appearNote.replyId}`"><i class="ti ti-arrow-back-up"></i></MkA>
						<Mfm
							v-if="appearNote.text"
							:parsedNodes="parsed"
							:text="appearNote.text"
							:author="appearNote.user"
							:nyaize="'respect'"
							:emojiUrls="appearNote.emojis"
							:enableEmojiMenu="true"
							:enableEmojiMenuReaction="true"
							class="_selectable"
						/>
						<div v-if="translating || translation" :class="$style.translation">
							<MkLoading v-if="translating" mini/>
							<div v-else-if="translation">
								<b>{{ i18n.tsx.translatedFrom({ x: translation.sourceLang }) }}: </b>
								<Mfm :text="translation.text" :author="appearNote.user" :nyaize="'respect'" :emojiUrls="appearNote.emojis" class="_selectable"/>
							</div>
						</div>
					</div>
					<div v-if="appearNote.files && appearNote.files.length > 0" style="margin-top: 8px;">
						<MkMediaList ref="galleryEl" :mediaList="appearNote.files"/>
					</div>
					<MkPoll
						v-if="appearNote.poll"
						:noteId="appearNote.id"
						:multiple="appearNote.poll.multiple"
						:expiresAt="appearNote.poll.expiresAt"
						:choices="$appearNote.pollChoices"
						:author="appearNote.user"
						:emojiUrls="appearNote.emojis"
						:class="$style.poll"
					/>
					<div v-if="isEnabledUrlPreview">
						<MkUrlPreview v-for="url in urls" :key="url" :url="url" :compact="true" :detail="false" :class="$style.urlPreview"/>
					</div>
					<div v-if="appearNote.renoteId" :class="$style.quote"><MkNoteSimple :note="appearNote?.renote ?? null" :class="$style.quoteNote"/></div>
					<button v-if="isLong && collapsed" :class="$style.collapsed" class="_button" @click="collapsed = false">
						<span :class="$style.collapsedLabel">{{ i18n.ts.showMore }}</span>
					</button>
					<button v-else-if="isLong && !collapsed" :class="$style.showLess" class="_button" @click="collapsed = true">
						<span :class="$style.showLessLabel">{{ i18n.ts.showLess }}</span>
					</button>
				</div>
				<MkA v-if="appearNote.channel && !inChannel" :class="$style.channel" :to="`/channels/${appearNote.channel.id}`"><i class="ti ti-device-tv"></i> {{ appearNote.channel.name }}</MkA>
			</div>
			<MkReactionsViewer
				v-if="appearNote.reactionAcceptance !== 'likeOnly'"
				style="margin-top: 6px;"
				:reactions="$appearNote.reactions"
				:reactionEmojis="$appearNote.reactionEmojis"
				:myReaction="$appearNote.myReaction"
				:noteId="appearNote.id"
				:maxNumber="16"
				@mockUpdateMyReaction="emitUpdReaction"
			>
				<template #more>
					<MkA :to="`/notes/${appearNote.id}/reactions`" :class="[$style.reactionOmitted]">{{ i18n.ts.more }}</MkA>
				</template>
			</MkReactionsViewer>
			<footer :class="$style.footer">
				<button :class="$style.footerButton" class="_button" @click="reply()">
					<i class="ti ti-arrow-back-up"></i>
					<p v-if="appearNote.repliesCount > 0" :class="$style.footerButtonCount">{{ number(appearNote.repliesCount) }}</p>
				</button>
				<button
					v-if="canRenote"
					ref="renoteButton"
					:class="$style.footerButton"
					class="_button"
					@mousedown.prevent="renote()"
				>
					<i class="ti ti-repeat"></i>
					<p v-if="appearNote.renoteCount > 0" :class="$style.footerButtonCount">{{ number(appearNote.renoteCount) }}</p>
				</button>

				<button v-else :class="$style.footerButton" class="_button" disabled>
					<i class="ti ti-ban"></i>
				</button>
				<button
					:class="[$style.footerButton, { [$style.reacted]: appearNote.myReaction === ':dopa:' }]"
					class="_button"
					@click.prevent="toggleCustomReaction(':dopa:')"
				>
					<MkCustomEmoji
						v-if="appearNote.myReaction === ':dopa:'"
						name="dopa"
						style="height: 1.2em; vertical-align: middle;"
					/>
					<svg
						v-else
						:class="$style.customSvgIcon"
						xmlns="http://www.w3.org/2000/svg"
						viewBox="0 0 1017 1024"
					>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M176.500000,1024.500000 C178.062363,1024.525757 179.195145,1024.678589 180.116074,1022.550232 C184.007431,1013.556335 185.599518,1004.123474 187.158173,994.525696 C189.293182,981.378662 189.352478,968.141174 189.223877,955.002686 C189.105057,942.860962 189.944717,930.644531 188.147995,918.478149 C187.253525,912.421448 187.404495,906.143127 187.194794,899.993347 C186.675903,884.776062 184.836517,869.676697 183.820251,854.512024 C182.747421,838.503418 181.037216,822.527222 179.955978,806.502991 C178.819244,789.656372 177.207321,772.842041 176.041321,755.997131 C175.165558,743.344910 174.719711,730.663635 173.986740,718.000793 C173.041122,701.664307 171.941010,685.336609 171.020798,668.998840 C170.410965,658.171692 170.017670,647.332458 169.496216,636.500183 C168.509323,615.999573 167.481201,595.500916 166.512802,574.999390 C166.261063,569.670105 166.119553,564.334290 166.008698,558.999817 C165.652039,541.833618 165.382706,524.665527 164.980743,507.500458 C164.754303,497.831299 164.322083,488.167023 164.008484,478.499725 C163.936539,476.281433 163.805130,474.034119 165.207047,471.841919 C173.889740,472.238953 180.695801,477.042328 186.962540,482.542694 C209.160675,502.026306 225.264618,526.247192 240.001984,551.498840 C255.139618,577.436401 267.170441,604.912537 280.069458,631.966858 C288.174683,648.966675 296.364288,665.991394 308.022797,680.982300 C312.343933,686.538574 317.354218,691.418701 323.500549,694.999023 C330.836121,699.272156 340.244019,697.875366 346.533081,692.035645 C355.466980,683.740051 358.366974,672.658447 360.948822,661.488159 C364.984619,644.027039 364.576111,626.192871 363.784485,608.509644 C363.244995,596.459167 361.241669,584.384644 358.862335,572.527649 C355.474182,555.643433 349.793854,539.426880 342.007629,523.996155 C324.326416,488.955322 296.957306,464.206757 261.502502,447.994507 C238.169968,437.325317 213.412613,431.423523 188.506546,425.970093 C181.796646,424.500885 175.181259,422.604980 168.494781,421.022064 C164.174103,419.999207 162.586472,417.513641 162.402786,413.003967 C161.439056,389.343018 161.260117,365.673431 160.844574,342.002716 C160.522644,323.664215 160.357666,305.326355 160.608322,287.001495 C160.924805,263.863312 162.594727,240.834213 166.827103,217.968002 C169.690125,202.499939 172.643158,186.943634 172.065155,170.997635 C171.546570,156.690552 167.201309,143.709244 160.012558,131.492615 C149.386429,113.434547 136.080338,97.696686 118.930664,85.598282 C109.184906,78.723053 98.472527,73.777206 85.999306,73.949608 C75.601868,74.093315 67.081451,78.914314 59.064816,84.591522 C50.482063,90.669647 43.590034,98.569389 38.024448,107.515213 C33.224060,115.231079 32.983887,122.205383 41.369114,128.183578 C50.073864,134.389587 58.471634,141.273666 64.999252,150.000565 C73.029823,160.736786 76.533844,173.372147 79.977295,186.006195 C83.198616,197.825241 85.184746,209.916946 86.889442,222.015579 C88.122818,230.769058 88.243950,239.674576 89.023483,248.497925 C89.922485,258.673492 91.166679,268.820923 91.925385,279.005554 C92.272850,283.669891 92.363983,288.334991 92.881271,293.013123 C93.668198,300.129639 93.170601,307.399597 94.116928,314.484375 C95.516655,324.963654 95.175865,335.559143 96.879257,346.019653 C97.731140,351.251038 97.327957,356.661041 97.818939,362.016602 C99.036659,375.299438 99.084846,388.685150 100.075996,401.994354 C100.919662,413.322998 101.517860,424.653900 102.143227,435.992096 C102.795914,447.825470 103.500580,459.656128 104.143005,471.492249 C104.866669,484.825378 105.448830,498.161896 106.137276,511.492920 C107.238853,532.823975 108.246910,554.152832 109.109955,575.495544 C109.810867,592.828674 110.284218,610.177002 111.143745,627.492859 C113.608650,677.150146 112.987495,726.827332 112.898796,776.499817 C112.868141,793.667664 112.274834,810.885254 110.815018,827.984192 C109.559860,842.685791 109.647812,857.364014 110.221489,871.991333 C110.738548,885.175476 112.171219,898.367798 113.852905,911.518799 C116.028160,928.529480 118.860443,945.383789 123.053909,961.986389 C127.128288,978.117615 132.206100,993.919678 140.481766,1008.510315 C143.333374,1013.537964 146.769333,1018.093506 150.375580,1022.599548 C151.997620,1024.626343 153.599823,1024.417114 155.500000,1024.500000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M508.500000,886.000000 C511.042664,885.763611 512.839905,884.251526 514.500427,882.500366 C529.876526,866.285156 544.233521,849.166504 558.433594,831.945251 C591.801514,791.477905 623.204224,749.519043 650.906982,704.942200 C667.726440,677.877747 683.353088,650.078613 696.451538,620.978210 C709.009216,593.079163 721.133545,564.985352 733.514343,537.006409 C739.430786,523.636047 745.752136,510.439484 751.423279,496.967712 C756.305481,485.370178 758.881042,473.247131 759.096191,460.501617 C759.614807,429.777649 751.845398,400.947876 739.961731,373.016296 C732.486023,355.445160 723.937134,338.432983 712.530579,322.977448 C705.859314,313.938080 698.632141,305.665497 689.053528,299.417938 C671.633545,288.055847 641.482666,294.354889 631.895386,304.400146 C626.817627,309.720459 627.027954,314.745911 630.580933,319.944672 C635.693176,327.424896 641.723511,334.245087 646.534424,341.978577 C655.198608,355.906189 660.903564,370.869659 664.103088,386.979523 C666.977600,401.452698 666.798584,416.087891 665.687317,430.475861 C664.234497,449.284607 660.947205,467.956177 657.157288,486.532074 C651.313110,515.176697 644.138367,543.422180 636.169006,571.547913 C624.687561,612.068970 611.584717,652.013062 597.012756,691.504700 C583.241089,728.827393 568.048157,765.546509 551.026672,801.512634 C540.838074,823.041199 529.651184,844.024048 517.493286,864.496033 C514.705688,869.189880 511.839325,873.836975 508.997986,878.498779 C506.931610,881.889099 508.141968,886.017090 506.500000,889.500000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M1017.500000,617.500000 C1019.183838,606.542664 1014.776245,596.681030 1012.029663,586.492004 C1002.935547,552.754150 990.499573,520.223450 974.837036,489.081970 C957.600586,454.811249 936.702026,422.754211 913.081726,392.436310 C891.671631,364.955292 867.871460,339.738434 842.386841,316.122070 C831.945129,306.445801 821.329529,296.715363 808.508362,289.984039 C806.271301,288.809540 804.055359,287.923401 801.946533,288.601379 C799.430908,292.561188 802.192200,295.526337 803.594604,298.454681 C808.763000,309.246674 815.411438,319.217041 821.473877,329.515381 C835.596558,353.505646 848.704163,378.024048 860.037598,403.483276 C869.967346,425.789429 879.045776,448.445312 886.891541,471.536865 C899.495361,508.632050 910.208313,546.292603 919.072571,584.483154 C924.247925,606.780518 929.584961,629.025146 934.167358,651.465820 C937.941650,669.949402 941.735535,688.414978 945.075989,706.986328 C948.917053,728.341003 953.444214,749.571960 961.032043,769.988098 C963.977905,777.914307 967.503662,785.580444 972.485962,792.510071 C982.789001,806.840149 998.210876,806.481689 1008.912659,793.428406 C1012.224365,789.388916 1014.997620,784.713440 1017.055664,779.916565 C1018.216064,777.212036 1017.416687,773.666687 1017.500000,770.500000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M290.000000,93.500000 C286.067780,95.509727 285.193207,98.142792 287.556122,102.972549 C290.142883,108.259850 292.957764,113.461647 296.038208,118.476540 C306.282959,135.154785 315.733643,152.265961 323.950256,170.023026 C330.529846,184.242401 336.674286,198.663300 342.996613,213.001495 C345.913635,219.616959 349.683472,225.729324 354.042145,231.467987 C355.091858,232.850067 356.619690,233.892746 358.007599,234.990387 C367.203217,242.262772 373.745331,235.847641 376.850891,225.953201 C379.518829,217.453033 380.697662,208.458817 379.937256,199.505325 C377.605377,172.049133 371.027344,145.784225 350.287628,126.225182 C334.916992,111.729553 316.513062,101.260559 296.062286,94.802757 C294.190002,94.211548 292.115265,94.799606 290.500000,93.500000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M933.500000,64.000000 C913.060181,69.752731 902.748230,85.087494 894.858582,103.439201 C886.023193,123.990707 882.271545,145.402679 880.967468,167.498077 C879.194458,197.535400 882.504517,226.979034 892.142700,255.451706 C898.216675,273.394928 906.336731,290.407623 921.983459,302.521332 C939.679871,316.221832 960.618164,312.609680 974.587402,298.084045 C988.491211,283.626587 994.913757,265.789764 999.439392,246.985413 C1002.950928,232.395035 1004.581787,217.552933 1005.108887,202.503815 C1006.096130,174.319580 1002.547058,146.828430 993.953125,120.015022 C989.635498,106.543739 983.732727,93.640640 974.873047,82.601913 C964.565735,69.759476 951.319702,62.070816 934.000000,64.000000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M936.500000,105.000000 C919.243713,109.831718 912.897827,124.219116 908.192261,139.060959 C901.818420,159.165207 900.647583,179.938187 902.866516,201.014053 C904.362732,215.225861 907.347656,228.901871 913.005066,241.997803 C917.135315,251.558640 922.450684,260.513641 931.574829,265.872650 C944.616150,273.532440 957.582520,269.242279 965.951904,258.960876 C974.573425,248.369751 978.387878,235.725021 981.092285,222.518906 C984.666077,205.067108 985.018555,187.511551 982.841797,170.019684 C980.697815,152.791443 976.699829,135.908218 967.000732,120.999535 C959.941223,110.148224 950.628235,103.530388 937.000000,105.000000"/>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="5" d="M235.500000,185.500000 C231.873947,187.374786 232.799240,189.965408 233.936737,193.023529 C237.457657,202.489227 243.132477,210.782990 248.050430,219.471451 C263.157745,246.161270 275.545990,274.106873 287.000183,302.499939 C290.830688,311.995148 294.557953,321.500702 300.377869,330.082825 C302.310028,332.932007 304.520599,335.335785 307.043274,337.448303 C311.568451,341.237762 317.793732,340.123871 320.964264,334.977966 C324.717926,328.885559 326.070831,322.082611 327.164337,315.025452 C328.549377,306.086792 327.934265,297.291046 326.904297,288.511230 C325.743134,278.613159 323.462372,268.893158 319.998138,259.500671 C314.868317,245.592209 307.762329,232.810699 296.947113,222.555771 C280.481750,206.943359 261.131592,195.672836 240.484055,186.536026 C239.106339,185.926376 237.500000,185.833344 236.000000,185.500000"/>
					</svg>
				</button>
				<button ref="reactButton" :class="$style.footerButton" class="_button" @click="handleToggleReact()">
					<i v-if="appearNote.reactionAcceptance === 'likeOnly' && $appearNote.myReaction != null" class="ti ti-heart-filled" style="color: var(--MI_THEME-love);"></i>
					<i v-else-if="$appearNote.myReaction != null" class="ti ti-minus" style="color: var(--MI_THEME-accent);"></i>
					<i v-else-if="appearNote.reactionAcceptance === 'likeOnly'" class="ti ti-heart"></i>
					<i v-else class="ti ti-plus"></i>
					<p v-if="(appearNote.reactionAcceptance === 'likeOnly' || prefer.s.showReactionsCount) && $appearNote.reactionCount > 0" :class="$style.footerButtonCount">{{ number($appearNote.reactionCount) }}</p>
				</button>
				<button v-if="prefer.s.showClipButtonInNoteFooter" ref="clipButton" :class="$style.footerButton" class="_button" @mousedown.prevent="clip()">
					<i class="ti ti-paperclip"></i>
				</button>
				<button ref="menuButton" :class="$style.footerButton" class="_button" @mousedown.prevent="showMenu()">
					<i class="ti ti-dots"></i>
				</button>
			</footer>
		</div>
	</article>
</div>
<div v-else-if="!hardMuted && !hideByPlugin" :class="$style.muted" @click="muted = false">
	<I18n v-if="muted === 'sensitiveMute'" :src="i18n.ts.userSaysSomethingSensitive" tag="small">
		<template #name>
			<MkA v-user-preview="appearNote.userId" :to="userPage(appearNote.user)">
				<MkUserName :user="appearNote.user"/>
			</MkA>
		</template>
	</I18n>
	<I18n v-else-if="showSoftWordMutedWord !== true" :src="i18n.ts.userSaysSomething" tag="small">
		<template #name>
			<MkA v-user-preview="appearNote.userId" :to="userPage(appearNote.user)">
				<MkUserName :user="appearNote.user"/>
			</MkA>
		</template>
	</I18n>
	<I18n v-else :src="i18n.ts.userSaysSomethingAbout" tag="small">
		<template #name>
			<MkA v-user-preview="appearNote.userId" :to="userPage(appearNote.user)">
				<MkUserName :user="appearNote.user"/>
			</MkA>
		</template>
		<template #word>
			{{ Array.isArray(muted) ? muted.map(words => Array.isArray(words) ? words.join() : words).slice(0, 3).join(' ') : muted }}
		</template>
	</I18n>
</div>
<div v-else>
	<!--
		MkDateSeparatedList uses TransitionGroup which requires single element in the child elements
		so MkNote create empty div instead of no elements
	-->
</div>
</template>

<script lang="ts" setup>
import { inject, ref, useTemplateRef, provide, computed } from 'vue';
import * as Misskey from 'misskey-js';
import type { Ref } from 'vue';
import type { Keymap } from '@/utility/hotkey.js';
import { useNote } from '@/composables/use-note.js';
import { prefer } from '@/preferences.js';
import { i18n } from '@/i18n.js';
import { userPage } from '@/filters/user.js';
import { getNoteSummary } from '@/utility/get-note-summary.js';
import { isEnabledUrlPreview } from '@/utility/url-preview.js';
import { focusPrev, focusNext } from '@/utility/focus.js';
import number from '@/filters/number.js';
import { DI } from '@/di.js';

// コンポーネント外部の依存関係
import MkNoteSub from '@/components/MkNoteSub.vue';
import MkNoteHeader from '@/components/MkNoteHeader.vue';
import MkNoteSimple from '@/components/MkNoteSimple.vue';
import MkReactionsViewer from '@/components/MkReactionsViewer.vue';
import MkMediaList from '@/components/MkMediaList.vue';
import MkCwButton from '@/components/MkCwButton.vue';
import MkPoll from '@/components/MkPoll.vue';
import MkUrlPreview from '@/components/MkUrlPreview.vue';
import MkInstanceTicker from '@/components/MkInstanceTicker.vue';

const props = withDefaults(defineProps<{
	note: Misskey.entities.Note;
	pinned?: boolean;
	mock?: boolean;
	withHardMute?: boolean;
}>(), {
	mock: false,
});

const emit = defineEmits<{
	(ev: 'reaction', emoji: string): void;
	(ev: 'removeReaction', emoji: string): void;
}>();

provide(DI.mock, props.mock);

// 周辺コンテキストのインジェクト
const inTimeline = inject<boolean>('inTimeline', false);
const tl_withSensitive = inject<Ref<boolean>>('tl_withSensitive', ref(true));
const inChannel = inject(DI.inChannel, null);
const currentClip = inject<Ref<Misskey.entities.Clip> | null>('currentClip', null);
const currentAntenna = inject<Ref<Misskey.entities.Antenna | null> | null>('currentAntenna', null);

// Template Refsの定義
const rootEl = useTemplateRef('rootEl');
const menuButton = useTemplateRef('menuButton');
const renoteButton = useTemplateRef('renoteButton');
const renoteTime = useTemplateRef('renoteTime');
const reactButton = useTemplateRef('reactButton');
const clipButton = useTemplateRef('clipButton');
const galleryEl = useTemplateRef('galleryEl');

// コンポーサブルの呼び出し
const {
	note,
	appearNote,
	$appearNote,
	hideByPlugin,
	isRenote,
	showContent,
	translating,
	translation,
	muted,
	hardMuted,
	collapsed,
	renoteCollapsed,
	parsed,
	urls,
	isLong,
	showTicker,
	canRenote,

	renote,
	reply,
	react,
	reactViaMfmEmoji,
	toggleReact,
	onContextmenu,
	showMenu,
	clip,
	showRenoteMenu,
	blur,
	toggleCustomReaction,
} = useNote(props, {
	rootEl,
	menuButton,
	renoteButton,
	renoteTime,
	reactButton,
	clipButton,
}, {
	inTimeline,
	tl_withSensitive,
	inChannel,
	currentClip,
	currentAntenna,
});

// provide
provide(DI.mfmEmojiReactCallback, reactViaMfmEmoji);

// MkNote固有
const showSoftWordMutedWord = computed(() => prefer.s.showSoftWordMutedWord);

function handleToggleReact() {
	toggleReact((reaction) => {
		if ($appearNote.myReaction === reaction) {
			emit('removeReaction', reaction);
		} else {
			emit('reaction', reaction);
			$appearNote.reactions[reaction] = 1;
			$appearNote.reactionCount++;
			$appearNote.myReaction = reaction;
		}
	});
}

function emitUpdReaction(emoji: string, delta: number) {
	if (delta < 0) {
		emit('removeReaction', emoji);
	} else if (delta > 0) {
		emit('reaction', emoji);
	}
}

// キーボードショートカットマップ
const keymap = {
	'r': () => {
		if (renoteCollapsed.value) return;
		reply();
	},
	'e|a|plus': () => {
		if (renoteCollapsed.value) return;
		react();
	},
	'q': () => {
		if (renoteCollapsed.value) return;
		renote();
	},
	'm': () => {
		if (renoteCollapsed.value) return;
		showMenu();
	},
	'c': () => {
		if (renoteCollapsed.value) return;
		if (!prefer.s.showClipButtonInNoteFooter) return;
		clip();
	},
	'o': () => {
		if (renoteCollapsed.value) return;
		galleryEl.value?.openGallery();
	},
	'v|enter': () => {
		if (renoteCollapsed.value) {
			renoteCollapsed.value = false;
		} else if (appearNote.cw != null) {
			showContent.value = !showContent.value;
		} else if (isLong.value) {
			collapsed.value = !collapsed.value;
		}
	},
	'esc': {
		allowRepeat: true,
		callback: () => blur(),
	},
	'up|k|shift+tab': {
		allowRepeat: true,
		callback: () => focusPrev(rootEl.value),
	},
	'down|j|tab': {
		allowRepeat: true,
		callback: () => focusNext(rootEl.value),
	},
} as const satisfies Keymap;
</script>

<style lang="scss" module>
.root {
	position: relative;
	font-size: 1.05em;
	overflow: clip;
	contain: content;

	&:focus-visible {
		outline: none;

		&::after {
			content: "";
			pointer-events: none;
			display: block;
			position: absolute;
			z-index: 10;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			margin: auto;
			width: calc(100% - 8px);
			height: calc(100% - 8px);
			border: dashed 2px var(--MI_THEME-focus);
			border-radius: var(--MI-radius);
			box-sizing: border-box;
		}
	}

	.footer {
		position: relative;
		z-index: 1;
	}

	&:hover > .article > .main > .footer > .footerButton {
		color: var(--MI_THEME-fg);
	}

	&.showActionsOnlyHover {
		.footer {
			visibility: hidden;
			position: absolute;
			top: 12px;
			right: 12px;
			padding: 0 4px;
			margin-bottom: 0 !important;
			background: var(--MI_THEME-popup);
			border-radius: 8px;
			box-shadow: 0px 4px 32px var(--MI_THEME-shadow);
		}

		.footerButton {
			font-size: 90%;

			&:not(:last-child) {
				margin-right: 0;
			}
		}
	}

	&.showActionsOnlyHover:hover {
		.footer {
			visibility: visible;
		}
	}
}

.skipRender {
	// TODO: これが有効だとTransitionGroupでnoteを追加するときに一瞬がくっとなってしまうのをどうにかしたい
	// Transitionが完了するのを待ってからskipRenderを付与すれば解決しそうだけどパフォーマンス的な影響が不明
	content-visibility: auto;
	contain-intrinsic-size: 0 150px;
}

.tip {
	display: flex;
	align-items: center;
	padding: 16px 32px 8px 32px;
	line-height: 24px;
	font-size: 90%;
	white-space: pre;
	color: #d28a3f;
}

.tip + .article {
	padding-top: 8px;
}

.replyTo {
	opacity: 0.7;
	padding-bottom: 0;
}

.renote {
	position: relative;
	display: flex;
	align-items: center;
	padding: 16px 32px 8px 32px;
	line-height: 28px;
	white-space: pre;
	color: var(--MI_THEME-renote);

	& + .article {
		padding-top: 8px;
	}

	> .colorBar {
		height: calc(100% - 6px);
	}
}

.renoteAvatar {
	flex-shrink: 0;
	display: inline-block;
	width: 28px;
	height: 28px;
	margin: 0 8px 0 0;
}

.renoteText {
	overflow: hidden;
	flex-shrink: 1;
	text-overflow: ellipsis;
	white-space: nowrap;
}

.renoteUserName {
	font-weight: bold;
}

.renoteInfo {
	margin-left: auto;
	font-size: 0.9em;
}

.renoteTime {
	flex-shrink: 0;
	color: inherit;
}

.renoteMenu {
	margin-right: 4px;
}

.collapsedRenoteTarget {
	display: flex;
	align-items: center;
	line-height: 28px;
	white-space: pre;
	padding: 0 32px 18px;
}

.collapsedRenoteTargetAvatar {
	flex-shrink: 0;
	display: inline-block;
	width: 28px;
	height: 28px;
	margin: 0 8px 0 0;
}

.collapsedRenoteTargetText {
	overflow: hidden;
	flex-shrink: 1;
	text-overflow: ellipsis;
	white-space: nowrap;
	font-size: 90%;
	opacity: 0.7;
	cursor: pointer;

	&:hover {
		text-decoration: underline;
	}
}

.article {
	position: relative;
	display: flex;
	padding: 28px 32px;
}

.colorBar {
	position: absolute;
	top: 8px;
	left: 8px;
	width: 5px;
	height: calc(100% - 16px);
	border-radius: 999px;
	pointer-events: none;
}

.avatar {
	flex-shrink: 0;
	display: block !important;
	margin: 0 14px 0 0;
	width: 58px;
	height: 58px;

	&.useSticky {
		position: sticky !important;
		top: calc(22px + var(--MI-stickyTop, 0px));
		left: 0;
	}
}

.main {
	flex: 1;
	min-width: 0;
}

.cw {
	cursor: default;
	display: block;
	margin: 0;
	padding: 0;
	overflow-wrap: break-word;
}

.showLess {
	width: 100%;
	margin-top: 14px;
	position: sticky;
	bottom: calc(var(--MI-stickyBottom, 0px) + 14px);
}

.showLessLabel {
	display: inline-block;
	background: var(--MI_THEME-popup);
	padding: 6px 10px;
	font-size: 0.8em;
	border-radius: 999px;
	box-shadow: 0 2px 6px rgb(0 0 0 / 20%);
}

.contentCollapsed {
	position: relative;
	max-height: 9em;
	overflow: clip;
}

.collapsed {
	display: block;
	position: absolute;
	bottom: 0;
	left: 0;
	z-index: 2;
	width: 100%;
	height: 64px;
	background: linear-gradient(0deg, var(--MI_THEME-panel), color(from var(--MI_THEME-panel) srgb r g b / 0));

	&:hover > .collapsedLabel {
		background: var(--MI_THEME-panelHighlight);
	}
}

.collapsedLabel {
	display: inline-block;
	background: var(--MI_THEME-panel);
	padding: 6px 10px;
	font-size: 0.8em;
	border-radius: 999px;
	box-shadow: 0 2px 6px rgb(0 0 0 / 20%);
}

.text {
	overflow-wrap: break-word;
}

.replyIcon {
	color: var(--MI_THEME-accent);
	margin-right: 0.5em;
}

.translation {
	border: solid 0.5px var(--MI_THEME-divider);
	border-radius: var(--MI-radius);
	padding: 12px;
	margin-top: 8px;
}

.urlPreview {
	margin-top: 8px;
}

.poll {
	font-size: 80%;
}

.quote {
	padding: 8px 0;
}

.quoteNote {
	padding: 16px;
	border: dashed 1px var(--MI_THEME-renote);
	border-radius: 8px;
	overflow: clip;
}

.channel {
	opacity: 0.7;
	font-size: 80%;
}

.footer {
	margin-bottom: -14px;
}

.footerButton {
	margin: 0;
	padding: 8px;
	color: color-mix(in srgb, var(--MI_THEME-panel), var(--MI_THEME-fg) 70%); // opacityなど不透明度で表現するとレンダリングパフォーマンスに影響するので通常の色の混合で代用

	&:not(:last-child) {
		margin-right: 28px;
	}

	&:hover {
		color: var(--MI_THEME-fgHighlighted);
	}
}

.footerButtonCount {
	display: inline;
	margin: 0 0 0 8px;
}

@container (max-width: 580px) {
	.root {
		font-size: 0.95em;
	}

	.renote {
		padding: 12px 26px 0 26px;
	}

	.article {
		padding: 24px 26px;
	}

	.avatar {
		width: 50px;
		height: 50px;
	}
}

@container (max-width: 500px) {
	.root {
		font-size: 0.9em;
	}

	.renote {
		padding: 10px 22px 0 22px;
	}

	.article {
		padding: 20px 22px;
	}

	.footer {
		margin-bottom: -8px;
	}
}

@container (max-width: 480px) {
	.renote {
		padding: 8px 16px 0 16px;
	}

	.tip {
		padding: 8px 16px 0 16px;
	}

	.collapsedRenoteTarget {
		padding: 0 16px 9px;
		margin-top: 4px;
	}

	.article {
		padding: 14px 16px;
	}
}

@container (max-width: 450px) {
	.avatar {
		margin: 0 10px 0 0;
		width: 46px;
		height: 46px;

		&.useSticky {
			top: calc(14px + var(--MI-stickyTop, 0px));
		}
	}
}

@container (max-width: 400px) {
	.root:not(.showActionsOnlyHover) {
		.footerButton {
			&:not(:last-child) {
				margin-right: 18px;
			}
		}
	}
}

@container (max-width: 350px) {
	.root:not(.showActionsOnlyHover) {
		.footerButton {
			&:not(:last-child) {
				margin-right: 12px;
			}
		}
	}

	.colorBar {
		top: 6px;
		left: 6px;
		width: 4px;
		height: calc(100% - 12px);
	}
}

@container (max-width: 300px) {
	.avatar {
		width: 44px;
		height: 44px;
	}

	.root:not(.showActionsOnlyHover) {
		.footerButton {
			&:not(:last-child) {
				margin-right: 8px;
			}
		}
	}
}

@container (max-width: 250px) {
	.quoteNote {
		padding: 12px;
	}
}

.muted {
	padding: 8px;
	text-align: center;
	opacity: 0.7;
}

.reactionOmitted {
	display: inline-block;
	margin-left: 8px;
	opacity: .8;
	font-size: 95%;
}

.deleted {
	text-align: center;
	padding: 32px;
	margin: 6px 32px 28px;
	--color: light-dark(rgba(0, 0, 0, 0.05), rgba(0, 0, 0, 0.15));
	background-size: auto auto;
	background-image: repeating-linear-gradient(135deg, transparent, transparent 10px, var(--color) 4px, var(--color) 14px);
	border-radius: 8px;
}

.customSvgIcon {
  width: 1.2em;
  height: 1.2em;
  vertical-align: middle;

  /* var(--fg) の代わりにこれを使う！ */
  /* ボタンの文字色（ライトなら黒、ダークなら白）を自動でコピーする */
  stroke: currentColor;
}
</style>
