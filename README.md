# dokidoki_mina_HBD
두근두근생일축하대작전

<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>커스텀 UI 미연시 게임</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Malgun Gothic', 'Apple SD Gothic Neo', sans-serif;
            user-select: none;
        }

        body {
            background-color: #111;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            color: #fff;
        }

        /* 전체 게임 프레임 (16:9 비율) */
        #game-container {
            width: 100%;
            max-width: 960px;
            aspect-ratio: 16 / 9;
            background-color: #222;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.8);
            border-radius: 12px;
        }

        /* [레이어 1] 메인 배경 이미지 */
        #bg-layer {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-size: cover;
            background-position: center;
            transition: background-image 0.4s ease-in-out;
            z-index: 1;
        }

        /* [레이어 2] 인물(캐릭터) 스탠딩 이미지 */
        #character-layer {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            height: 88%;
            z-index: 2;
            display: flex;
            justify-content: center;
            align-items: flex-end;
            pointer-events: none;
        }

        #character-img {
            max-height: 100%;
            max-width: 100%;
            object-fit: contain;
        }

        /* [레이어 3] 선택지 전용 뒷배경 오버레이 (선택지 등장 시 활성화) */
        #choice-bg-layer {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(0, 0, 0, 0.45); /* 기본 어두운 필터 */
            background-size: cover;
            background-position: center;
            z-index: 6;
            display: none;
        }

        /* [레이어 4] 선택지 버튼 영역 */
        #choices-container {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: 7;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 16px;
        }

        .choice-btn {
            width: 65%;
            max-width: 520px;
            min-height: 60px;
            padding: 15px 30px;
            font-size: 1.15rem;
            font-weight: bold;
            color: #fff;
            /* 기본 버튼 스타일 (UI 이미지 적용 시 아래 background-image가 덮어씀) */
            background-color: rgba(30, 30, 45, 0.9);
            border: 2px solid #ff758c;
            border-radius: 12px;
            /* 커스텀 UI 이미지 적용 속성 */
            background-size: 100% 100%;
            background-repeat: no-repeat;
            background-position: center;
            cursor: pointer;
            transition: transform 0.15s, filter 0.15s;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .choice-btn:hover {
            transform: scale(1.03);
            filter: brightness(1.15);
        }

        /* [레이어 5] 대화창 UI */
        #dialogue-box {
            position: absolute;
            bottom: 20px;
            left: 5%;
            width: 90%;
            height: 180px;
            /* 기본 대화창 스타일 */
            background-color: rgba(15, 15, 25, 0.88);
            border: 2px solid rgba(255, 182, 193, 0.6);
            border-radius: 15px;
            /* 커스텀 대화창 이미지 적용 속성 */
            background-size: 100% 100%;
            background-repeat: no-repeat;
            padding: 32px 35px 20px 35px;
            z-index: 5;
            cursor: pointer;
            display: none;
            flex-direction: column;
            justify-content: space-between;
        }

        /* 화자 이름표 UI */
        #speaker-name {
            position: absolute;
            top: -20px;
            left: 25px;
            min-width: 120px;
            height: 38px;
            padding: 0 20px;
            /* 기본 이름표 스타일 */
            background-color: #ff758c;
            border-radius: 20px;
            /* 커스텀 이름표 이미지 적용 속성 */
            background-size: 100% 100%;
            background-repeat: no-repeat;
            color: #fff;
            font-weight: bold;
            font-size: 1.05rem;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        #dialogue-text {
            font-size: 1.2rem;
            line-height: 1.6;
            color: #f5f5f5;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.8);
        }

        #next-indicator {
            align-self: flex-end;
            font-size: 0.9rem;
            color: #ff9eb5;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        /* [레이어 6] 타이틀 화면 & 결말 화면 공통 */
        .full-screen-overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(0, 0, 0, 0.65);
            background-size: cover;
            background-position: center;
            z-index: 10;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;
        }

        #title-screen h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.9);
        }

        #title-screen p {
            font-size: 1.15rem;
            color: #eee;
            margin-bottom: 40px;
            text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.9);
        }

        /* 타이틀 및 결말용 메인 버튼 UI */
        .ui-btn {
            min-width: 220px;
            min-height: 55px;
            padding: 14px 35px;
            font-size: 1.2rem;
            font-weight: bold;
            color: #fff;
            background: linear-gradient(135deg, #ff758c 0%, #ff7eb3 100%);
            border: none;
            border-radius: 30px;
            background-size: 100% 100%;
            background-repeat: no-repeat;
            cursor: pointer;
            text-decoration: none;
            display: inline-flex;
            justify-content: center;
            align-items: center;
            transition: transform 0.2s, filter 0.2s;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.5);
        }

        .ui-btn:hover {
            transform: translateY(-2px);
            filter: brightness(1.1);
        }

        #ending-screen {
            display: none;
            background-color: rgba(10, 10, 18, 0.9);
        }

        #ending-title {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: #ff9eb5;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.9);
        }

        #ending-desc {
            font-size: 1.2rem;
            line-height: 1.6;
            max-width: 620px;
            margin-bottom: 35px;
            color: #f0f0f0;
            text-shadow: 1px 1px 5px rgba(0,0,0,0.9);
        }

        .ending-actions {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- 1. 기본 배경 레이어 -->
    <div id="bg-layer"></div>

    <!-- 2. 인물 스탠딩 레이어 -->
    <div id="character-layer">
        <img id="character-img" src="" alt="" style="display: none;">
    </div>

    <!-- 3. 선택지 뒷배경 레이어 -->
    <div id="choice-bg-layer"></div>

    <!-- 4. 선택지 버튼 컨테이너 -->
    <div id="choices-container"></div>

    <!-- 5. 대화창 UI -->
    <div id="dialogue-box" onclick="nextStep()">
        <div id="speaker-name">이름</div>
        <div id="dialogue-text">대사 내용</div>
        <div id="next-indicator">클릭하여 계속 ▼</div>
    </div>

    <!-- 6. 타이틀 화면 -->
    <div id="title-screen" class="full-screen-overlay">
        <h1 id="game-title">게임 제목</h1>
        <p id="game-subtitle">부제목을 입력하세요</p>
        <button id="start-btn" class="ui-btn" onclick="startGame()">게임 시작</button>
    </div>

    <!-- 7. 결말 화면 -->
    <div id="ending-screen" class="full-screen-overlay">
        <h2 id="ending-title">결말 제목</h2>
        <p id="ending-desc">결말 설명</p>
        <div class="ending-actions">
            <a id="reward-link" href="#" target="_blank" class="ui-btn" style="display: none;">보상 링크 이동</a>
            <button id="restart-btn" class="ui-btn" onclick="resetGame()">처음으로</button>
        </div>
    </div>
</div>

<script>
    // ========================================================
    // [1. 커스텀 UI 및 공통 이미지 설정]
    // 준비하신 이미지 파일 경로를 따옴표 안에 입력하세요. (비워두면 기본 디자인 적용)
    // ========================================================
    const UI_ASSETS = {
        titleBg: "",        // 타이틀 화면 배경 이미지 (예: "images/title_bg.jpg")
        startBtnImg: "",    // 시작 버튼 이미지 (예: "images/btn_start.png")
        dialogueBoxImg: "", // 대화창 프레임 이미지 (예: "images/ui_dialogue.png")
        nameTagImg: "",     // 이름표 배경 이미지 (예: "images/ui_nametag.png")
        choiceBgDefault: "",// 선택지 등장 시 기본 뒷배경 이미지 (예: "images/bg_choice.png")
        choiceBtnImg: "",   // 선택지 버튼 이미지 (예: "images/ui_choice_btn.png")
        endingBtnImg: ""    // 결말 화면 버튼 이미지 (예: "images/ui_ending_btn.png")
    };

    // ========================================================
    // [2. 시나리오 및 장면별 이미지 설정]
    // ========================================================
    const SCENARIO = {
        "start": {
            bg: "",         // 장면 배경 (예: "images/bg_room.jpg")
            char: "",       // 인물 이미지 (배경 투명 PNG 권장, 예: "images/char_normal.png")
            speaker: "인물 이름",
            text: "여기에 첫 번째 대사가 들어갑니다.",
            next: "scene_choice"
        },
        "scene_choice": {
            bg: "",
            char: "",
            choiceBg: "",   // 이 선택지에서만 특별히 쓸 뒷배경이 있다면 입력 (없으면 UI_ASSETS.choiceBgDefault 사용)
            speaker: "인물 이름",
            text: "어떤 선택을 하시겠습니까?",
            choices: [
                { text: "첫 번째 선택지 (성공 루트)", next: "route_good" },
                { text: "두 번째 선택지 (실패 루트)", next: "route_bad" }
            ]
        },
        "route_good": {
            bg: "",
            char: "",
            speaker: "인물 이름",
            text: "훌륭한 선택입니다! 다음 화면에서 성공 결말과 링크가 나타납니다.",
            next: "ending_success"
        },
        "route_bad": {
            bg: "",
            char: "",
            speaker: "인물 이름",
            text: "아쉬운 선택이네요. 실패 결말로 이어집니다.",
            next: "ending_fail"
        },
        "ending_success": {
            isEnding: true,
            isSuccess: true,
            endingBg: "",   // 결말 전용 배경 이미지 (예: "images/bg_happy.jpg")
            title: "HAPPY ENDING",
            desc: "축하합니다! 공략에 성공하셨습니다.",
            linkText: "성공 보상 페이지 열기",
            linkUrl: "https://example.com" // 성공 시 이동할 링크
        },
        "ending_fail": {
            isEnding: true,
            isSuccess: false,
            endingBg: "",   // 실패 전용 배경 이미지
            title: "BAD ENDING",
            desc: "공략에 실패했습니다. 다시 도전해 보세요."
        }
    };

    // ========================================================
    // [3. 게임 구동 엔진]
    // ========================================================
    let currentSceneId = "start";
    let isChoiceActive = false;

    const bgLayer = document.getElementById("bg-layer");
    const charImg = document.getElementById("character-img");
    const choiceBgLayer = document.getElementById("choice-bg-layer");
    const choicesContainer = document.getElementById("choices-container");
    const dialogueBox = document.getElementById("dialogue-box");
    const speakerName = document.getElementById("speaker-name");
    const dialogueText = document.getElementById("dialogue-text");
    const nextIndicator = document.getElementById("next-indicator");
    const titleScreen = document.getElementById("title-screen");
    const endingScreen = document.getElementById("ending-screen");

    // 초기 UI 이미지 세팅 함수
    function applyCustomUI() {
        if (UI_ASSETS.titleBg) {
            titleScreen.style.backgroundImage = `url('${UI_ASSETS.titleBg}')`;
            titleScreen.style.backgroundColor = "transparent";
        }
        if (UI_ASSETS.startBtnImg) {
            const startBtn = document.getElementById("start-btn");
            startBtn.style.backgroundImage = `url('${UI_ASSETS.startBtnImg}')`;
            startBtn.style.backgroundColor = "transparent";
        }
        if (UI_ASSETS.dialogueBoxImg) {
            dialogueBox.style.backgroundImage = `url('${UI_ASSETS.dialogueBoxImg}')`;
            dialogueBox.style.backgroundColor = "transparent";
            dialogueBox.style.border = "none";
        }
        if (UI_ASSETS.nameTagImg) {
            speakerName.style.backgroundImage = `url('${UI_ASSETS.nameTagImg}')`;
            speakerName.style.backgroundColor = "transparent";
        }
        if (UI_ASSETS.endingBtnImg) {
            document.querySelectorAll("#ending-screen .ui-btn").forEach(btn => {
                btn.style.backgroundImage = `url('${UI_ASSETS.endingBtnImg}')`;
                btn.style.backgroundColor = "transparent";
            });
        }
    }

    applyCustomUI();

    function startGame() {
        titleScreen.style.display = "none";
        endingScreen.style.display = "none";
        dialogueBox.style.display = "flex";
        loadScene("start");
    }

    function loadScene(sceneId) {
        currentSceneId = sceneId;
        const scene = SCENARIO[sceneId];
        if (!scene) return;

        if (scene.isEnding) {
            showEnding(scene);
            return;
        }

        // 메인 배경 설정
        if (scene.bg) {
            bgLayer.style.backgroundImage = `url('${scene.bg}')`;
        }

        // 인물 이미지 설정
        if (scene.char) {
            charImg.src = scene.char;
            charImg.style.display = "block";
        } else {
            charImg.style.display = "none";
        }

        // 화자 및 대사 설정
        speakerName.textContent = scene.speaker || "";
        speakerName.style.display = scene.speaker ? "flex" : "none";
        dialogueText.textContent = scene.text;

        // 선택지 처리
        if (scene.choices && scene.choices.length > 0) {
            isChoiceActive = true;
            nextIndicator.style.display = "none";
            
            // 선택지 뒷배경 적용 (장면 개별 설정 우선 -> 공통 설정 차선)
            const activeChoiceBg = scene.choiceBg || UI_ASSETS.choiceBgDefault;
            if (activeChoiceBg) {
                choiceBgLayer.style.backgroundImage = `url('${activeChoiceBg}')`;
                choiceBgLayer.style.backgroundColor = "transparent";
            } else {
                choiceBgLayer.style.backgroundImage = "none";
                choiceBgLayer.style.backgroundColor = "rgba(0, 0, 0, 0.45)";
            }
            choiceBgLayer.style.display = "block";

            renderChoices(scene.choices);
        } else {
            isChoiceActive = false;
            nextIndicator.style.display = "block";
            choiceBgLayer.style.display = "none";
            choicesContainer.style.display = "none";
        }
    }

    function renderChoices(choices) {
        choicesContainer.innerHTML = "";
        choices.forEach(choice => {
            const btn = document.createElement("button");
            btn.className = "choice-btn";
            btn.textContent = choice.text;

            // 선택지 버튼 UI 이미지 적용
            if (UI_ASSETS.choiceBtnImg) {
                btn.style.backgroundImage = `url('${UI_ASSETS.choiceBtnImg}')`;
                btn.style.backgroundColor = "transparent";
                btn.style.border = "none";
            }

            btn.onclick = () => {
                choiceBgLayer.style.display = "none";
                choicesContainer.style.display = "none";
                isChoiceActive = false;
                loadScene(choice.next);
            };
            choicesContainer.appendChild(btn);
        });
        choicesContainer.style.display = "flex";
    }

    function nextStep() {
        if (isChoiceActive) return;
        const scene = SCENARIO[currentSceneId];
        if (scene && scene.next) {
            loadScene(scene.next);
        }
    }

    function showEnding(scene) {
        dialogueBox.style.display = "none";
        choiceBgLayer.style.display = "none";
        choicesContainer.style.display = "none";
        endingScreen.style.display = "flex";

        if (scene.endingBg) {
            endingScreen.style.backgroundImage = `url('${scene.endingBg}')`;
            endingScreen.style.backgroundColor = "transparent";
        } else {
            endingScreen.style.backgroundImage = "none";
            endingScreen.style.backgroundColor = "rgba(10, 10, 18, 0.9)";
        }

        document.getElementById("ending-title").textContent = scene.title;
        document.getElementById("ending-desc").textContent = scene.desc;

        const rewardLink = document.getElementById("reward-link");
        if (scene.isSuccess && scene.linkUrl) {
            rewardLink.href = scene.linkUrl;
            rewardLink.textContent = scene.linkText || "보상 확인하기";
            rewardLink.style.display = "inline-flex";
        } else {
            rewardLink.style.display = "none";
        }
    }

    function resetGame() {
        endingScreen.style.display = "none";
        dialogueBox.style.display = "none";
        choiceBgLayer.style.display = "none";
        charImg.style.display = "none";
        bgLayer.style.backgroundImage = "none";
        titleScreen.style.display = "flex";
    }
</script>

</body>
</html>



