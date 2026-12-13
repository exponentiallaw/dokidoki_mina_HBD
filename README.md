<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>두근두근 민아 생일 축하 대작전!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Malgun Gothic', 'Apple SD Gothic Neo', sans-serif;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            min-height: 100dvh;
            background-color: #000;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: #fff;
        }

        #game-container {
            width: min(96vw, calc(92dvh * 16 / 9));
            height: min(92dvh, calc(96vw * 9 / 16));
            aspect-ratio: 16 / 9;
            background-color: #000;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 32px rgba(0, 0, 0, 0.85);
        }

        #bg-layer {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-size: cover;
            background-position: center;
            background-color: #000;
            transition: background-image 0.35s ease;
            z-index: 1;
        }

        #character-layer {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 65%;
            height: 88%;
            z-index: 2;
            display: none;
            justify-content: center;
            align-items: flex-end;
            pointer-events: none;
        }

        #character-img {
            max-width: 100%;
            max-height: 100%;
            width: auto;
            height: auto;
            object-fit: contain;
        }

        #blackout-screen {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: #000;
            z-index: 6;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 4% 8%;
            cursor: pointer;
        }

        #blackout-text {
            font-size: clamp(0.95rem, 2.4vw, 1.4rem);
            line-height: 1.8;
            color: #f4f4f8;
            white-space: pre-line;
        }

        #blackout-hint {
            margin-top: 3%;
            font-size: clamp(0.72rem, 1.5vw, 0.9rem);
            color: #9aa0b4;
            animation: blink 1.2s infinite;
        }

        #item-modal {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.72);
            z-index: 8;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 3%;
            padding: 3% 5%;
        }

        #item-modal-img {
            max-height: 54%;
            max-width: 55%;
            width: auto;
            height: auto;
            object-fit: contain;
            filter: drop-shadow(0 0 16px rgba(255, 220, 120, 0.45));
        }

        #choices-container {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.55);
            z-index: 7;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 2.5%;
            padding: 3% 4%;
        }

        .choice-btn {
            width: 62%;
            max-width: 520px;
            height: 13.5%;
            min-height: 34px;
            padding: 0 5%;
            font-size: clamp(0.8rem, 1.9vw, 1.1rem);
            font-weight: bold;
            color: #fff;
            background-color: rgba(35, 25, 45, 0.92);
            border: 2px solid #ff85b3;
            border-radius: 12px;
            background-size: 100% 100%;
            background-repeat: no-repeat;
            background-position: center;
            cursor: pointer;
            transition: transform 0.15s ease, filter 0.15s ease;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            text-shadow: 1px 1px 4px rgba(0, 0, 0, 0.85);
        }

        .choice-btn:active {
            transform: scale(0.98);
        }

        .choice-grid {
            flex-direction: row;
            flex-wrap: nowrap;
            justify-content: center;
            align-items: center;
            gap: 2.2%;
        }

        .choice-card {
            width: 29%;
            max-width: 245px;
            height: 66%;
            padding: 1.6%;
            font-size: clamp(0.72rem, 1.65vw, 0.96rem);
            font-weight: bold;
            color: #fff;
            background: rgba(24, 22, 34, 0.92);
            border: 2px solid #ff85b3;
            border-radius: 12px;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: center;
            gap: 4%;
            transition: transform 0.15s ease, border-color 0.15s ease;
        }

        .choice-card:active {
            transform: scale(0.97);
            border-color: #ffd1e3;
        }

        .choice-card-thumb {
            width: 100%;
            height: 76%;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.06);
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: #ccc;
            font-size: clamp(0.68rem, 1.4vw, 0.85rem);
        }

        .choice-card-thumb img {
            max-width: 100%;
            max-height: 100%;
            width: auto;
            height: auto;
            object-fit: contain;
        }

        #dialogue-box {
            position: absolute;
            bottom: 3.5%;
            left: 4%;
            width: 92%;
            height: 29%;
            background: rgba(15, 15, 25, 0.9);
            border: 2px solid rgba(255, 165, 200, 0.72);
            border-radius: 14px;
            padding: 4% 3.5% 2% 3.5%;
            z-index: 5;
            cursor: pointer;
            display: none;
            flex-direction: column;
            justify-content: space-between;
        }

        #speaker-name {
            position: absolute;
            top: -14%;
            left: 3%;
            background: #ff6fa5;
            color: #fff;
            padding: 0.6% 2.4%;
            border-radius: 20px;
            font-weight: bold;
            font-size: clamp(0.76rem, 1.75vw, 0.95rem);
        }

        #dialogue-text {
            font-size: clamp(0.85rem, 2vw, 1.15rem);
            line-height: 1.5;
            color: #f7f7fb;
            white-space: pre-line;
            overflow-y: auto;
        }

        #next-indicator {
            align-self: flex-end;
            font-size: clamp(0.68rem, 1.45vw, 0.85rem);
            color: #ff9ec2;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        #title-screen {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: #ffffff;
            z-index: 10;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 3% 5%;
            gap: 2.5%;
        }

        #title-logo-img {
            width: 82%;
            max-width: 780px;
            max-height: 55%;
            height: auto;
            object-fit: contain;
        }

        #landscape-notice {
            font-size: clamp(0.78rem, 1.8vw, 1.02rem);
            font-weight: bold;
            color: #e04882;
            background: rgba(255, 92, 152, 0.1);
            padding: 1% 3.5%;
            border-radius: 999px;
        }

        .action-btn {
            padding: 1.8% 5.5%;
            font-size: clamp(0.82rem, 1.9vw, 1.1rem);
            font-weight: bold;
            color: #fff;
            background: linear-gradient(135deg, #ff5c98 0%, #ff8cb8 100%);
            border: none;
            border-radius: 999px;
            box-shadow: 0 4px 12px rgba(255, 92, 152, 0.32);
            cursor: pointer;
            text-decoration: none;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            transition: transform 0.15s ease, filter 0.15s ease;
        }

        .action-btn:active {
            transform: scale(0.97);
        }

        .action-btn.secondary {
            background: #3b3b4d;
            box-shadow: none;
        }

        #ending-screen {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: #000;
            background-size: cover;
            background-position: center;
            z-index: 10;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 3% 5%;
        }

        #ending-char-img {
            max-height: 50%;
            max-width: 65%;
            width: auto;
            height: auto;
            object-fit: contain;
            margin-bottom: 1.5%;
            display: none;
        }

        #ending-title {
            font-size: clamp(1.15rem, 3vw, 2.1rem);
            margin-bottom: 1%;
            text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.85);
        }

        #ending-desc {
            font-size: clamp(0.82rem, 1.9vw, 1.08rem);
            line-height: 1.48;
            max-width: 80%;
            margin-bottom: 2%;
            white-space: pre-line;
            text-shadow: 1px 1px 6px rgba(0, 0, 0, 0.85);
        }

        .ending-buttons {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            justify-content: center;
        }
    </style>
</head>
<body>

<div id="game-container">
    <div id="bg-layer"></div>
    <div id="character-layer">
        <img id="character-img" src="" alt="인물">
    </div>

    <div id="blackout-screen" onclick="advanceBlackout()">
        <div id="blackout-text"></div>
        <div id="blackout-hint">클릭하여 계속 ▶</div>
    </div>

    <div id="dialogue-box" onclick="advanceNode()">
        <div id="speaker-name">주인공</div>
        <div id="dialogue-text"></div>
        <div id="next-indicator">클릭하여 계속 ▼</div>
    </div>

    <div id="choices-container"></div>

    <div id="item-modal">
        <img id="item-modal-img" src="" alt="아이템">
        <button id="drink-btn" class="action-btn" onclick="drinkPotion()">마신다</button>
    </div>

    <div id="title-screen">
        <img id="title-logo-img" src="" alt="두근두근 민아 생일 축하 대작전!">
        <p id="landscape-notice">가로 화면으로 돌려 봐주세요!</p>
        <button class="action-btn" onclick="startPrologue()">게임 시작</button>
    </div>

    <div id="ending-screen">
        <img id="ending-char-img" src="" alt="엔딩 인물">
        <h2 id="ending-title"></h2>
        <p id="ending-desc"></p>
        <div class="ending-buttons">
            <a id="reward-link" href="#" target="_blank" rel="noopener noreferrer" class="action-btn" style="display: none;">성공보상 >>> 링크입력예정</a>
            <button class="action-btn secondary" onclick="returnToTitle()">처음으로</button>
        </div>
    </div>
</div>

<script>
    const ASSETS = {
        titleLogo: "두근생축_타이틀타이포.png",
        bgDefault: "두근생축_배경01.jpg",
        bgSuccess: "두근생축_배경02.png",
        choiceBtn: "두근생축_선택지.png",

        charNormal: "두근생축_등대기본표정.png",
        charSmile: "두근생축_등대웃음.png",
        charPotato: "두근생축_감자등대.png",
        charSuccess: "두근생축_성공인물.png",

        potionImg: "두근생축_감자감자포션.png",

        bouquetRido2: "두근생축_리도어꽃다발2.png",
        bouquetRido1: "두근생축_리도어꽃다발1.png",
        bouquetRadeon: "두근생축_라데어꽃다발.png",

        successRewardUrl: "https://example.com"
    };

    const PROLOGUE_LINES = [
        "2026년 12월 14일..",
        "오늘은 좋아하는 그녀의 생일",
        "오늘은 기필코 내 마음을 그녀에게 전해야겠어...!"
    ];

    const STORY = {
        "scene1_intro": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charNormal,
            speaker: "주인공",
            lines: [
                "오늘 그녀를 만나기 1시간 전.",
                "그녀를 12시부터 만나니 11시부터 난 행복해진다.",
                "그녀의 이상형으로 거듭나 고백에 성공해야지.",
                "이날을 위해 마법 공방에서 사온 포션을 마시자"
            ],
            next: "scene1_potion_choice"
        },

        "scene1_potion_choice": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charNormal,
            speaker: "주인공",
            promptBeforeChoice: "무엇을 마실까?",
            choices: [
                { text: "1. 감자감자 포션", next: "potion_potato_selected" },
                { text: "2. 구마구마 포션", next: "potion_wrong_guma" },
                { text: "3. 초코초코 포션", next: "potion_wrong_choco" }
            ]
        },

        "potion_wrong_guma": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charNormal,
            speaker: "주인공",
            lines: ["이건 그녀의 이상형이 아니야 ㅜ.ㅜ"],
            next: "ending_fail"
        },

        "potion_wrong_choco": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charNormal,
            speaker: "주인공",
            lines: ["이건 그녀의 이상형이 아니야 ㅜ.ㅜ"],
            next: "ending_fail"
        },

        "potion_potato_selected": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charSmile,
            speaker: "주인공",
            lines: [
                "맞아. 그녀는 감자상이 좋다고 했어.",
                "이걸 먹고 나도 감자상이 되는거야!!"
            ],
            promptBeforeChoice: "감자감자 포션을 꺼냈다!",
            showPotionModal: true
        },

        "after_drink_potion": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: ["좋아. 그녀가 원하는 감자상이 되었어."],
            next: "scene2_bouquet_intro"
        },

        "scene2_bouquet_intro": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: [
                "노래를 좋아하는 그녀를 위해...",
                "그녀에게 노래를 하며",
                "CD/LP 꽃다발을 주면서 고백을 해야겠어!!!"
            ],
            next: "scene2_bouquet_choice"
        },

        "scene2_bouquet_choice": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            promptBeforeChoice: "어떤 꽃다발을 줘야 할까?",
            choiceLayout: "grid",
            choices: [
                { text: "1. 리도어꽃다발2", img: ASSETS.bouquetRido2, next: "bouquet_wrong_rido2" },
                { text: "2. 리도어꽃다발1", img: ASSETS.bouquetRido1, next: "bouquet_wrong_rido1" },
                { text: "3. 라데온꽃다발", img: ASSETS.bouquetRadeon, next: "bouquet_right_radeon" }
            ]
        },

        "bouquet_wrong_rido2": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: ["아니야... 그녀의 최애곡은 이게 아니야!!"],
            next: "ending_fail"
        },

        "bouquet_wrong_rido1": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: ["아니야... 그녀의 최애곡은 이게 아니야!!"],
            next: "ending_fail"
        },

        "bouquet_right_radeon": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: ["그래. 그녀는 이 꽃다발이 최애곡이라고 했어. 이걸 들고 가자"],
            next: "scene_final"
        },

        "scene_final": {
            bg: ASSETS.bgDefault,
            char: ASSETS.charPotato,
            speaker: "주인공",
            lines: [
                "미...민아야...! 이거 받으면.. 나랑 사귀는 거다?",
                "...",
                "그렇게 나는 고백에 성공했다"
            ],
            next: "ending_success"
        },

        "ending_success": {
            isEnding: true,
            isSuccess: true,
            bg: ASSETS.bgSuccess,
            char: ASSETS.charSuccess,
            title: "성공을 축하합니다!",
            desc: ""
        },

        "ending_fail": {
            isEnding: true,
            isSuccess: false,
            bg: "none",
            char: "",
            title: "실패",
            desc: "실연의 슬픔을 겪은 주인공은 명곡을 뽑아냈답니다~"
        }
    };

    let currentNodeId = null;
    let currentLines = [];
    let currentLineIndex = 0;
    let isShowingPromptBeforeAction = false;
    let prologueLineIndex = 0;
    let isChoiceOpen = false;
    let isPotionModalOpen = false;

    const titleScreen = document.getElementById("title-screen");
    const titleLogoImg = document.getElementById("title-logo-img");
    const blackoutScreen = document.getElementById("blackout-screen");
    const blackoutText = document.getElementById("blackout-text");
    const bgLayer = document.getElementById("bg-layer");
    const charLayer = document.getElementById("character-layer");
    const charImg = document.getElementById("character-img");
    const dialogueBox = document.getElementById("dialogue-box");
    const speakerName = document.getElementById("speaker-name");
    const dialogueText = document.getElementById("dialogue-text");
    const nextIndicator = document.getElementById("next-indicator");
    const choicesContainer = document.getElementById("choices-container");
    const itemModal = document.getElementById("item-modal");
    const itemModalImg = document.getElementById("item-modal-img");
    const endingScreen = document.getElementById("ending-screen");
    const endingCharImg = document.getElementById("ending-char-img");
    const endingTitle = document.getElementById("ending-title");
    const endingDesc = document.getElementById("ending-desc");
    const rewardLink = document.getElementById("reward-link");

    function initTitle() {
        if (ASSETS.titleLogo) {
            titleLogoImg.src = ASSETS.titleLogo;
            titleLogoImg.onerror = () => { titleLogoImg.style.display = "none"; };
        }
    }

    initTitle();

    function renderPrologueLine() {
        blackoutText.textContent = PROLOGUE_LINES[prologueLineIndex] || "";
    }

    function startPrologue() {
        titleScreen.style.display = "none";
        endingScreen.style.display = "none";
        dialogueBox.style.display = "none";
        charLayer.style.display = "none";
        bgLayer.style.backgroundImage = "none";
        bgLayer.style.backgroundColor = "#000";

        prologueLineIndex = 0;
        renderPrologueLine();
        blackoutScreen.style.display = "flex";
    }

    function advanceBlackout() {
        if (prologueLineIndex < PROLOGUE_LINES.length - 1) {
            prologueLineIndex++;
            renderPrologueLine();
            return;
        }
        blackoutScreen.style.display = "none";
        dialogueBox.style.display = "flex";
        loadNode("scene1_intro");
    }

    function openActionForNode(node) {
        choicesContainer.innerHTML = "";
        choicesContainer.classList.remove("choice-grid");
        itemModal.style.display = "none";
        isPotionModalOpen = false;
        isChoiceOpen = false;
        isShowingPromptBeforeAction = false;

        if (node.choices && node.choices.length > 0) {
            isChoiceOpen = true;
            nextIndicator.style.display = "none";
            renderChoices(node);
            return;
        }

        if (node.showPotionModal) {
            isPotionModalOpen = true;
            nextIndicator.style.display = "none";
            choicesContainer.style.display = "none";
            itemModalImg.src = ASSETS.potionImg;
            itemModal.style.display = "flex";
            return;
        }

        choicesContainer.style.display = "none";
        nextIndicator.style.display = "block";
    }

    function syncDialogueUiAfterLineStep(node) {
        choicesContainer.innerHTML = "";
        choicesContainer.classList.remove("choice-grid");
        itemModal.style.display = "none";
        isPotionModalOpen = false;
        isChoiceOpen = false;
        isShowingPromptBeforeAction = false;

        const hasMoreLines = currentLineIndex < currentLines.length - 1;
        if (hasMoreLines) {
            choicesContainer.style.display = "none";
            nextIndicator.style.display = "block";
            return;
        }

        if (node.promptBeforeChoice) {
            isShowingPromptBeforeAction = true;
            dialogueText.textContent = node.promptBeforeChoice;
            choicesContainer.style.display = "none";
            nextIndicator.style.display = "block";
            return;
        }

        openActionForNode(node);
    }

    function loadNode(nodeId) {
        currentNodeId = nodeId;
        const node = STORY[nodeId];
        if (!node) return;

        if (node.isEnding) {
            showEnding(node);
            return;
        }

        if (node.bg && node.bg !== "none") {
            bgLayer.style.backgroundImage = `url('${node.bg}')`;
        } else {
            bgLayer.style.backgroundImage = "none";
            bgLayer.style.backgroundColor = "#000";
        }

        if (node.char) {
            charImg.src = node.char;
            charLayer.style.display = "flex";
            charImg.onerror = () => { charLayer.style.display = "none"; };
        } else {
            charLayer.style.display = "none";
        }

        speakerName.textContent = node.speaker || "";
        speakerName.style.display = node.speaker ? "block" : "none";

        if (Array.isArray(node.lines) && node.lines.length > 0) {
            currentLines = node.lines;
            currentLineIndex = 0;
            dialogueText.textContent = currentLines[0];
            syncDialogueUiAfterLineStep(node);
        } else if (typeof node.text === "string" && node.text.length > 0) {
            currentLines = node.text.split("\n");
            currentLineIndex = 0;
            dialogueText.textContent = currentLines[0];
            syncDialogueUiAfterLineStep(node);
        } else if (node.promptBeforeChoice) {
            currentLines = [];
            currentLineIndex = 0;
            isShowingPromptBeforeAction = true;
            dialogueText.textContent = node.promptBeforeChoice;
            choicesContainer.innerHTML = "";
            choicesContainer.style.display = "none";
            itemModal.style.display = "none";
            isChoiceOpen = false;
            isPotionModalOpen = false;
            nextIndicator.style.display = "block";
        } else {
            currentLines = [""];
            currentLineIndex = 0;
            dialogueText.textContent = "";
            syncDialogueUiAfterLineStep(node);
        }
    }

    function renderChoices(node) {
        if (node.choiceLayout === "grid") {
            choicesContainer.classList.add("choice-grid");
        }

        node.choices.forEach(choice => {
            if (node.choiceLayout === "grid") {
                const card = document.createElement("button");
                card.className = "choice-card";

                const thumb = document.createElement("div");
                thumb.className = "choice-card-thumb";
                thumb.textContent = "이미지 준비중";

                if (choice.img) {
                    const img = document.createElement("img");
                    img.src = choice.img;
                    img.alt = choice.text;
                    img.onload = () => {
                        thumb.textContent = "";
                        thumb.appendChild(img);
                    };
                }

                const label = document.createElement("span");
                label.textContent = choice.text;

                card.appendChild(thumb);
                card.appendChild(label);
                card.onclick = () => {
                    isChoiceOpen = false;
                    choicesContainer.style.display = "none";
                    loadNode(choice.next);
                };
                choicesContainer.appendChild(card);
            } else {
                const btn = document.createElement("button");
                btn.className = "choice-btn";
                btn.textContent = choice.text;

                if (ASSETS.choiceBtn) {
                    btn.style.backgroundImage = `url('${ASSETS.choiceBtn}')`;
                    btn.style.backgroundColor = "transparent";
                    btn.style.border = "none";
                }

                btn.onclick = () => {
                    isChoiceOpen = false;
                    choicesContainer.style.display = "none";
                    loadNode(choice.next);
                };
                choicesContainer.appendChild(btn);
            }
        });

        choicesContainer.style.display = "flex";
    }

    function drinkPotion() {
        isPotionModalOpen = false;
        itemModal.style.display = "none";
        loadNode("after_drink_potion");
    }

    function advanceNode() {
        if (isChoiceOpen || isPotionModalOpen) return;
        const node = STORY[currentNodeId];
        if (!node) return;

        if (currentLineIndex < currentLines.length - 1) {
            currentLineIndex++;
            dialogueText.textContent = currentLines[currentLineIndex];
            syncDialogueUiAfterLineStep(node);
            return;
        }

        if (isShowingPromptBeforeAction) {
            openActionForNode(node);
            return;
        }

        if (node.next) {
            loadNode(node.next);
        }
    }

    function showEnding(node) {
        dialogueBox.style.display = "none";
        choicesContainer.style.display = "none";
        itemModal.style.display = "none";
        charLayer.style.display = "none";
        endingScreen.style.display = "flex";

        if (node.bg && node.bg !== "none") {
            endingScreen.style.backgroundImage = `url('${node.bg}')`;
            endingScreen.style.backgroundColor = "transparent";
        } else {
            endingScreen.style.backgroundImage = "none";
            endingScreen.style.backgroundColor = "#000";
        }

        if (node.char) {
            endingCharImg.src = node.char;
            endingCharImg.style.display = "block";
            endingCharImg.onerror = () => { endingCharImg.style.display = "none"; };
        } else {
            endingCharImg.style.display = "none";
        }

        endingTitle.textContent = node.title;
        endingDesc.textContent = node.desc;

        if (node.isSuccess) {
            rewardLink.href = ASSETS.successRewardUrl;
            rewardLink.textContent = "성공보상 >>> 링크입력예정";
            rewardLink.style.display = "inline-flex";
        } else {
            rewardLink.style.display = "none";
        }
    }

    function returnToTitle() {
        endingScreen.style.display = "none";
        dialogueBox.style.display = "none";
        choicesContainer.style.display = "none";
        itemModal.style.display = "none";
        blackoutScreen.style.display = "none";
        charLayer.style.display = "none";
        titleScreen.style.display = "flex";
    }
</script>

</body>
</html>
