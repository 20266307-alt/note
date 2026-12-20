<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>현실화 시뮬레이터 3D — 밝은 숲 리마스터 (1500+ 명령어)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
    <style>
        * { box-sizing: border-box; user-select: none; -webkit-user-select: none; -webkit-tap-highlight-color: transparent; }
        html, body {
            margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden;
            font-family: 'Pretendard Variable', 'Inter', sans-serif;
            background: #87ceeb; color: #0f172a;
        }
        canvas { display: block; width: 100%; height: 100%; touch-action: none; }
        .glass {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.9);
            box-shadow: 0 8px 30px rgba(15, 23, 42, 0.14);
        }
        .glass-dark {
            background: rgba(15, 23, 42, 0.8);
            backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: #f8fafc;
        }
        .btn-primary {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
        }
        .btn-primary:active { transform: scale(0.96); }
        .btn-sky {
            background: linear-gradient(135deg, #0ea5e9 0%, #2563eb 100%);
            box-shadow: 0 6px 20px rgba(14, 165, 233, 0.35);
        }
        .btn-sky:active { transform: scale(0.96); }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        /* 1인칭 조준점 */
        #crosshair {
            position: fixed; top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            width: 24px; height: 24px; pointer-events: none; z-index: 15;
        }
        #crosshair::before, #crosshair::after {
            content: ''; position: absolute; background: rgba(255, 255, 255, 0.96);
            box-shadow: 0 0 5px rgba(15, 23, 42, 0.75); border-radius: 2px;
        }
        #crosshair::before { top: 11px; left: 3px; width: 18px; height: 2px; }
        #crosshair::after { left: 11px; top: 3px; height: 18px; width: 2px; }

        @keyframes bannerPop {
            0% { transform: translate(-50%, -18px) scale(0.9); opacity: 0; }
            12% { transform: translate(-50%, 0) scale(1.03); opacity: 1; }
            85% { transform: translate(-50%, 0) scale(1); opacity: 1; }
            100% { transform: translate(-50%, -12px) scale(0.94); opacity: 0; }
        }
        .banner-anim { animation: bannerPop 2.5s cubic-bezier(0.22, 1, 0.36, 1) forwards; }

        /* 모바일 가상 조이스틱 */
        #joystickZone {
            width: 112px; height: 112px; border-radius: 9999px;
            background: rgba(15, 23, 42, 0.42);
            border: 2px solid rgba(255, 255, 255, 0.65);
            backdrop-filter: blur(8px); position: relative; touch-action: none;
        }
        #joystickKnob {
            width: 48px; height: 48px; border-radius: 9999px;
            background: radial-gradient(circle at 30% 30%, #ffffff, #38bdf8);
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 4px 14px rgba(15, 23, 42, 0.35);
            position: absolute; top: 50%; left: 50%;
            transform: translate(-50%, -50%); pointer-events: none;
        }
        #jumpBtn {
            width: 74px; height: 74px; border-radius: 9999px;
            background: linear-gradient(135deg, rgba(16, 185, 129, 0.92), rgba(5, 150, 105, 0.92));
            border: 2px solid rgba(255, 255, 255, 0.85);
            box-shadow: 0 6px 20px rgba(15, 23, 42, 0.25);
            color: #fff; font-weight: 900; font-size: 13px; touch-action: none;
        }
        #jumpBtn:active { transform: scale(0.92); }

        @keyframes countdownPulse {
            0% { transform: translate(-50%, -50%) scale(1.45); opacity: 0.25; }
            25% { transform: translate(-50%, -50%) scale(1.0); opacity: 1; }
            100% { transform: translate(-50%, -50%) scale(0.88); opacity: 0.85; }
        }
        .countdown-anim {
            animation: countdownPulse 0.85s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
    </style>
</head>
<body class="relative w-screen h-[100dvh] overflow-hidden">

    <!-- 3D 캔버스 컨테이너 -->
    <div id="sceneContainer" class="absolute inset-0"></div>

    <!-- 모바일 우측 시점 드래그 영역 -->
    <div id="lookTouchArea" class="fixed top-16 right-0 bottom-28 w-1/2 z-10 md:hidden"></div>

    <!-- 1인칭 조준점 -->
    <div id="crosshair" class="hidden"></div>

    <!-- 시간정지 틴트 -->
    <div id="timeStopTint" class="pointer-events-none fixed inset-0 z-10 hidden bg-cyan-400/20 transition-opacity duration-300" style="box-shadow: inset 0 0 140px rgba(6,182,212,0.58);"></div>

    <!-- 커서 고정 안내 -->
    <div id="lockHint" class="pointer-events-none fixed top-20 left-1/2 -translate-x-1/2 z-20 hidden glass-dark px-3.5 py-1.5 rounded-full text-[11px] sm:text-xs font-bold shadow-lg whitespace-nowrap">
        화면 클릭: 시점 고정 · V / ESC: 커서 해제 · Enter: 명령어 입력
    </div>

    <!-- 상단 HUD -->
    <header class="pointer-events-none fixed top-0 left-0 right-0 z-20 p-2.5 sm:p-3.5 flex flex-col gap-2">
        <div class="flex items-start justify-between gap-2">
            <!-- 턴 & 타이머 -->
            <div id="turnHud" class="pointer-events-auto glass rounded-2xl px-3.5 py-2 flex items-center gap-3 hidden">
                <div id="turnDot" class="w-3.5 h-3.5 rounded-full ring-2 ring-white shadow shrink-0"></div>
                <div>
                    <div class="text-[10px] text-slate-600 font-extrabold tracking-wider flex items-center gap-1.5">
                        <span id="roundLabel">TURN 1</span>
                        <span id="roomCodeHud" class="px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-800 hidden">방: ------</span>
                    </div>
                    <div class="text-sm sm:text-base font-black text-slate-900 leading-tight" id="turnName">플레이어 1</div>
                </div>
                <div class="pl-2.5 border-l border-slate-300 text-center min-w-[40px]">
                    <div class="text-[9px] text-slate-500 font-bold">남은시간</div>
                    <div id="turnTimer" class="text-lg font-black text-emerald-700 leading-none">25</div>
                </div>
            </div>

            <!-- 대기 중 타이틀 & 명령어 수 -->
            <div id="idleHud" class="glass rounded-2xl px-4 py-2 font-black text-sm text-slate-800 flex items-center gap-2">
                <span>🌲</span><span>현실화 시뮬레이터 3D</span>
                <span id="dictCountBadge" class="text-[10px] font-extrabold bg-emerald-600 text-white px-2.5 py-0.5 rounded-full">1,500+ 명령어 지원</span>
            </div>

            <!-- 우상단 유틸 -->
            <div class="pointer-events-auto flex items-center gap-1.5">
                <div id="timeStopBadge" class="hidden glass-dark px-3 py-1.5 rounded-xl border border-cyan-300/70 text-cyan-200 font-black text-xs items-center gap-1.5 shadow-lg">
                    <span>⏸️ 시간정지</span>
                    <span id="timeStopSec" class="text-white">8.0</span>s
                </div>
                <div id="syncDot" class="glass rounded-xl px-2.5 h-9 hidden items-center gap-1.5 text-[11px] font-extrabold text-emerald-700">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span><span>40ms</span>
                </div>
                <button id="muteBtn" class="glass hover:bg-white rounded-xl w-9 h-9 flex items-center justify-center text-sm font-bold cursor-pointer">🔊</button>
                <button id="lobbyBtn" class="glass hover:bg-rose-100 rounded-xl px-3 h-9 text-xs font-extrabold text-slate-800 cursor-pointer">로비</button>
            </div>
        </div>

        <!-- 플레이어 HP 바 -->
        <div id="hpChipBar" class="hidden flex-wrap gap-1.5 px-0.5"></div>
    </header>

    <!-- 중앙 알림 배너 -->
    <div id="alertLayer" class="pointer-events-none fixed top-28 left-1/2 z-30 w-full max-w-md px-4"></div>

    <!-- 5초 카운트다운 대형 오버레이 -->
    <div id="countdownOverlay" class="pointer-events-none fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-30 hidden">
        <div id="countdownNumber" class="font-black text-[120px] sm:text-[170px] leading-none text-transparent bg-clip-text bg-gradient-to-b from-amber-300 via-orange-500 to-red-600 drop-shadow-[0_12px_35px_rgba(239,68,68,0.85)] select-none">5</div>
    </div>

    <!-- 하단 컨트롤: 조이스틱 + 명령어 바 + 점프 -->
    <div id="hudControls" class="fixed bottom-0 left-0 right-0 z-20 p-2.5 sm:p-4 pointer-events-none hidden">
        <div class="flex items-end justify-between gap-2 sm:gap-4 max-w-6xl mx-auto">
            <!-- 좌측 모바일 가상 조이스틱 -->
            <div class="pointer-events-auto flex flex-col items-center gap-1 shrink-0">
                <div id="joystickZone"><div id="joystickKnob"></div></div>
                <span class="text-[10px] font-extrabold text-white drop-shadow hidden sm:inline">WASD / 조이스틱</span>
            </div>

            <!-- 중앙 명령어 입력 바 -->
            <div class="pointer-events-auto flex-1 min-w-0 flex flex-col gap-1.5 pb-1">
                <div id="chipBar" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5"></div>
                <form id="cmdForm" class="glass rounded-2xl p-1.5 flex items-center gap-1.5 transition-opacity duration-200">
                    <span id="cmdTotalPill" class="hidden sm:inline-flex items-center text-[10px] font-black bg-emerald-600 text-white px-2.5 py-1 rounded-xl shrink-0">1,500+</span>
                    <span id="cmdLockIcon" class="hidden text-sm pl-1 shrink-0" title="상대방의 턴입니다">🔒</span>
                    <input id="cmdInput" type="text" autocomplete="off"
                        placeholder="명령어 입력 (예: 쓰나미, 돼지 3마리, 늑대 사망, 시간정지)"
                        class="flex-1 min-w-0 bg-transparent px-2.5 py-2 text-xs sm:text-sm text-slate-900 placeholder-slate-500 focus:outline-none font-bold" />
                    <button id="execBtn" type="submit" class="btn-primary text-white font-black text-xs sm:text-sm px-4 sm:px-5 py-2 rounded-xl shrink-0 cursor-pointer">
                        발동!
                    </button>
                </form>
            </div>

            <!-- 우측 점프 버튼 -->
            <div class="pointer-events-auto flex flex-col items-center gap-1 shrink-0">
                <button id="jumpBtn" type="button" class="flex items-center justify-center cursor-pointer">점프</button>
                <span class="text-[10px] font-extrabold text-white drop-shadow hidden sm:inline">SPACE</span>
            </div>
        </div>
    </div>

    <!-- 시작 로비 오버레이 -->
    <div id="lobbyOverlay" class="fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-6 bg-sky-900/35 backdrop-blur-md">
        <div class="glass w-full max-w-lg rounded-3xl p-5 sm:p-7 max-h-[94dvh] overflow-y-auto">
            <div class="text-center mb-5">
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-600/15 border border-emerald-600/30 text-emerald-800 text-xs font-extrabold mb-2">
                    🌲 밝은 숲 160×160 · 리마스터 3D 모델
                </div>
                <h1 class="text-2xl sm:text-3xl font-black tracking-tight text-slate-900">
                    현실화 시뮬레이터 3D
                </h1>
                <p id="lobbyDesc" class="text-xs sm:text-sm text-slate-700 mt-1.5 font-semibold">
                    <strong class="text-emerald-700">1,500+ 한국어 명령어</strong> · <code class="bg-slate-200 px-1 rounded">늑대 사망</code> <code class="bg-slate-200 px-1 rounded">돼지 폭발</code><br/>
                    <strong>V</strong> 키로 포인터락 해제 · 최후의 1인 우승!
                </p>
            </div>

            <div class="mb-4">
                <label class="block text-xs font-extrabold text-slate-700 mb-1.5">내 닉네임</label>
                <input id="myNameInput" type="text" maxlength="10" placeholder="닉네임 입력 (예: 지민)"
                    class="w-full bg-white/85 border border-slate-300 rounded-xl px-4 py-2.5 text-sm font-bold text-slate-900 focus:outline-none focus:border-emerald-500" />
            </div>

            <div id="lobbyMainActions" class="space-y-3">
                <div class="flex items-center gap-2">
                    <span class="text-xs font-extrabold text-slate-700 shrink-0">AI 상대 수:</span>
                    <div class="flex gap-1.5 flex-1">
                        <button type="button" data-ai="1" class="aiCountBtn flex-1 py-1.5 rounded-xl text-xs font-black bg-emerald-600 text-white cursor-pointer">1명</button>
                        <button type="button" data-ai="2" class="aiCountBtn flex-1 py-1.5 rounded-xl text-xs font-black bg-white/70 text-slate-700 border border-slate-300 cursor-pointer">2명</button>
                        <button type="button" data-ai="3" class="aiCountBtn flex-1 py-1.5 rounded-xl text-xs font-black bg-white/70 text-slate-700 border border-slate-300 cursor-pointer">3명</button>
                    </div>
                </div>
                <button id="startLocalBtn" class="btn-primary w-full py-3.5 rounded-2xl text-base font-black text-white cursor-pointer">
                    🤖 혼자 / AI 대전 시작
                </button>
                <div class="relative flex py-1 items-center">
                    <div class="flex-grow border-t border-slate-300"></div>
                    <span class="mx-3 text-xs text-slate-500 font-bold">또는</span>
                    <div class="flex-grow border-t border-slate-300"></div>
                </div>
                <button id="createRoomBtn" class="btn-sky w-full py-3.5 rounded-2xl text-base font-black text-white cursor-pointer">
                    🌐 온라인 멀티 (0.04초 동기화) 방 만들기
                </button>
                <div class="flex gap-2">
                    <input id="joinCodeInput" type="text" maxlength="6" placeholder="방 코드 6자리"
                        class="flex-1 bg-white/85 border border-slate-300 rounded-xl px-4 py-2.5 text-sm font-black tracking-widest uppercase text-center text-slate-900 focus:outline-none focus:border-sky-500" />
                    <button id="joinRoomBtn" class="bg-sky-600 hover:bg-sky-700 px-5 py-2.5 rounded-xl text-sm font-black text-white cursor-pointer shrink-0">
                        방 참가
                    </button>
                </div>
            </div>

            <div id="waitingRoomBox" class="hidden space-y-4">
                <div class="bg-white/85 border border-sky-300 rounded-2xl p-4 text-center">
                    <div class="text-xs font-bold text-slate-500 mb-1">방 코드 (다른 기기에서 입력)</div>
                    <div class="flex items-center justify-center gap-2">
                        <span id="displayRoomCode" class="text-3xl font-black tracking-widest text-sky-700">------</span>
                        <button id="copyCodeBtn" class="bg-slate-200 hover:bg-slate-300 px-2.5 py-1 rounded-lg text-xs font-bold text-slate-800 cursor-pointer">복사</button>
                    </div>
                </div>
                <div id="waitingPlayers" class="space-y-2"></div>
                <div class="flex gap-2">
                    <button id="hostStartBtn" class="btn-primary flex-1 py-3 rounded-2xl font-black text-white cursor-pointer hidden">게임 시작!</button>
                    <button id="leaveRoomBtn" class="bg-slate-200 hover:bg-rose-200 flex-1 py-3 rounded-2xl font-black text-slate-800 cursor-pointer">나가기</button>
                </div>
            </div>

            <!-- 피드백 (미구현 명령어 목록) -->
            <div class="mt-4 pt-4 border-t border-slate-300/80">
                <div class="flex items-center justify-between gap-2 mb-2">
                    <div class="flex items-center gap-1.5">
                        <span class="text-xs font-black text-slate-800">📝 피드백 (미구현 명령어 목록)</span>
                        <span id="feedbackCountBadge" class="text-[10px] font-black bg-rose-500/15 text-rose-700 px-1.5 py-0.5 rounded-full">0</span>
                    </div>
                    <div class="flex items-center gap-1">
                        <button type="button" id="adminAuthBtn" class="bg-amber-100 hover:bg-amber-200 text-amber-800 text-[10px] font-extrabold px-2 py-1 rounded-lg cursor-pointer">🔐 관리자</button>
                        <button type="button" id="copyFeedbackBtn" class="bg-slate-200 hover:bg-slate-300 text-slate-800 text-[10px] font-extrabold px-2 py-1 rounded-lg cursor-pointer">목록 복사</button>
                        <button type="button" id="clearFeedbackBtn" class="bg-rose-100 hover:bg-rose-200 text-rose-700 text-[10px] font-extrabold px-2 py-1 rounded-lg cursor-pointer opacity-60" title="관리자 인증 필요">🔒 비우기</button>
                    </div>
                </div>
                <div id="feedbackList" class="flex flex-wrap gap-1.5 max-h-24 overflow-y-auto p-2 rounded-xl bg-white/60 border border-slate-200/80 min-h-[42px] items-center">
                    <span class="text-[11px] text-slate-400 font-semibold">아직 수집된 미구현 명령어가 없습니다.</span>
                </div>
                <div class="flex gap-1.5 mt-2">
                    <input id="manualFeedbackInput" type="text" placeholder="원하는 명령어 직접 추가..."
                        class="flex-1 min-w-0 bg-white/85 border border-slate-300 rounded-xl px-3 py-1.5 text-xs font-bold text-slate-900 focus:outline-none focus:border-emerald-500" />
                    <button type="button" id="addManualFeedbackBtn" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-black px-3 py-1.5 rounded-xl cursor-pointer shrink-0">추가</button>
                </div>
            </div>
            <p id="lobbyStatus" class="text-center text-xs font-bold text-rose-600 mt-3 min-h-[16px]"></p>
        </div>
    </div>

    <!-- 관리자 인증 모달 -->
    <div id="adminModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/55 backdrop-blur-sm">
        <div class="glass w-full max-w-xs rounded-2xl p-5 text-center border border-amber-300">
            <div class="text-2xl mb-1">🔐</div>
            <h3 class="text-base font-black text-slate-900 mb-1">관리자 인증</h3>
            <p class="text-[11px] font-semibold text-slate-600 mb-3">피드백을 비우려면 관리자 코드를 입력하세요.</p>
            <input id="adminCodeInput" type="text" autocomplete="off" spellcheck="false" placeholder="관리자 코드 입력"
                class="w-full bg-white/90 border border-slate-300 rounded-xl px-3 py-2 text-sm font-bold text-center text-slate-900 focus:outline-none focus:border-amber-500 mb-3" />
            <div id="adminError" class="text-[11px] font-extrabold text-rose-600 mb-2 min-h-[14px]"></div>
            <div class="flex gap-2">
                <button type="button" id="adminConfirmBtn" class="btn-primary flex-1 py-2 rounded-xl text-xs font-black text-white cursor-pointer">인증</button>
                <button type="button" id="adminCancelBtn" class="bg-slate-200 hover:bg-slate-300 flex-1 py-2 rounded-xl text-xs font-black text-slate-800 cursor-pointer">취소</button>
            </div>
        </div>
    </div>

    <!-- 승리 오버레이 -->
    <div id="winOverlay" class="fixed inset-0 z-40 hidden items-center justify-center p-4 bg-slate-900/55 backdrop-blur-md">
        <div class="glass w-full max-w-sm rounded-3xl p-6 text-center border-2 border-amber-400">
            <div class="text-6xl mb-2">🏆</div>
            <div class="text-xs font-extrabold text-amber-600 tracking-wider mb-1">LAST MAN STANDING</div>
            <h2 id="winnerName" class="text-2xl font-black text-slate-900 mb-2">우승!</h2>
            <p id="winnerStats" class="text-xs font-bold text-slate-600 mb-5">총 턴: 0 · 남은 HP: 100</p>
            <div class="flex gap-2.5">
                <button id="playAgainBtn" class="btn-primary flex-1 py-3 rounded-2xl font-black text-white cursor-pointer">다시하기</button>
                <button id="backLobbyBtn" class="bg-slate-200 hover:bg-slate-300 flex-1 py-3 rounded-2xl font-black text-slate-800 cursor-pointer">로비로</button>
            </div>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, updateDoc, deleteDoc, collection, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- Firebase 초기화 (안전한 로컬 폴백) ---
        let db = null, auth = null, user = null, firebaseReady = false;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'reality-sim-remaster-1500';

        async function initFirebase() {
            try {
                if (typeof __firebase_config === 'undefined') return false;
                const app = initializeApp(JSON.parse(__firebase_config));
                auth = getAuth(app); db = getFirestore(app);
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                user = auth.currentUser;
                firebaseReady = !!user;
                return firebaseReady;
            } catch (e) {
                firebaseReady = false;
                return false;
            }
        }

        // --- 1,500+ 한국어 명령어 사전 (기본 사전 + 조합형 확장) ---
        const BASE_DICT = {
            disaster: [
                '쓰나미','지진','화산','토네이도','태풍','번개','벼락','우박','폭설','폭우','해일','산불','홍수','가뭄','모래폭풍',
                '오로라','무지개','유성우','운석','혜성','블랙홀','화이트홀','일식','월식','지각변동','산사태','싱크홀','냉기','혹한','폭염',
                '안개','황사','눈사태','회오리','폭풍','소나기','천둥','낙뢰','서리','화산재','용암','마그마','간헐천','열파','한파','돌풍','폭풍우'
            ],
            weapon: [
                '핵폭탄','폭탄','수류탄','미사일','레이저','기관총','저격총','샷건','대포','화염방사기','박격포','지뢰','c4','다이너마이트','플라즈마',
                'emp','섬광탄','연막탄','독가스','산성비','화살비','창','검','도끼','망치','전기톱','tnt','불화살','유도탄','로켓런처',
                '바주카','기관단총','권총','리볼버','석궁','활','칼','단검','대검','철퇴','폭격','네이팜','집속탄','소이탄','어뢰','기뢰','레이저포','레일건'
            ],
            magic: [
                '시간멈추기','시간정지','타임스톱','멈춰','정지','시간재개','재개','풀어','중력반전','무중력','슬로우모션','슬로우','가속','신속','텔레포트',
                '순간이동','거대화','소형화','투명','은신','무적','방패','배리어','보호막','회복','치료','힐','부활','청소','정화',
                '파이어볼','아이스볼','번개구체','메테오','치유의빛','마법진','저주','축복','분신','소환','흡혈','반사','강화','약화','빙결','얼음','화상','감전'
            ],
            peaceful: [
                '돼지','소','양','염소','닭','오리','거위','토끼','강아지','개','고양이','말','조랑말','당나귀','사슴','순록','기린','코끼리','판다','코알라',
                '캥거루','펭귄','다람쥐','햄스터','기니피그','카피바라','알파카','라마','나무늘보','수달','비버','고슴도치','거북이','개구리','두꺼비','도롱뇽',
                '앵무새','백조','부엉이','올빼미','참새','비둘기','까치','플라밍고','공작','펠리컨','갈매기','제비','벌새','타조','에뮤','나비','잠자리',
                '반딧불이','무당벌레','꿀벌','금붕어','잉어','연어','열대어','돌고래','고래','물개','해달','해파리','문어','오징어','불가사리','달팽이','여우','너구리'
            ],
            aggressive: [
                '좀비','해골','스켈레톤','고블린','오크','트롤','골렘','드래곤','와이번','공룡','티라노','랩터','트리케라톱스','늑대','곰','그리즐리','북극곰',
                '사자','호랑이','표범','치타','재규어','퓨마','하이에나','멧돼지','악어','상어','백상아리','뱀','독사','코브라','아나콘다','거미','타란툴라','전갈',
                '박쥐','귀신','유령','악마','임프','뱀파이어','드라큘라','미라','구울','외계인','로봇','사이보그','슬라임','군인','닌자','사무라이','기사','해적',
                '마법사','네크로맨서','암살자','괴물','괴수','미노타우로스','케르베로스','히드라','키메라','오거','데몬','리치','메두사','크라켄','그리핀','킹콩'
            ],
            structure: [
                '집','빌딩','아파트','성','탑','오두막','텐트','벽','담장','울타리','상자','나무상자','드럼통','유리병','자동차','스포츠카','트럭','버스','택시',
                '경찰차','소방차','구급차','탱크','장갑차','헬기','헬리콥터','비행기','전투기','배','요트','보트','잠수함','자전거','오토바이','기차','열기구',
                '로켓','ufo','우주선','다리','창고','공장','병원','학교','신전','피라미드','등대','풍차','벤치','가로등','분수','동상','바리케이드','컨테이너','드론'
            ],
            nature_misc: [
                '사과','바나나','수박','딸기','포도','오렌지','복숭아','체리','망고','케이크','피자','햄버거','치킨','라면','빵','도넛','아이스크림','초콜릿','사탕',
                '쿠키','김밥','떡볶이','만두','초밥','스테이크','파스타','카레','샐러드','커피','우유','주스','콜라','물약','포션','엘릭서',
                '나무','소나무','벚나무','참나무','단풍나무','야자수','꽃','장미','해바라기','튤립','벚꽃','선인장','버섯','바위','돌','크리스탈','다이아몬드','금괴','돈','폭죽','풍선'
            ]
        };

        const ADJECTIVES = ['거대','소형','황금','불타는','얼음','번개','어둠','빛의','독','우주','로봇','유령','강철','무지개','초고속','폭주','신비','전설','투명','용암'];
        const COMMAND_MAP = new Map();

        Object.entries(BASE_DICT).forEach(([cat, words]) => {
            words.forEach(w => {
                COMMAND_MAP.set(w.toLowerCase().replace(/\s+/g, ''), { word: w, cat, base: w });
            });
        });
        // 조합형 확장으로 2,000개 이상 실제 등록
        ['peaceful','aggressive','disaster','weapon','structure','nature_misc'].forEach(cat => {
            const bases = BASE_DICT[cat].slice(0, 32);
            bases.forEach(b => {
                ADJECTIVES.forEach(adj => {
                    const combo = `${adj}${b}`;
                    const key = combo.toLowerCase().replace(/\s+/g, '');
                    if (!COMMAND_MAP.has(key)) {
                        COMMAND_MAP.set(key, { word: combo, cat, base: b });
                    }
                });
            });
        });
        const TOTAL_COMMANDS = COMMAND_MAP.size;
        document.getElementById('dictCountBadge').textContent = `${TOTAL_COMMANDS.toLocaleString()}+ 명령어 지원`;
        document.getElementById('cmdTotalPill').textContent = `${TOTAL_COMMANDS.toLocaleString()}+`;

        // --- 대상+행동(Target + Action) 자연어 파서 ---
        const ACTION_GROUPS = [
            { id: 'kill', words: ['사망','죽어','죽여','처치','킬','없애','삭제','제거','소멸'] },
            { id: 'explode', words: ['폭발','터져','폭파','자폭'] },
            { id: 'burn', words: ['불태워','화염','점화','불'] },
            { id: 'freeze', words: ['얼려','빙결','얼음','정지'] },
            { id: 'grow', words: ['거대화','커져','크게'] },
            { id: 'shrink', words: ['소형화','작아져','작게'] },
            { id: 'launch', words: ['날려','띄워','승천','우주'] }
        ];

        // --- Web Audio 효과음 ---
        let muted = false, ac = null;
        function getAC() {
            if (muted) return null;
            if (!ac) { const C = window.AudioContext || window.webkitAudioContext; if (C) ac = new C(); }
            if (ac && ac.state === 'suspended') ac.resume();
            return ac;
        }
        function playSound(type) {
            const a = getAC(); if (!a) return;
            const t = a.currentTime;
            try {
                if (type === 'explosion' || type === 'nuke') {
                    const dur = type === 'nuke' ? 1.15 : 0.45;
                    const buf = a.createBuffer(1, Math.floor(a.sampleRate * dur), a.sampleRate);
                    const d = buf.getChannelData(0);
                    for (let i = 0; i < d.length; i++) d[i] = (Math.random() * 2 - 1) * Math.exp(-i / (d.length * 0.24));
                    const n = a.createBufferSource(); n.buffer = buf;
                    const f = a.createBiquadFilter(); f.type = 'lowpass'; f.frequency.value = type === 'nuke' ? 190 : 480;
                    const g = a.createGain(); g.gain.setValueAtTime(type === 'nuke' ? 0.3 : 0.18, t); g.gain.exponentialRampToValueAtTime(0.001, t + dur);
                    n.connect(f); f.connect(g); g.connect(a.destination); n.start(t); n.stop(t + dur);
                } else if (type === 'timestop') {
                    const o = a.createOscillator(), g = a.createGain();
                    o.type = 'sawtooth'; o.frequency.setValueAtTime(520, t); o.frequency.exponentialRampToValueAtTime(52, t + 0.7);
                    g.gain.setValueAtTime(0.16, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.75);
                    o.connect(g); g.connect(a.destination); o.start(t); o.stop(t + 0.75);
                } else if (type === 'tick') {
                    const o = a.createOscillator(), g = a.createGain();
                    o.type = 'triangle'; o.frequency.setValueAtTime(980, t); o.frequency.exponentialRampToValueAtTime(340, t + 0.04);
                    g.gain.setValueAtTime(0.06, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.05);
                    o.connect(g); g.connect(a.destination); o.start(t); o.stop(t + 0.05);
                } else if (type === 'jump') {
                    const o = a.createOscillator(), g = a.createGain();
                    o.type = 'sine'; o.frequency.setValueAtTime(220, t); o.frequency.exponentialRampToValueAtTime(520, t + 0.12);
                    g.gain.setValueAtTime(0.07, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.13);
                    o.connect(g); g.connect(a.destination); o.start(t); o.stop(t + 0.13);
                } else if (type === 'hit') {
                    const o = a.createOscillator(), g = a.createGain();
                    o.type = 'sawtooth'; o.frequency.setValueAtTime(160, t); o.frequency.exponentialRampToValueAtTime(48, t + 0.1);
                    g.gain.setValueAtTime(0.11, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.11);
                    o.connect(g); g.connect(a.destination); o.start(t); o.stop(t + 0.12);
                } else if (type === 'heal') {
                    [523, 659, 784].forEach((freq, i) => {
                        const o = a.createOscillator(), g = a.createGain();
                        o.type = 'sine'; o.frequency.setValueAtTime(freq, t + i * 0.07);
                        g.gain.setValueAtTime(0.09, t + i * 0.07); g.gain.exponentialRampToValueAtTime(0.001, t + i * 0.07 + 0.22);
                        o.connect(g); g.connect(a.destination); o.start(t + i * 0.07); o.stop(t + i * 0.07 + 0.24);
                    });
                } else {
                    const o = a.createOscillator(), g = a.createGain();
                    o.type = 'sine'; o.frequency.setValueAtTime(440, t); o.frequency.exponentialRampToValueAtTime(680, t + 0.08);
                    g.gain.setValueAtTime(0.06, t); g.gain.exponentialRampToValueAtTime(0.001, t + 0.09);
                    o.connect(g); g.connect(a.destination); o.start(t); o.stop(t + 0.1);
                }
            } catch (e) {}
        }

        // --- Three.js 밝은 숲 160×160 리마스터 씬 ---
        const ARENA_HALF = 80;
        const EYE_HEIGHT = 2.1;
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87ceeb);
        scene.fog = new THREE.FogExp2(0xd9f2ff, 0.0062);

        const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.1, 300);
        camera.rotation.order = 'YXZ';

        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        document.getElementById('sceneContainer').appendChild(renderer.domElement);

        // 밝은 낮 조명
        scene.add(new THREE.HemisphereLight(0xe0f2fe, 0x4d7c0f, 1.1));
        const sunLight = new THREE.DirectionalLight(0xfffbeb, 1.3);
        sunLight.position.set(60, 90, 48);
        sunLight.castShadow = true;
        sunLight.shadow.mapSize.width = 1024;
        sunLight.shadow.mapSize.height = 1024;
        sunLight.shadow.camera.left = -85; sunLight.shadow.camera.right = 85;
        sunLight.shadow.camera.top = 85; sunLight.shadow.camera.bottom = -85;
        sunLight.shadow.camera.far = 220;
        scene.add(sunLight);

        // 바닥 잔디 지형
        const ground = new THREE.Mesh(
            new THREE.PlaneGeometry(ARENA_HALF * 2, ARENA_HALF * 2),
            new THREE.MeshStandardMaterial({ color: 0x4ade80, roughness: 0.95 })
        );
        ground.rotation.x = -Math.PI / 2;
        ground.receiveShadow = true;
        scene.add(ground);

        // --- 게임 핵심 상태 변수 ---
        const PLAYER_COLORS = [0x10b981, 0x0ea5e9, 0xf59e0b, 0xf43f5e];
        const PLAYER_HEX = ['#10b981', '#0ea5e9', '#f59e0b', '#f43f5e'];
        let forestProps = [];
        let players = [];
        let entities = [];
        let hazards = [];
        let projectiles = [];
        let debrisList = [];
        let bloodDrops = [];
        let bloodStains = [];
        let isOnline = false;
        let isHost = true;
        let currentRoomCode = null;
        let myPlayerId = 'local-0';
        let selectedAiCount = 1;
        let roomUnsub = null;
        let syncTimer = null;
        let lastCmdSeq = 0;

        const game = {
            mode: 'lobby',
            turnIndex: 0,
            turnCount: 1,
            turnTimeLeft: 25,
            timeStopTimer: 0,
            lastTickSec: 0,
            lastCountdownSec: -1,
            gravityInverted: false,
            gravityTimer: 0,
            aiThinkTimer: 0,
            yaw: 0,
            pitch: 0,
            viewBob: 0,
            shake: 0,
            time: 0
        };

        // --- 피드백 (전체 실시간 동기화 + 관리자 인증 비우기) ---
        const ADMIN_CODE = '1234ㄱㅈㅎ';
        let isAdmin = false;
        let feedbackItems = [];
        let feedbackUnsub = null;

        function feedbackCollectionRef() {
            return collection(db, 'artifacts', appId, 'public', 'data', 'feedbacks');
        }
        function feedbackDocId(text) {
            return encodeURIComponent(text).replace(/%/g, '_').slice(0, 120) || 'item';
        }
        function subscribeFeedbacks() {
            if (!firebaseReady || !db || !user) return;
            if (feedbackUnsub) feedbackUnsub();
            feedbackUnsub = onSnapshot(
                feedbackCollectionRef(),
                (snap) => {
                    const items = [];
                    snap.forEach((d) => {
                        const data = d.data();
                        if (data && data.text) {
                            items.push({ id: d.id, text: data.text, count: data.count || 1, at: data.at || 0 });
                        }
                    });
                    items.sort((a, b) => (b.at || 0) - (a.at || 0));
                    feedbackItems = items;
                    renderFeedbackList();
                },
                (err) => {
                    console.error('피드백 동기화 오류:', err);
                }
            );
        }
        async function addFeedbackCommand(rawText) {
            const text = (rawText || '').trim();
            if (!text) return;
            const existing = feedbackItems.find(it => it.text === text);
            const nextCount = existing ? (existing.count || 1) + 1 : 1;
            const now = Date.now();
            if (existing) {
                existing.count = nextCount;
                existing.at = now;
            } else {
                feedbackItems.unshift({ id: feedbackDocId(text), text, count: 1, at: now });
                if (feedbackItems.length > 60) feedbackItems.pop();
            }
            renderFeedbackList();
            if (firebaseReady && db && user) {
                try {
                    await setDoc(doc(feedbackCollectionRef(), feedbackDocId(text)), {
                        text, count: nextCount, at: now
                    });
                } catch (e) {
                    console.error('피드백 저장 오류:', e);
                }
            }
        }
        async function clearAllFeedbacks() {
            const ids = feedbackItems.map(i => i.id || feedbackDocId(i.text));
            feedbackItems = [];
            renderFeedbackList();
            if (firebaseReady && db && user) {
                for (const id of ids) {
                    try { await deleteDoc(doc(feedbackCollectionRef(), id)); } catch (e) {}
                }
            }
            showAlert('🧹 전체 피드백 목록을 비웠습니다.');
        }
        function updateAdminUI() {
            const authBtn = document.getElementById('adminAuthBtn');
            const clearBtn = document.getElementById('clearFeedbackBtn');
            if (!authBtn || !clearBtn) return;
            if (isAdmin) {
                authBtn.textContent = '✅ 관리자됨';
                authBtn.className = 'bg-emerald-100 text-emerald-800 text-[10px] font-extrabold px-2 py-1 rounded-lg cursor-pointer';
                clearBtn.textContent = '비우기';
                clearBtn.classList.remove('opacity-60');
                clearBtn.title = '전체 피드백 비우기';
            } else {
                authBtn.textContent = '🔐 관리자';
                authBtn.className = 'bg-amber-100 hover:bg-amber-200 text-amber-800 text-[10px] font-extrabold px-2 py-1 rounded-lg cursor-pointer';
                clearBtn.textContent = '🔒 비우기';
                clearBtn.classList.add('opacity-60');
                clearBtn.title = '관리자 인증 필요';
            }
        }
        function openAdminModal() {
            const modal = document.getElementById('adminModal');
            const inp = document.getElementById('adminCodeInput');
            const err = document.getElementById('adminError');
            err.textContent = '';
            inp.value = '';
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setTimeout(() => inp.focus(), 20);
        }
        function closeAdminModal() {
            const modal = document.getElementById('adminModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }
        function renderFeedbackList() {
            const listEl = document.getElementById('feedbackList');
            const badgeEl = document.getElementById('feedbackCountBadge');
            if (!listEl || !badgeEl) return;
            badgeEl.textContent = String(feedbackItems.length);
            if (feedbackItems.length === 0) {
                listEl.innerHTML = '<span class="text-[11px] text-slate-400 font-semibold">아직 수집된 미구현 명령어가 없습니다.</span>';
                return;
            }
            listEl.innerHTML = '';
            feedbackItems.forEach(item => {
                const tag = document.createElement('span');
                tag.className = 'inline-flex items-center gap-1 bg-rose-50 border border-rose-200 text-rose-800 text-[11px] font-bold px-2 py-0.5 rounded-full';
                tag.textContent = item.text;
                if (item.count > 1) {
                    const cnt = document.createElement('span');
                    cnt.className = 'text-[9px] font-black bg-rose-500 text-white px-1 rounded-full';
                    cnt.textContent = `×${item.count}`;
                    tag.appendChild(cnt);
                }
                listEl.appendChild(tag);
            });
        }

        // --- DOM 참조 ---
        const turnHud = document.getElementById('turnHud');
        const idleHud = document.getElementById('idleHud');
        const hudControls = document.getElementById('hudControls');
        const lobbyOverlay = document.getElementById('lobbyOverlay');
        const winOverlay = document.getElementById('winOverlay');
        const hpChipBar = document.getElementById('hpChipBar');
        const turnDot = document.getElementById('turnDot');
        const roundLabel = document.getElementById('roundLabel');
        const turnName = document.getElementById('turnName');
        const turnTimerEl = document.getElementById('turnTimer');
        const roomCodeHud = document.getElementById('roomCodeHud');
        const syncDot = document.getElementById('syncDot');
        const timeStopBadge = document.getElementById('timeStopBadge');
        const timeStopSec = document.getElementById('timeStopSec');
        const timeStopTint = document.getElementById('timeStopTint');
        const crosshair = document.getElementById('crosshair');
        const lockHint = document.getElementById('lockHint');
        const alertLayer = document.getElementById('alertLayer');
        const countdownOverlay = document.getElementById('countdownOverlay');
        const countdownNumber = document.getElementById('countdownNumber');
        const cmdForm = document.getElementById('cmdForm');
        const cmdInput = document.getElementById('cmdInput');
        const cmdLockIcon = document.getElementById('cmdLockIcon');
        const execBtn = document.getElementById('execBtn');
        const chipBar = document.getElementById('chipBar');
        const lobbyStatus = document.getElementById('lobbyStatus');
        const myNameInput = document.getElementById('myNameInput');
        const joinCodeInput = document.getElementById('joinCodeInput');

        const QUICK_CHIPS = [
            ['⏸️ 시간정지','시간정지'],['🐷 돼지 3마리','돼지 3마리'],['🐺 늑대','늑대'],['💀 늑대 사망','늑대 사망'],
            ['💥 돼지 폭발','돼지 폭발'],['🧊 좀비 얼음','좀비 얼음'],['🐉 드래곤','드래곤'],['🦖 티라노','티라노'],
            ['🌊 쓰나미','쓰나미'],['🌪️ 토네이도','토네이도'],['☄️ 운석','운석'],['🕳️ 블랙홀','블랙홀'],['⚡ 번개','번개'],['💚 힐','힐']
        ];
        QUICK_CHIPS.forEach(([label, cmd]) => {
            const b = document.createElement('button');
            b.type = 'button';
            b.className = 'glass hover:bg-white text-slate-800 text-[11px] font-extrabold px-2.5 py-1 rounded-full shrink-0 cursor-pointer';
            b.textContent = label;
            b.addEventListener('click', () => { if (canIExecuteCommand()) submitCommand(cmd); });
            chipBar.appendChild(b);
        });

        function showAlert(text, tone = 'info') {
            const div = document.createElement('div');
            const cls = tone === 'danger'
                ? 'bg-red-600/95 border-amber-300 text-white'
                : tone === 'time'
                ? 'bg-cyan-600/95 border-cyan-200 text-white'
                : tone === 'heal'
                ? 'bg-emerald-600/95 border-emerald-200 text-white'
                : 'glass-dark text-white border-white/25';
            div.className = `banner-anim absolute top-0 left-1/2 whitespace-nowrap px-4 py-1.5 rounded-full font-black text-xs sm:text-sm shadow-xl border ${cls}`;
            div.textContent = text;
            alertLayer.innerHTML = '';
            alertLayer.appendChild(div);
            setTimeout(() => { if (div.parentNode) div.remove(); }, 2550);
        }

        // --- 커서 고정 (Pointer Lock) & V / ESC / Enter 해제 ---
        renderer.domElement.addEventListener('click', () => {
            if (game.mode === 'play' && document.activeElement !== cmdInput) {
                try { renderer.domElement.requestPointerLock(); } catch (e) {}
            }
        });
        document.addEventListener('pointerlockchange', () => {
            const locked = document.pointerLockElement === renderer.domElement;
            if (game.mode === 'play') lockHint.classList.toggle('hidden', locked);
        });
        document.addEventListener('mousemove', e => {
            if (document.pointerLockElement === renderer.domElement && game.mode === 'play') {
                game.yaw -= e.movementX * 0.0024;
                game.pitch = Math.max(-Math.PI / 2 + 0.08, Math.min(Math.PI / 2 - 0.08, game.pitch - e.movementY * 0.0024));
            }
        });

        // 모바일 우측 화면 터치 시점 회전
        const lookTouchArea = document.getElementById('lookTouchArea');
        let lookTouchId = null, lastLookX = 0, lastLookY = 0;
        lookTouchArea.addEventListener('touchstart', e => {
            if (lookTouchId !== null) return;
            const t = e.changedTouches[0];
            lookTouchId = t.identifier; lastLookX = t.clientX; lastLookY = t.clientY;
        }, { passive: true });
        lookTouchArea.addEventListener('touchmove', e => {
            for (const t of e.changedTouches) {
                if (t.identifier === lookTouchId) {
                    const dx = t.clientX - lastLookX, dy = t.clientY - lastLookY;
                    lastLookX = t.clientX; lastLookY = t.clientY;
                    game.yaw -= dx * 0.0055;
                    game.pitch = Math.max(-Math.PI / 2 + 0.08, Math.min(Math.PI / 2 - 0.08, game.pitch - dy * 0.0055));
                }
            }
        }, { passive: true });
        const endLook = e => { for (const t of e.changedTouches) { if (t.identifier === lookTouchId) lookTouchId = null; } };
        lookTouchArea.addEventListener('touchend', endLook);
        lookTouchArea.addEventListener('touchcancel', endLook);

        // --- 키보드 & 가상 조이스틱 ---
        const keys = { w: false, a: false, s: false, d: false, jump: false };
        const joyVec = { x: 0, y: 0 };

        window.addEventListener('keydown', e => {
            if (game.mode === 'play') {
                // V 키로 즉시 포인터락 해제
                if (e.code === 'KeyV' && !['INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) {
                    if (document.pointerLockElement) document.exitPointerLock();
                    lockHint.classList.remove('hidden');
                    showAlert('🔓 커서 고정이 해제되었습니다. (화면 클릭 시 재고정)');
                    return;
                }
                if (e.key === 'Enter' && document.activeElement !== cmdInput) {
                    if (!canIExecuteCommand()) {
                        showAlert('🔒 지금은 내 턴이 아닙니다!');
                        return;
                    }
                    if (document.pointerLockElement) document.exitPointerLock();
                    setTimeout(() => cmdInput.focus(), 10);
                    return;
                }
            }
            if (['INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) return;
            if (e.code === 'KeyW' || e.code === 'ArrowUp') keys.w = true;
            if (e.code === 'KeyS' || e.code === 'ArrowDown') keys.s = true;
            if (e.code === 'KeyA' || e.code === 'ArrowLeft') keys.a = true;
            if (e.code === 'KeyD' || e.code === 'ArrowRight') keys.d = true;
            if (e.code === 'Space') { keys.jump = true; e.preventDefault(); }
        });
        window.addEventListener('keyup', e => {
            if (e.code === 'KeyW' || e.code === 'ArrowUp') keys.w = false;
            if (e.code === 'KeyS' || e.code === 'ArrowDown') keys.s = false;
            if (e.code === 'KeyA' || e.code === 'ArrowLeft') keys.a = false;
            if (e.code === 'KeyD' || e.code === 'ArrowRight') keys.d = false;
            if (e.code === 'Space') keys.jump = false;
        });

        const joyZone = document.getElementById('joystickZone');
        const joyKnob = document.getElementById('joystickKnob');
        let joyActive = false, joyId = null;
        const maxJoyR = 34;

        function updateJoystick(cx0, cy0) {
            const rect = joyZone.getBoundingClientRect();
            const cx = rect.left + rect.width / 2, cy = rect.top + rect.height / 2;
            let dx = cx0 - cx, dy = cy0 - cy;
            const d = Math.hypot(dx, dy);
            if (d > maxJoyR) { dx = (dx / d) * maxJoyR; dy = (dy / d) * maxJoyR; }
            joyKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
            joyVec.x = dx / maxJoyR; joyVec.y = dy / maxJoyR;
        }
        function resetJoystick() {
            joyActive = false; joyId = null;
            joyKnob.style.transform = 'translate(-50%, -50%)';
            joyVec.x = 0; joyVec.y = 0;
        }
        joyZone.addEventListener('touchstart', e => { e.preventDefault(); const t = e.changedTouches[0]; joyActive = true; joyId = t.identifier; updateJoystick(t.clientX, t.clientY); }, { passive: false });
        window.addEventListener('touchmove', e => { if (!joyActive) return; for (const t of e.changedTouches) { if (t.identifier === joyId) updateJoystick(t.clientX, t.clientY); } }, { passive: false });
        window.addEventListener('touchend', e => { for (const t of e.changedTouches) { if (t.identifier === joyId) resetJoystick(); } });
        joyZone.addEventListener('mousedown', e => { joyActive = true; updateJoystick(e.clientX, e.clientY); });
        window.addEventListener('mousemove', e => { if (joyActive && joyId === null) updateJoystick(e.clientX, e.clientY); });
        window.addEventListener('mouseup', () => { if (joyActive && joyId === null) resetJoystick(); });

        const jumpBtn = document.getElementById('jumpBtn');
        jumpBtn.addEventListener('touchstart', e => { e.preventDefault(); keys.jump = true; }, { passive: false });
        jumpBtn.addEventListener('mousedown', e => { e.preventDefault(); keys.jump = true; });
        jumpBtn.addEventListener('touchend', () => { keys.jump = false; });
        jumpBtn.addEventListener('mouseup', () => { keys.jump = false; });

        // --- 절차적 밝은 숲 생성 (95+ 나무, 바위, 꽃) ---
        function buildForest() {
            forestProps.forEach(p => scene.remove(p.mesh));
            forestProps = [];
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.9 });
            const pineMats = [
                new THREE.MeshStandardMaterial({ color: 0x15803d, roughness: 0.8 }),
                new THREE.MeshStandardMaterial({ color: 0x16a34a, roughness: 0.8 })
            ];
            const leafMats = [
                new THREE.MeshStandardMaterial({ color: 0x22c55e, roughness: 0.8 }),
                new THREE.MeshStandardMaterial({ color: 0x4ade80, roughness: 0.8 }),
                new THREE.MeshStandardMaterial({ color: 0x84cc16, roughness: 0.8 })
            ];
            const rockMat = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.9 });
            const flowerColors = [0xf43f5e, 0xfacc15, 0xf472b6, 0x38bdf8, 0xffffff];

            for (let i = 0; i < 95; i++) {
                const x = (Math.random() - 0.5) * (ARENA_HALF * 2 - 14);
                const z = (Math.random() - 0.5) * (ARENA_HALF * 2 - 14);
                if (Math.hypot(x, z) < 12) continue;
                const g = new THREE.Group();
                const h = 4.2 + Math.random() * 4.5;
                const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.72, h, 8), trunkMat);
                trunk.position.y = h / 2; trunk.castShadow = true; trunk.receiveShadow = true; g.add(trunk);
                if (i % 2 === 0) {
                    const c1 = new THREE.Mesh(new THREE.ConeGeometry(2.8, 4.4, 9), pineMats[0]);
                    c1.position.y = h + 0.5; c1.castShadow = true; g.add(c1);
                    const c2 = new THREE.Mesh(new THREE.ConeGeometry(2.1, 3.8, 9), pineMats[1]);
                    c2.position.y = h + 2.6; c2.castShadow = true; g.add(c2);
                    const c3 = new THREE.Mesh(new THREE.ConeGeometry(1.3, 2.8, 9), pineMats[0]);
                    c3.position.y = h + 4.4; c3.castShadow = true; g.add(c3);
                } else {
                    const mat = leafMats[i % leafMats.length];
                    const mainC = new THREE.Mesh(new THREE.DodecahedronGeometry(2.4, 1), mat);
                    mainC.position.y = h + 1.5; mainC.castShadow = true; g.add(mainC);
                    const sub1 = new THREE.Mesh(new THREE.DodecahedronGeometry(1.5, 1), mat);
                    sub1.position.set(1.4, h + 1.1, 0.7); sub1.castShadow = true; g.add(sub1);
                    const sub2 = new THREE.Mesh(new THREE.DodecahedronGeometry(1.4, 1), mat);
                    sub2.position.set(-1.3, h + 1.0, -0.8); sub2.castShadow = true; g.add(sub2);
                }
                g.position.set(x, 0, z);
                scene.add(g);
                forestProps.push({ type: '나무', mesh: g, x, y: h / 2, z, hp: 55, debrisColor: 0x16a34a, dead: false });
            }

            for (let i = 0; i < 40; i++) {
                const x = (Math.random() - 0.5) * (ARENA_HALF * 2 - 10);
                const z = (Math.random() - 0.5) * (ARENA_HALF * 2 - 10);
                const r = 0.8 + Math.random() * 1.4;
                const rock = new THREE.Mesh(new THREE.DodecahedronGeometry(r, 1), rockMat);
                rock.position.set(x, r * 0.52, z); rock.castShadow = true; rock.receiveShadow = true;
                scene.add(rock);
                forestProps.push({ type: '바위', mesh: rock, x, y: r * 0.5, z, hp: 80, debrisColor: 0x64748b, dead: false });
            }
            for (let i = 0; i < 120; i++) {
                const x = (Math.random() - 0.5) * (ARENA_HALF * 2 - 8);
                const z = (Math.random() - 0.5) * (ARENA_HALF * 2 - 8);
                const fl = new THREE.Mesh(new THREE.SphereGeometry(0.26, 6, 6), new THREE.MeshBasicMaterial({ color: flowerColors[i % flowerColors.length] }));
                fl.position.set(x, 0.24, z); scene.add(fl);
            }
        }

        // --- 고퀄리티 3D 이름표 스프라이트 ---
        function makeNameSprite(text, colorHex) {
            const c = document.createElement('canvas'); c.width = 256; c.height = 64;
            const x = c.getContext('2d');
            x.fillStyle = 'rgba(15,23,42,0.82)'; x.roundRect(14, 8, 228, 48, 24); x.fill();
            x.strokeStyle = colorHex; x.lineWidth = 4; x.stroke();
            x.fillStyle = '#fff'; x.font = 'bold 24px sans-serif'; x.textAlign = 'center'; x.textBaseline = 'middle';
            x.fillText(text, 128, 33);
            const spr = new THREE.Sprite(new THREE.SpriteMaterial({ map: new THREE.CanvasTexture(c), transparent: true }));
            spr.scale.set(3.0, 0.75, 1);
            return spr;
        }

        function createPlayerMesh(name, color, colorHex) {
            const g = new THREE.Group();
            const mat = new THREE.MeshStandardMaterial({ color, roughness: 0.45 });
            const skin = new THREE.MeshStandardMaterial({ color: 0xfde68a, roughness: 0.6 });
            const torso = new THREE.Mesh(new THREE.BoxGeometry(0.95, 1.15, 0.55), mat);
            torso.position.y = 1.45; torso.castShadow = true; g.add(torso);
            const head = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.75, 0.75), skin);
            head.position.y = 2.45; head.castShadow = true; g.add(head);
            const legL = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.9, 0.36), new THREE.MeshStandardMaterial({ color: 0x1e293b }));
            legL.position.set(-0.24, 0.45, 0); legL.castShadow = true; g.add(legL);
            const legR = legL.clone(); legR.position.x = 0.24; g.add(legR);
            const shieldMesh = new THREE.Mesh(new THREE.SphereGeometry(1.75, 14, 14), new THREE.MeshBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.24, wireframe: true }));
            shieldMesh.position.y = 1.4; shieldMesh.visible = false; g.add(shieldMesh);
            const label = makeNameSprite(name, colorHex); label.position.y = 3.5; g.add(label);
            scene.add(g);
            return { group: g, legL, legR, shieldMesh };
        }

        // --- 고퀄리티 절차적 3D 동물/몬스터 모델 빌더 ---
        function addFourLegs(g, legMat, xOff, zOff, h, r) {
            const legs = [];
            [[-xOff, zOff],[xOff, zOff],[-xOff, -zOff],[xOff, -zOff]].forEach(([lx, lz]) => {
                const l = new THREE.Mesh(new THREE.CylinderGeometry(r, r * 0.9, h, 8), legMat);
                l.position.set(lx, h / 2, lz); l.castShadow = true; g.add(l);
                legs.push(l);
            });
            return legs;
        }
        function addEyes(g, y, z, sep, color = 0x111827, r = 0.08) {
            const em = new THREE.MeshBasicMaterial({ color });
            [-sep, sep].forEach(ex => {
                const e = new THREE.Mesh(new THREE.SphereGeometry(r, 8, 8), em);
                e.position.set(ex, y, z); g.add(e);
            });
        }

        function createDetailedCreature(word, isPeaceful) {
            const g = new THREE.Group();
            let legs = [], wings = [], tail = null, scale = 1.0, bloodColor = 0xdc2626;
            let hp = isPeaceful ? 34 : 52, dmg = isPeaceful ? 0 : 12;

            if (word.includes('돼지')) {
                const pink = new THREE.MeshStandardMaterial({ color: 0xf472b6, roughness: 0.7 });
                const snoutMat = new THREE.MeshStandardMaterial({ color: 0xf9a8d4, roughness: 0.65 });
                const dark = new THREE.MeshStandardMaterial({ color: 0x831843 });
                const body = new THREE.Mesh(new THREE.SphereGeometry(0.75, 14, 12), pink);
                body.scale.set(0.95, 0.85, 1.35); body.position.set(0, 0.85, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.SphereGeometry(0.52, 12, 12), pink);
                head.position.set(0, 1.05, 0.92); head.castShadow = true; g.add(head);
                const snout = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.28, 0.22, 12), snoutMat);
                snout.rotation.x = Math.PI / 2; snout.position.set(0, 0.96, 1.42); g.add(snout);
                [-0.08, 0.08].forEach(nx => {
                    const n = new THREE.Mesh(new THREE.SphereGeometry(0.045, 6, 6), dark);
                    n.position.set(nx, 0.98, 1.52); g.add(n);
                });
                [-0.36, 0.36].forEach(ex => {
                    const ear = new THREE.Mesh(new THREE.ConeGeometry(0.18, 0.32, 6), snoutMat);
                    ear.position.set(ex, 1.48, 0.86); ear.rotation.z = ex > 0 ? -0.45 : 0.45; g.add(ear);
                });
                addEyes(g, 1.15, 1.32, 0.2, 0x111827, 0.06);
                legs = addFourLegs(g, snoutMat, 0.38, 0.52, 0.5, 0.13);
                tail = new THREE.Mesh(new THREE.TorusGeometry(0.13, 0.04, 6, 12), snoutMat);
                tail.position.set(0, 0.98, -1.05); g.add(tail);
            } else if (word.includes('양')) {
                const wool = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.95 });
                const dark = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.8 });
                for (let i = 0; i < 6; i++) {
                    const puff = new THREE.Mesh(new THREE.SphereGeometry(0.55, 10, 10), wool);
                    puff.position.set((Math.random() - 0.5) * 0.5, 1.0 + (i % 2) * 0.18, -0.5 + i * 0.22);
                    puff.castShadow = true; g.add(puff);
                }
                const head = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.62, 0.72), dark);
                head.position.set(0, 1.25, 0.95); head.castShadow = true; g.add(head);
                addEyes(g, 1.32, 1.32, 0.18, 0xffffff, 0.06);
                legs = addFourLegs(g, dark, 0.36, 0.45, 0.6, 0.11);
            } else if (word.includes('토끼')) {
                const fur = new THREE.MeshStandardMaterial({ color: 0xf1f5f9, roughness: 0.85 });
                const pink = new THREE.MeshStandardMaterial({ color: 0xfbcfe8 });
                const body = new THREE.Mesh(new THREE.SphereGeometry(0.45, 12, 12), fur);
                body.scale.set(0.9, 0.9, 1.25); body.position.set(0, 0.48, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.SphereGeometry(0.34, 12, 12), fur);
                head.position.set(0, 0.82, 0.42); head.castShadow = true; g.add(head);
                [-0.14, 0.14].forEach(ex => {
                    const ear = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.62, 0.08), fur);
                    ear.position.set(ex, 1.28, 0.36); ear.rotation.x = -0.15; g.add(ear);
                });
                const nose = new THREE.Mesh(new THREE.SphereGeometry(0.05, 6, 6), pink);
                nose.position.set(0, 0.8, 0.74); g.add(nose);
                addEyes(g, 0.88, 0.68, 0.13, 0x111827, 0.045);
                tail = new THREE.Mesh(new THREE.SphereGeometry(0.16, 8, 8), fur);
                tail.position.set(0, 0.46, -0.58); g.add(tail);
            } else if (word.includes('소')) {
                const white = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.8 });
                const black = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.85 });
                const horn = new THREE.MeshStandardMaterial({ color: 0xfef3c7 });
                const body = new THREE.Mesh(new THREE.BoxGeometry(1.15, 1.0, 2.0), white);
                body.position.set(0, 1.2, 0); body.castShadow = true; g.add(body);
                const spot = new THREE.Mesh(new THREE.BoxGeometry(1.18, 0.6, 0.7), black);
                spot.position.set(0, 1.25, 0.2); g.add(spot);
                const head = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.7, 0.82), white);
                head.position.set(0, 1.5, 1.28); head.castShadow = true; g.add(head);
                [-0.36, 0.36].forEach(hx => {
                    const h = new THREE.Mesh(new THREE.ConeGeometry(0.09, 0.38, 6), horn);
                    h.position.set(hx, 1.98, 1.22); h.rotation.z = hx > 0 ? -0.4 : 0.4; g.add(h);
                });
                addEyes(g, 1.58, 1.7, 0.22, 0x111827, 0.06);
                legs = addFourLegs(g, black, 0.42, 0.72, 0.75, 0.14);
            } else if (word.includes('늑대')) {
                const grey = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.75 });
                const darkGrey = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.8 });
                const body = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.78, 1.85), grey);
                body.position.set(0, 0.98, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.62, 0.78), darkGrey);
                head.position.set(0, 1.25, 1.15); head.castShadow = true; g.add(head);
                const snout = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.3, 0.48), grey);
                snout.position.set(0, 1.14, 1.62); g.add(snout);
                [-0.24, 0.24].forEach(ex => {
                    const ear = new THREE.Mesh(new THREE.ConeGeometry(0.14, 0.36, 4), darkGrey);
                    ear.position.set(ex, 1.68, 1.05); g.add(ear);
                });
                addEyes(g, 1.32, 1.55, 0.18, 0xf59e0b, 0.065); // 빛나는 호박색 눈
                legs = addFourLegs(g, darkGrey, 0.3, 0.68, 0.65, 0.11);
                tail = new THREE.Mesh(new THREE.ConeGeometry(0.18, 0.9, 6), darkGrey);
                tail.rotation.x = -Math.PI / 2.6; tail.position.set(0, 1.0, -1.22); g.add(tail);
            } else if (word.includes('좀비')) {
                bloodColor = 0x65a30d;
                const skin = new THREE.MeshStandardMaterial({ color: 0x4d7c0f, roughness: 0.75 });
                const shirt = new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.85 });
                const pants = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.9 });
                const torso = new THREE.Mesh(new THREE.BoxGeometry(0.88, 1.05, 0.48), shirt);
                torso.position.set(0, 1.4, 0); torso.castShadow = true; g.add(torso);
                const head = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.7, 0.7), skin);
                head.position.set(0, 2.28, 0); head.castShadow = true; g.add(head);
                addEyes(g, 2.34, 0.36, 0.16, 0xef4444, 0.065);
                [-0.6, 0.6].forEach(ax => {
                    const arm = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.28, 0.92), skin);
                    arm.position.set(ax, 1.65, 0.52); arm.castShadow = true; g.add(arm);
                });
                const legL = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.9, 0.32), pants);
                legL.position.set(-0.22, 0.45, 0); legL.castShadow = true; g.add(legL);
                const legR = legL.clone(); legR.position.x = 0.22; g.add(legR);
                legs = [legL, legR];
            } else if (word.includes('공룡') || word.includes('티라노')) {
                scale = 1.6; hp = 95; dmg = 20;
                const green = new THREE.MeshStandardMaterial({ color: 0x15803d, roughness: 0.7 });
                const belly = new THREE.MeshStandardMaterial({ color: 0x84cc16, roughness: 0.8 });
                const body = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.5, 2.4), green);
                body.position.set(0, 2.0, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.BoxGeometry(1.2, 1.0, 1.6), green);
                head.position.set(0, 3.05, 1.5); head.castShadow = true; g.add(head);
                const jaw = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.35, 1.45), belly);
                jaw.position.set(0, 2.45, 1.48); g.add(jaw);
                addEyes(g, 3.22, 2.05, 0.56, 0xfacc15, 0.11);
                tail = new THREE.Mesh(new THREE.ConeGeometry(0.65, 2.8, 7), green);
                tail.rotation.x = -Math.PI / 2; tail.position.set(0, 1.9, -2.4); g.add(tail);
                const lL = new THREE.Mesh(new THREE.BoxGeometry(0.55, 1.5, 0.65), green);
                lL.position.set(-0.55, 0.75, 0.1); lL.castShadow = true; g.add(lL);
                const lR = lL.clone(); lR.position.x = 0.55; g.add(lR);
                legs = [lL, lR];
            } else if (word.includes('드래곤')) {
                scale = 1.7; hp = 110; dmg = 24;
                const red = new THREE.MeshStandardMaterial({ color: 0xb91c1c, roughness: 0.5 });
                const wingMat = new THREE.MeshStandardMaterial({ color: 0x7f1d1d, side: THREE.DoubleSide });
                const body = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.2, 2.8), red);
                body.position.set(0, 2.8, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.BoxGeometry(1.0, 0.9, 1.4), red);
                head.position.set(0, 3.6, 1.9); head.castShadow = true; g.add(head);
                addEyes(g, 3.72, 2.55, 0.35, 0xfef08a, 0.11);
                [-1, 1].forEach(side => {
                    const wing = new THREE.Mesh(new THREE.BoxGeometry(3.8, 0.12, 1.9), wingMat);
                    wing.position.set(side * 2.4, 3.2, 0.1); g.add(wing);
                    wings.push(wing);
                });
                tail = new THREE.Mesh(new THREE.ConeGeometry(0.42, 3.2, 6), red);
                tail.rotation.x = -Math.PI / 2; tail.position.set(0, 2.7, -2.8); g.add(tail);
            } else {
                // 기타 생물 리마스터 기본형
                const col = isPeaceful ? 0xfbbf24 : 0x7c3aed;
                const mat = new THREE.MeshStandardMaterial({ color: col, roughness: 0.65 });
                const body = new THREE.Mesh(new THREE.SphereGeometry(0.68, 12, 10), mat);
                body.scale.set(0.9, 0.85, 1.3); body.position.set(0, 0.85, 0); body.castShadow = true; g.add(body);
                const head = new THREE.Mesh(new THREE.SphereGeometry(0.45, 12, 10), mat);
                head.position.set(0, 1.15, 0.78); head.castShadow = true; g.add(head);
                addEyes(g, 1.24, 1.18, 0.18, isPeaceful ? 0x111827 : 0xf43f5e, 0.06);
                legs = addFourLegs(g, mat, 0.35, 0.45, 0.55, 0.12);
            }

            const tag = makeNameSprite(`${isPeaceful ? '🌿' : '⚔️'} ${word}`, isPeaceful ? '#10b981' : '#ef4444');
            tag.position.y = (word.includes('드래곤') ? 5.2 : word.includes('공룡') || word.includes('티라노') ? 4.5 : 2.65);
            g.add(tag);
            scene.add(g);
            return { mesh: g, legs, wings, tail, hp, dmg, bloodColor, scale };
        }

        function spawnStructure(word, x, z) {
            const isExplosive = word.includes('드럼통') || word.includes('폭탄');
            const isTall = word.includes('빌딩') || word.includes('아파트') || word.includes('탑') || word.includes('성');
            const w = isTall ? 4.5 : 3.2, h = isTall ? 10 : 2.8, d = isTall ? 4.5 : 2.2;
            const color = isExplosive ? 0xdc2626 : isTall ? 0x64748b : 0xa16207;
            const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), new THREE.MeshStandardMaterial({ color, roughness: 0.7 }));
            mesh.position.set(x, h / 2, z); mesh.castShadow = true; mesh.receiveShadow = true;
            scene.add(mesh);
            entities.push({ type: word, isStructure: true, explosive: isExplosive, mesh, x, y: h / 2, z, vx: 0, vy: 0, vz: 0, hp: isExplosive ? 18 : isTall ? 140 : 75, debrisColor: color, burning: 0, frozen: 0, iceMesh: null, dead: false });
        }

        // --- 3D 잔해 & 유혈 ---
        function spawn3DDebris(x, y, z, color, count = 12) {
            for (let i = 0; i < count; i++) {
                if (debrisList.length > 130) { const old = debrisList.shift(); scene.remove(old.mesh); }
                const s = 0.25 + Math.random() * 0.45;
                const m = new THREE.Mesh(new THREE.BoxGeometry(s, s, s), new THREE.MeshStandardMaterial({ color }));
                m.position.set(x, y, z); m.castShadow = true; scene.add(m);
                debrisList.push({ mesh: m, vx: (Math.random() - 0.5) * 0.72, vy: 0.28 + Math.random() * 0.55, vz: (Math.random() - 0.5) * 0.72, rx: (Math.random() - 0.5) * 0.3, ry: (Math.random() - 0.5) * 0.3, life: 220 });
            }
        }
        function spawn3DBlood(x, y, z, color = 0xdc2626, count = 12) {
            for (let i = 0; i < count; i++) {
                if (bloodDrops.length > 140) { const old = bloodDrops.shift(); scene.remove(old.mesh); }
                const m = new THREE.Mesh(new THREE.SphereGeometry(0.14, 6, 6), new THREE.MeshBasicMaterial({ color }));
                m.position.set(x, y, z); scene.add(m);
                bloodDrops.push({ mesh: m, vx: (Math.random() - 0.5) * 0.55, vy: 0.2 + Math.random() * 0.42, vz: (Math.random() - 0.5) * 0.55, color });
            }
            playSound('hit');
        }
        function addFloorBloodStain(x, z, color = 0x991b1b) {
            if (bloodStains.length > 100) { const old = bloodStains.shift(); scene.remove(old); }
            const m = new THREE.Mesh(new THREE.CircleGeometry(0.48 + Math.random() * 0.6, 10), new THREE.MeshBasicMaterial({ color, transparent: true, opacity: 0.76 }));
            m.rotation.x = -Math.PI / 2; m.position.set(x, 0.04, z); scene.add(m);
            bloodStains.push(m);
        }

        function triggerExplosion(cx, cy, cz, radius, maxDmg, isNuke = false) {
            game.shake = Math.max(game.shake, isNuke ? 1.6 : 0.75);
            spawn3DDebris(cx, Math.max(1, cy), cz, isNuke ? 0xfacc15 : 0xf97316, isNuke ? 30 : 14);
            playSound(isNuke ? 'nuke' : 'explosion');

            // 충격파 링
            const ring = new THREE.Mesh(new THREE.TorusGeometry(radius * 0.45, 0.35, 8, 28), new THREE.MeshBasicMaterial({ color: isNuke ? 0xfef08a : 0xf97316, transparent: true, opacity: 0.85 }));
            ring.rotation.x = Math.PI / 2; ring.position.set(cx, 0.3, cz); scene.add(ring);
            setTimeout(() => scene.remove(ring), 320);

            players.forEach(p => {
                if (!p.alive) return;
                const d = Math.hypot(p.x - cx, p.z - cz);
                if (d < radius) {
                    const f = 1 - d / radius;
                    damagePlayer(p, maxDmg * f + 6, (p.x - cx) / (d || 1) * 0.65 * f, (p.z - cz) / (d || 1) * 0.65 * f);
                }
            });
            [...entities].forEach(e => {
                const d = Math.hypot(e.x - cx, e.z - cz);
                if (d < radius) {
                    if (e.isPeaceful) {
                        e.fleeTimer = 3.0;
                        e.vx = ((e.x - cx) / (d || 1)) * 0.24;
                        e.vz = ((e.z - cz) / (d || 1)) * 0.24;
                    }
                    damageEntity(e, maxDmg * (1 - d / radius) * 1.6 + 8);
                }
            });
            [...forestProps].forEach(fp => {
                if (fp.dead) return;
                const d = Math.hypot(fp.x - cx, fp.z - cz);
                if (d < radius) {
                    fp.hp -= maxDmg * (1 - d / radius) * 1.8;
                    if (fp.hp <= 0) {
                        fp.dead = true; scene.remove(fp.mesh);
                        spawn3DDebris(fp.x, 2.2, fp.z, fp.debrisColor, 10);
                    }
                }
            });
        }

        function checkVictory() {
            const alive = alivePlayers();
            if (alive.length <= 1 && game.mode === 'play') {
                game.mode = 'win';
                if (document.pointerLockElement) document.exitPointerLock();
                const w = alive[0];
                document.getElementById('winnerName').textContent = w ? `${w.name} 우승!` : '무승부!';
                document.getElementById('winnerStats').textContent = `총 턴: ${game.turnCount} · 남은 HP: ${w ? Math.round(w.hp) : 0}`;
                winOverlay.classList.remove('hidden'); winOverlay.classList.add('flex');
                crosshair.classList.add('hidden'); lockHint.classList.add('hidden');
                playSound('heal');
                return true;
            }
            return false;
        }

        function damagePlayer(p, dmg, kx = 0, kz = 0) {
            if (!p || !p.alive) return;
            let remain = Math.round(dmg);
            if (p.shield > 0) { const ab = Math.min(p.shield, remain); p.shield -= ab; remain -= ab; }
            if (remain > 0) {
                p.hp = Math.max(0, p.hp - remain);
                p.vx += kx; p.vz += kz; p.vy = Math.max(p.vy, 0.16);
                spawn3DBlood(p.x, p.y + 1.3, p.z, 0xdc2626, remain > 18 ? 14 : 6);
            }
            if (p.hp <= 0 && p.alive) {
                p.alive = false;
                spawn3DBlood(p.x, p.y + 1.3, p.z, 0xdc2626, 26);
                if (p.rig) p.rig.group.visible = false;
                showAlert(`💀 ${p.name} 탈락!`, 'danger');
                checkVictory();
            }
            updateHpChips();
        }

        function damageEntity(e, dmg) {
            if (!e || e.dead) return;
            e.hp -= dmg;
            if (!e.isStructure && dmg > 4) spawn3DBlood(e.x, e.y + 1.0, e.z, e.bloodColor, 5);
            if (e.hp <= 0) {
                e.dead = true; scene.remove(e.mesh);
                if (e.iceMesh) scene.remove(e.iceMesh);
                const idx = entities.indexOf(e); if (idx !== -1) entities.splice(idx, 1);
                if (e.isStructure) {
                    spawn3DDebris(e.x, e.y, e.z, e.debrisColor, 16);
                    if (e.explosive) setTimeout(() => triggerExplosion(e.x, 1, e.z, 10, 40, false), 50);
                } else {
                    spawn3DBlood(e.x, e.y + 1.0, e.z, e.bloodColor, 18);
                }
            }
        }

        function currentPlayer() { return players[game.turnIndex]; }
        function alivePlayers() { return players.filter(p => p.alive); }
        function myPlayer() { return players.find(p => p.uid === myPlayerId); }
        function canIExecuteCommand() {
            if (game.mode !== 'play') return false;
            const cur = currentPlayer();
            if (!cur || !cur.alive) return false;
            return isOnline ? cur.uid === myPlayerId : !cur.isAI;
        }
        function nearestPlayer(x, z, excludeId = -1) {
            let best = null, bestD = Infinity;
            players.forEach(p => {
                if (!p.alive || p.id === excludeId) return;
                const d = Math.hypot(p.x - x, p.z - z);
                if (d < bestD) { bestD = d; best = p; }
            });
            return best;
        }
        function extractCount(raw, max = 6) {
            const m = raw.match(/(\d+)/);
            return m ? Math.min(Math.max(parseInt(m[1], 10), 1), max) : 1;
        }

        // --- 대상 + 행동 (Target + Action) 명령어 처리기 ---
        function tryTargetActionCommand(norm, raw, actor) {
            let matchedAction = null, actionWord = '';
            for (const grp of ACTION_GROUPS) {
                for (const w of grp.words) {
                    if (norm.includes(w) && norm !== w) {
                        matchedAction = grp.id; actionWord = w; break;
                    }
                }
                if (matchedAction) break;
            }
            if (!matchedAction) return false;

            const targetWord = norm.replace(actionWord, '').replace(/[을를이가은는에의]/g, '').trim();
            if (!targetWord) return false;

            // 플레이어 즉사 명령 보호
            const isPlayerTarget = targetWord.includes('플레이어') || targetWord.includes('상대') || players.some(p => targetWord.includes(p.name.toLowerCase().replace(/\s+/g, '')));
            if (isPlayerTarget && matchedAction === 'kill') {
                showAlert('🛡️ 플레이어를 겨냥한 즉사 명령은 제한됩니다! (공격/재앙을 사용하세요)', 'time');
                return true;
            }

            let count = 0;
            // 생물 & 건물 대상
            [...entities].forEach(e => {
                const eKey = e.type.toLowerCase().replace(/\s+/g, '');
                if (!eKey.includes(targetWord) && !targetWord.includes(eKey)) return;
                count++;
                if (matchedAction === 'kill') damageEntity(e, 99999);
                else if (matchedAction === 'explode') { triggerExplosion(e.x, Math.max(0.8, e.y), e.z, 9, 28, false); damageEntity(e, 99999); }
                else if (matchedAction === 'burn') { e.burning = 6.0; spawn3DDebris(e.x, e.y + 1, e.z, 0xf97316, 6); }
                else if (matchedAction === 'freeze') {
                    e.frozen = 7.0;
                    if (!e.iceMesh) {
                        const ice = new THREE.Mesh(new THREE.BoxGeometry(2.4, 2.8, 2.4), new THREE.MeshStandardMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.45 }));
                        ice.position.set(e.x, Math.max(1.4, e.y), e.z); scene.add(ice); e.iceMesh = ice;
                    }
                }
                else if (matchedAction === 'grow') { e.mesh.scale.multiplyScalar(2.0); }
                else if (matchedAction === 'shrink') { e.mesh.scale.multiplyScalar(0.5); }
                else if (matchedAction === 'launch') { e.vy = 0.85; e.y += 1.5; }
            });

            // 숲의 나무 / 바위 대상
            if (matchedAction === 'kill' || matchedAction === 'explode' || matchedAction === 'burn') {
                forestProps.forEach(fp => {
                    if (fp.dead) return;
                    if (fp.type.includes(targetWord) || targetWord.includes(fp.type)) {
                        count++;
                        fp.dead = true; scene.remove(fp.mesh);
                        spawn3DDebris(fp.x, 2.2, fp.z, matchedAction === 'burn' ? 0xf97316 : fp.debrisColor, 10);
                    }
                });
            }

            if (count > 0) {
                showAlert(`⚡ "${raw}" → ${count}개 대상에 적용 완료!`, 'danger');
            } else {
                showAlert(`🔎 전장에 "${targetWord}" 대상이 없습니다.`);
            }
            return true;
        }

        // --- 명령어 실행 엔진 ---
        function executeCommandLocally(raw, actorId) {
            const actor = players.find(p => p.id === actorId) || currentPlayer();
            if (!actor) return;
            const enemy = nearestPlayer(actor.x, actor.z, actor.id) || actor;
            const norm = raw.toLowerCase().replace(/\s+/g, '');
            const count = extractCount(raw, 6);

            // 1) 시간정지 / 재개 우선 체크
            if (norm.includes('시간멈추기') || norm.includes('시간정지') || norm.includes('타임스톱') || norm === '멈춰' || norm === '정지') {
                game.timeStopTimer = 8.0; game.lastTickSec = 8;
                timeStopBadge.classList.remove('hidden'); timeStopBadge.classList.add('flex');
                timeStopTint.classList.remove('hidden');
                playSound('timestop');
                showAlert(`⏸️ ${actor.name}: 오브젝트 시간 정지!`, 'time');
                return;
            }
            if (norm.includes('시간재개') || norm.includes('재개')) {
                game.timeStopTimer = 0;
                timeStopBadge.classList.add('hidden'); timeStopBadge.classList.remove('flex');
                timeStopTint.classList.add('hidden');
                showAlert('▶️ 시간 정지 해제!', 'time');
                return;
            }

            // 2) 대상+행동 자연어 명령어 우선 처리 (`늑대 사망`, `돼지 폭발`, `좀비 얼음` 등)
            if (tryTargetActionCommand(norm, raw, actor)) return;

            // 3) 1,500+ 단어 사전 매칭
            let matchedEntry = null;
            for (const [k, v] of COMMAND_MAP.entries()) {
                if (norm.includes(k)) { matchedEntry = v; break; }
            }

            if (matchedEntry) {
                const { word, cat } = matchedEntry;
                if (cat === 'peaceful' || cat === 'aggressive') {
                    const isPeaceful = cat === 'peaceful';
                    for (let i = 0; i < count; i++) {
                        const spec = createDetailedCreature(word, isPeaceful);
                        const ang = Math.random() * Math.PI * 2;
                        const sx = Math.max(-ARENA_HALF + 4, Math.min(ARENA_HALF - 4, actor.x + Math.cos(ang) * (5 + i * 1.8)));
                        const sz = Math.max(-ARENA_HALF + 4, Math.min(ARENA_HALF - 4, actor.z + Math.sin(ang) * (5 + i * 1.8)));
                        spec.mesh.position.set(sx, 0, sz);
                        entities.push({
                            type: word, isStructure: false, isPeaceful,
                            mesh: spec.mesh, legs: spec.legs, wings: spec.wings, tail: spec.tail,
                            x: sx, y: 0, z: sz, vx: 0, vy: 0, vz: 0,
                            hp: spec.hp, dmg: spec.dmg, bloodColor: spec.bloodColor,
                            wanderTimer: 0, fleeTimer: 0, atkCd: 0, burning: 0, frozen: 0, iceMesh: null, dead: false
                        });
                    }
                    playSound('pop');
                    showAlert(isPeaceful ? `🌿 온순한 ${word} ${count}마리 소환!` : `⚔️ 중립 ${word} ${count}마리 출현!`, isPeaceful ? 'heal' : 'danger');
                    return true;
                }
                if (cat === 'structure') {
                    for (let i = 0; i < Math.min(count, 3); i++) {
                        spawnStructure(word, actor.x - Math.sin(game.yaw) * 6 + i * 3, actor.z - Math.cos(game.yaw) * 6);
                    }
                    showAlert(`🏗️ ${actor.name}: ${word} 생성!`);
                    return true;
                }
                if (cat === 'magic') {
                    if (norm.includes('치료') || norm.includes('힐') || norm.includes('회복') || norm.includes('치유')) {
                        actor.hp = Math.min(100, actor.hp + 30); playSound('heal');
                        showAlert(`💚 ${actor.name}: HP +30!`, 'heal'); updateHpChips(); return true;
                    }
                    if (norm.includes('방패') || norm.includes('배리어') || norm.includes('보호막') || norm.includes('무적')) {
                        actor.shield = Math.min(80, actor.shield + 35); playSound('heal');
                        showAlert(`🛡️ ${actor.name}: 보호막 +35!`, 'time'); updateHpChips(); return true;
                    }
                    if (norm.includes('중력') || norm.includes('무중력')) {
                        game.gravityInverted = true; game.gravityTimer = 6.0;
                        showAlert(`🌀 ${actor.name}: 중력 반전!`, 'time'); return true;
                    }
                    if (norm.includes('텔레포트') || norm.includes('순간이동')) {
                        actor.x = (Math.random() - 0.5) * 90; actor.z = (Math.random() - 0.5) * 90;
                        showAlert(`✨ ${actor.name}: 순간이동!`, 'time'); return true;
                    }
                }
                if (cat === 'disaster') {
                    if (norm.includes('쓰나미') || norm.includes('해일') || norm.includes('홍수')) {
                        const wave = new THREE.Group();
                        const body = new THREE.Mesh(new THREE.BoxGeometry(ARENA_HALF * 2, 9.5, 5.2), new THREE.MeshStandardMaterial({ color: 0x0284c7, transparent: true, opacity: 0.72 }));
                        body.position.y = 4.75; wave.add(body);
                        const foam = new THREE.Mesh(new THREE.CylinderGeometry(1.4, 1.4, ARENA_HALF * 2, 10), new THREE.MeshBasicMaterial({ color: 0xe0f2fe }));
                        foam.rotation.z = Math.PI / 2; foam.position.set(0, 9.5, 2.2); wave.add(foam);
                        wave.position.set(0, 0, -ARENA_HALF + 2); scene.add(wave);
                        hazards.push({ type: 'tsunami', mesh: wave, z: -ARENA_HALF + 2, speed: 0.45 });
                        showAlert(`🌊 ${actor.name}: 거대 ${word}!`, 'danger'); return true;
                    }
                    if (norm.includes('토네이도') || norm.includes('태풍') || norm.includes('회오리')) {
                        const tornado = new THREE.Group();
                        for (let r = 0; r < 6; r++) {
                            const ring = new THREE.Mesh(new THREE.TorusGeometry(1.2 + r * 0.75, 0.35 + r * 0.08, 8, 18), new THREE.MeshStandardMaterial({ color: 0x94a3b8, transparent: true, opacity: 0.7 }));
                            ring.rotation.x = Math.PI / 2; ring.position.y = 1.5 + r * 2.3; tornado.add(ring);
                        }
                        tornado.position.set(enemy.x, 0, enemy.z); scene.add(tornado);
                        hazards.push({ type: 'tornado', mesh: tornado, x: enemy.x, z: enemy.z, vx: (Math.random() - 0.5) * 0.35, vz: (Math.random() - 0.5) * 0.35 });
                        showAlert(`🌪️ ${actor.name}: ${word} 출현!`, 'danger'); return true;
                    }
                    if (norm.includes('번개') || norm.includes('벼락') || norm.includes('낙뢰')) {
                        const bolt = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.45, 36, 6), new THREE.MeshBasicMaterial({ color: 0xfef08a }));
                        bolt.position.set(enemy.x, 18, enemy.z); scene.add(bolt);
                        triggerExplosion(enemy.x, 1, enemy.z, 9, 28, false);
                        setTimeout(() => scene.remove(bolt), 260);
                        showAlert(`⚡ ${actor.name}: ${word}!`, 'danger'); return true;
                    }
                    if (norm.includes('블랙홀')) {
                        const bh = new THREE.Mesh(new THREE.SphereGeometry(2.6, 18, 18), new THREE.MeshBasicMaterial({ color: 0x000000 }));
                        bh.position.set((actor.x + enemy.x) * 0.5, 4, (actor.z + enemy.z) * 0.5);
                        const disk = new THREE.Mesh(new THREE.TorusGeometry(3.8, 0.3, 8, 28), new THREE.MeshBasicMaterial({ color: 0xf97316 }));
                        disk.rotation.x = Math.PI / 2; bh.add(disk);
                        const halo = new THREE.Mesh(new THREE.TorusGeometry(4.4, 0.16, 8, 28), new THREE.MeshBasicMaterial({ color: 0xa855f7 }));
                        halo.rotation.x = Math.PI / 2.2; bh.add(halo);
                        scene.add(bh);
                        hazards.push({ type: 'blackhole', mesh: bh, x: bh.position.x, y: 4, z: bh.position.z });
                        showAlert(`🕳️ ${actor.name}: 블랙홀 출현!`, 'danger'); return true;
                    }
                    const meteor = new THREE.Mesh(new THREE.DodecahedronGeometry(2.2, 1), new THREE.MeshStandardMaterial({ color: 0x7c2d12, emissive: 0xea580c }));
                    meteor.position.set(enemy.x, 36, enemy.z); scene.add(meteor);
                    hazards.push({ type: 'bomb', mesh: meteor, vy: -0.52, isNuke: norm.includes('운석') || norm.includes('지진') });
                    showAlert(`☄️ ${actor.name}: ${word} 낙하!`, 'danger'); return true;
                }
                if (cat === 'weapon') {
                    const isNuke = norm.includes('핵');
                    const b = new THREE.Mesh(new THREE.SphereGeometry(isNuke ? 1.8 : 0.9, 12, 12), new THREE.MeshStandardMaterial({ color: isNuke ? 0xfacc15 : 0x1e293b, emissive: isNuke ? 0xef4444 : 0x000000 }));
                    b.position.set(enemy.x, 26, enemy.z); scene.add(b);
                    hazards.push({ type: 'bomb', mesh: b, vy: -0.46, isNuke });
                    showAlert(`💥 ${actor.name}: ${word} 투하!`, 'danger'); return true;
                }
                if (cat === 'nature_misc') {
                    spawnStructure(word, actor.x - Math.sin(game.yaw) * 6, actor.z - Math.cos(game.yaw) * 6);
                    showAlert(`🎁 ${actor.name}: ${word} 생성!`);
                    return true;
                }
            }

            // 4) 미구현 명령어 -> 피드백에 자동 저장하고 턴 미소모
            addFeedbackCommand(raw);
            showAlert('현재 이 명령어는 구현 되어있지 않습니다!', 'danger');
            playSound('hit');
            return false;
        }

        // --- 온라인 멀티플레이 (40ms / 0.04s 동기화) ---
        function genRoomCode() {
            const c = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let o = ''; for (let i = 0; i < 6; i++) o += c[Math.floor(Math.random() * c.length)];
            return o;
        }
        function roomRef(code) { return doc(db, 'artifacts', appId, 'public', 'data', 'rooms', code); }

        function subscribeRoom(code) {
            if (roomUnsub) roomUnsub();
            roomUnsub = onSnapshot(roomRef(code), snap => {
                if (!snap.exists()) return;
                const data = snap.data();
                if (data.status === 'waiting') {
                    const box = document.getElementById('waitingPlayers'); box.innerHTML = '';
                    (data.players || []).forEach(p => {
                        const row = document.createElement('div');
                        row.className = 'flex items-center gap-2 bg-white/80 rounded-xl p-2 text-sm font-bold text-slate-800';
                        row.innerHTML = `<span class="w-3 h-3 rounded-full" style="background:${PLAYER_HEX[p.id % 4]}"></span><span>${p.name}</span>`;
                        box.appendChild(row);
                    });
                } else if (data.status === 'playing') {
                    if (game.mode === 'lobby') {
                        enterPlayMode(data.players);
                        roomCodeHud.textContent = `방: ${code}`; roomCodeHud.classList.remove('hidden');
                        syncDot.classList.remove('hidden'); syncDot.classList.add('flex');
                        startSyncLoop();
                    }
                    (data.players || []).forEach(sp => {
                        const lp = players.find(p => p.uid === sp.uid);
                        if (!lp) return;
                        if (sp.uid !== myPlayerId) {
                            lp.x += (sp.x - lp.x) * 0.5; lp.y += (sp.y - lp.y) * 0.5; lp.z += (sp.z - lp.z) * 0.5;
                            lp.rotY = sp.rotY || 0;
                        }
                        lp.hp = sp.hp; lp.shield = sp.shield; lp.alive = sp.alive;
                    });
                    game.turnIndex = data.turnIndex || 0; game.turnCount = data.turnCount || 1;
                    game.turnTimeLeft = data.turnTimeLeft ?? 25;
                    if (data.cmdSeq && data.cmdSeq > lastCmdSeq && data.lastCmd) {
                        lastCmdSeq = data.cmdSeq;
                        executeCommandLocally(data.lastCmd.text, data.lastCmd.actorId);
                    }
                    updateTurnUI(); updateHpChips(); checkVictory();
                }
            });
        }

        function startSyncLoop() {
            if (syncTimer) clearInterval(syncTimer);
            syncTimer = setInterval(async () => {
                if (!isOnline || !currentRoomCode || game.mode !== 'play' || !user) return;
                try {
                    await updateDoc(roomRef(currentRoomCode), {
                        players: players.map(p => ({ uid: p.uid, id: p.id, name: p.name, x: +p.x.toFixed(2), y: +p.y.toFixed(2), z: +p.z.toFixed(2), rotY: +p.rotY.toFixed(2), hp: Math.round(p.hp), shield: Math.round(p.shield), alive: p.alive, isAI: false })),
                        turnIndex: game.turnIndex, turnCount: game.turnCount, turnTimeLeft: +game.turnTimeLeft.toFixed(1),
                        updatedAt: Date.now()
                    });
                } catch (e) {}
            }, 40);
        }

        function clearWorld() {
            players.forEach(p => { if (p.rig) scene.remove(p.rig.group); });
            entities.forEach(e => { scene.remove(e.mesh); if (e.iceMesh) scene.remove(e.iceMesh); });
            hazards.forEach(h => scene.remove(h.mesh));
            projectiles.forEach(p => scene.remove(p.mesh));
            debrisList.forEach(d => scene.remove(d.mesh));
            bloodDrops.forEach(b => scene.remove(b.mesh));
            bloodStains.forEach(s => scene.remove(s));
            players = []; entities = []; hazards = []; projectiles = []; debrisList = []; bloodDrops = []; bloodStains = [];
        }

        function enterPlayMode(initialPlayers) {
            clearWorld();
            if (forestProps.length === 0) buildForest();
            players = initialPlayers.map((p, idx) => {
                const color = PLAYER_COLORS[idx % 4], colorHex = PLAYER_HEX[idx % 4];
                const rig = createPlayerMesh(p.name, color, colorHex);
                rig.group.position.set(p.x, p.y, p.z);
                if (p.uid === myPlayerId) rig.group.visible = false;
                return { ...p, color, colorHex, rig, vx: 0, vy: 0, vz: 0, rotY: 0, maxHp: 100 };
            });

            game.mode = 'play'; game.turnIndex = 0; game.turnCount = 1; game.turnTimeLeft = 25;
            game.timeStopTimer = 0; game.gravityInverted = false; game.gravityTimer = 0;
            game.yaw = 0; game.pitch = 0;
            timeStopBadge.classList.add('hidden'); timeStopTint.classList.add('hidden');
            lobbyOverlay.classList.add('hidden');
            winOverlay.classList.add('hidden'); winOverlay.classList.remove('flex');
            idleHud.classList.add('hidden'); turnHud.classList.remove('hidden');
            hudControls.classList.remove('hidden'); crosshair.classList.remove('hidden');
            lockHint.classList.remove('hidden');
            hpChipBar.classList.remove('hidden'); hpChipBar.classList.add('flex');
            updateTurnUI(); updateHpChips();
            showAlert(`🌲 밝은 숲 전투 시작! ${currentPlayer().name}의 턴!`);
        }

        function updateHpChips() {
            hpChipBar.innerHTML = '';
            players.forEach(p => {
                const el = document.createElement('div');
                el.className = `glass px-2.5 py-1 rounded-xl text-[11px] font-extrabold text-slate-800 flex items-center gap-1.5 ${p.alive ? '' : 'opacity-40 line-through'}`;
                el.innerHTML = `<span class="w-2.5 h-2.5 rounded-full" style="background:${p.colorHex}"></span><span>${p.name}</span><span class="text-emerald-700">${Math.round(p.hp)}</span>${p.shield > 0 ? `<span class="text-sky-600">+${Math.round(p.shield)}</span>` : ''}`;
                hpChipBar.appendChild(el);
            });
        }
        function updateTurnUI() {
            const p = currentPlayer(); if (!p) return;
            turnDot.style.background = p.colorHex;
            roundLabel.textContent = `TURN ${game.turnCount}`;
            turnName.textContent = p.name;
            turnTimerEl.textContent = Math.max(0, Math.ceil(game.turnTimeLeft));
            const myTurn = canIExecuteCommand();
            cmdInput.disabled = !myTurn;
            execBtn.disabled = !myTurn;
            cmdLockIcon.classList.toggle('hidden', myTurn);
            cmdForm.classList.toggle('opacity-60', !myTurn);
            cmdInput.placeholder = myTurn
                ? '명령어 입력 (예: 쓰나미, 돼지 3마리, 늑대 사망, 시간정지)'
                : '상대방의 턴입니다 (입력 잠김)';
            if (!myTurn && document.activeElement === cmdInput) cmdInput.blur();
            execBtn.style.opacity = myTurn ? '1' : '0.45';
        }
        function hideCountdown() {
            countdownOverlay.classList.add('hidden');
            game.lastCountdownSec = -1;
        }
        function advanceTurn() {
            hideCountdown();
            if (checkVictory()) return;
            for (let s = 1; s <= players.length; s++) {
                const next = (game.turnIndex + s) % players.length;
                if (players[next].alive) { game.turnIndex = next; break; }
            }
            game.turnCount++; game.turnTimeLeft = 25;
            game.aiThinkTimer = currentPlayer().isAI ? 1.15 : 0;
            updateTurnUI();
            showAlert(`🎯 ${currentPlayer().name}의 턴!`);
        }
        async function submitCommand(raw) {
            const text = raw.trim(); if (!text || !canIExecuteCommand()) return;
            const actor = currentPlayer();
            const ok = executeCommandLocally(text, actor.id);
            if (!ok) return; // 미구현 명령어는 턴을 소모하지 않음
            hideCountdown();
            if (isOnline && currentRoomCode) {
                const seq = lastCmdSeq + 1; lastCmdSeq = seq;
                await updateDoc(roomRef(currentRoomCode), { cmdSeq: seq, lastCmd: { text, actorId: actor.id }, updatedAt: Date.now() });
                advanceTurn();
            } else {
                advanceTurn();
            }
        }

        // --- 메인 루프 ---
        let lastTs = performance.now();
        function animate(ts) {
            requestAnimationFrame(animate);
            const dt = Math.min((ts - lastTs) / 1000, 0.05);
            lastTs = ts; game.time += dt;

            const frozen = game.timeStopTimer > 0;
            if (frozen) {
                game.timeStopTimer = Math.max(0, game.timeStopTimer - dt);
                timeStopSec.textContent = game.timeStopTimer.toFixed(1);
                const s = Math.ceil(game.timeStopTimer);
                if (s !== game.lastTickSec && s > 0) { game.lastTickSec = s; playSound('tick'); }
                if (game.timeStopTimer <= 0) {
                    timeStopBadge.classList.add('hidden'); timeStopBadge.classList.remove('flex');
                    timeStopTint.classList.add('hidden');
                    showAlert('▶️ 시간 정지 해제!', 'time');
                }
            }
            if (game.gravityTimer > 0 && !frozen) {
                game.gravityTimer -= dt;
                if (game.gravityTimer <= 0) game.gravityInverted = false;
            }
            const grav = game.gravityInverted ? -0.015 : -0.032;

            if (game.mode === 'play' && (!isOnline || isHost)) {
                game.turnTimeLeft -= dt;
                const ceilSec = Math.max(0, Math.ceil(game.turnTimeLeft));
                turnTimerEl.textContent = ceilSec;
                if (ceilSec <= 5 && ceilSec > 0) {
                    countdownOverlay.classList.remove('hidden');
                    if (ceilSec !== game.lastCountdownSec) {
                        game.lastCountdownSec = ceilSec;
                        countdownNumber.textContent = String(ceilSec);
                        countdownNumber.classList.remove('countdown-anim');
                        void countdownNumber.offsetWidth;
                        countdownNumber.classList.add('countdown-anim');
                        playSound('tick');
                    }
                } else {
                    hideCountdown();
                }
                const cur = currentPlayer();
                if (cur && cur.isAI) {
                    game.aiThinkTimer -= dt;
                    if (game.aiThinkTimer <= 0) {
                        const pool = ['돼지 2마리','토끼','늑대','좀비 2마리','쓰나미','운석','번개','토네이도','힐','방패','시간정지'];
                        executeCommandLocally(pool[Math.floor(Math.random() * pool.length)], cur.id);
                        advanceTurn();
                    }
                } else if (game.turnTimeLeft <= 0) {
                    advanceTurn();
                }
            } else if (game.mode !== 'play') {
                hideCountdown();
            }

            // 1인칭 이동 (시간정지 중에도 자유 이동)
            const me = myPlayer();
            if (me && me.alive && game.mode === 'play') {
                const fInput = (keys.w ? 1 : 0) - (keys.s ? 1 : 0) - joyVec.y;
                const rInput = (keys.d ? 1 : 0) - (keys.a ? 1 : 0) + joyVec.x;
                const forward = new THREE.Vector3(-Math.sin(game.yaw), 0, -Math.cos(game.yaw));
                const right = new THREE.Vector3(Math.cos(game.yaw), 0, -Math.sin(game.yaw));
                const move = new THREE.Vector3().addScaledVector(forward, fInput).addScaledVector(right, rInput);
                if (move.lengthSq() > 0.01) {
                    move.normalize();
                    me.vx = move.x * 0.28; me.vz = move.z * 0.28; me.rotY = game.yaw;
                    game.viewBob += dt * 11;
                }
                if (keys.jump && me.y <= 0.05) { me.vy = 0.44; keys.jump = false; playSound('jump'); }
            }

            players.forEach(p => {
                if (!p.alive) return;
                p.vy += grav; p.x += p.vx; p.y += p.vy; p.z += p.vz;
                p.vx *= 0.82; p.vz *= 0.82;
                if (p.y < 0) { p.y = 0; p.vy = 0; }
                if (p.y > 22) { p.y = 22; p.vy = 0; }
                p.x = Math.max(-ARENA_HALF + 2, Math.min(ARENA_HALF - 2, p.x));
                p.z = Math.max(-ARENA_HALF + 2, Math.min(ARENA_HALF - 2, p.z));
                p.rig.group.position.set(p.x, p.y, p.z);
                p.rig.group.rotation.y = p.rotY;
                p.rig.shieldMesh.visible = p.shield > 0;
            });

            const camP = (me && me.alive) ? me : alivePlayers()[0];
            if (camP && game.mode === 'play') {
                const bobY = Math.hypot(camP.vx, camP.vz) > 0.02 && camP.y <= 0.05 ? Math.sin(game.viewBob) * 0.08 : 0;
                camera.position.set(camP.x, camP.y + EYE_HEIGHT + bobY, camP.z);
                if (game.shake > 0.02) {
                    camera.position.x += (Math.random() - 0.5) * game.shake * 0.4;
                    camera.position.y += (Math.random() - 0.5) * game.shake * 0.4;
                    game.shake *= 0.88;
                }
                camera.rotation.set(game.pitch, game.yaw, 0, 'YXZ');
            } else {
                camera.position.set(Math.sin(game.time * 0.12) * 38, 18, Math.cos(game.time * 0.12) * 38);
                camera.lookAt(0, 2, 0);
            }

            // 오브젝트/동물/재앙/잔해/혈흔 (시간정지에 멈춤)
            if (!frozen) {
                [...entities].forEach(e => {
                    if (e.dead) return;
                    if (e.burning > 0) {
                        e.burning -= dt;
                        damageEntity(e, 9 * dt);
                        if (Math.random() < 0.25) spawn3DDebris(e.x, e.y + 1.1, e.z, 0xf97316, 1);
                    }
                    if (e.frozen > 0) {
                        e.frozen -= dt;
                        if (e.frozen <= 0 && e.iceMesh) { scene.remove(e.iceMesh); e.iceMesh = null; }
                        return;
                    }
                    if (e.y > 0 || e.vy !== 0) {
                        e.vy += grav; e.y += e.vy;
                        if (e.y <= 0) { e.y = 0; e.vy = 0; }
                    }
                    if (e.isStructure) {
                        e.mesh.position.set(e.x, e.y, e.z);
                        return;
                    }

                    // 생물 다리/날개 애니메이션
                    if (e.legs) e.legs.forEach((l, idx) => { l.rotation.x = Math.sin(game.time * 9 + idx * Math.PI) * 0.35; });
                    if (e.wings) e.wings.forEach((w, idx) => { w.rotation.z = Math.sin(game.time * 7) * 0.45 * (idx === 0 ? -1 : 1); });

                    if (e.isPeaceful) {
                        if (e.fleeTimer > 0) { e.fleeTimer -= dt; }
                        else {
                            e.wanderTimer -= dt;
                            if (e.wanderTimer <= 0) {
                                e.wanderTimer = 2 + Math.random() * 3;
                                const a = Math.random() * Math.PI * 2;
                                e.vx = Math.cos(a) * 0.055; e.vz = Math.sin(a) * 0.055;
                            }
                        }
                        e.x = Math.max(-ARENA_HALF + 3, Math.min(ARENA_HALF - 3, e.x + e.vx));
                        e.z = Math.max(-ARENA_HALF + 3, Math.min(ARENA_HALF - 3, e.z + e.vz));
                        if (Math.hypot(e.vx, e.vz) > 0.005) e.mesh.rotation.y = Math.atan2(e.vx, e.vz);
                        const hop = e.type.includes('토끼') ? Math.abs(Math.sin(game.time * 7 + e.x)) * 0.5 : 0;
                        e.mesh.position.set(e.x, e.y + hop, e.z);
                    } else {
                        const t = nearestPlayer(e.x, e.z, -1);
                        if (t) {
                            const dx = t.x - e.x, dz = t.z - e.z, d = Math.hypot(dx, dz) || 1;
                            if (d > 1.8) { e.x += (dx / d) * 0.095; e.z += (dz / d) * 0.095; e.mesh.rotation.y = Math.atan2(dx, dz); }
                            if (e.atkCd > 0) e.atkCd--;
                            if (d < 2.2 && e.atkCd <= 0) { damagePlayer(t, e.dmg, (dx / d) * 0.35, (dz / d) * 0.35); e.atkCd = 55; }
                        }
                        e.mesh.position.set(e.x, e.y, e.z);
                    }
                });

                for (let i = projectiles.length - 1; i >= 0; i--) {
                    const p = projectiles[i];
                    p.mesh.position.x += p.vx; p.mesh.position.y += p.vy; p.mesh.position.z += p.vz; p.life--;
                    const hit = players.find(pl => pl.alive && pl.id !== p.ownerId && Math.hypot(pl.x - p.mesh.position.x, pl.z - p.mesh.position.z) < 2.0);
                    if (hit || p.mesh.position.y <= 0.4 || p.life <= 0) {
                        triggerExplosion(p.mesh.position.x, Math.max(0.6, p.mesh.position.y), p.mesh.position.z, 7.5, p.dmg, false);
                        scene.remove(p.mesh); projectiles.splice(i, 1);
                    }
                }

                for (let i = hazards.length - 1; i >= 0; i--) {
                    const h = hazards[i];
                    if (h.type === 'tsunami') {
                        h.z += h.speed; h.mesh.position.z = h.z;
                        players.forEach(p => { if (p.alive && Math.abs(p.z - h.z) < 3.2) { p.vz += 0.25; damagePlayer(p, 0.5, 0, 0.25); } });
                        if (h.z > ARENA_HALF + 8) { scene.remove(h.mesh); hazards.splice(i, 1); }
                    } else if (h.type === 'tornado') {
                        h.x += h.vx; h.z += h.vz;
                        if (Math.abs(h.x) > ARENA_HALF - 4) h.vx *= -1;
                        if (Math.abs(h.z) > ARENA_HALF - 4) h.vz *= -1;
                        h.mesh.position.set(h.x, 0, h.z); h.mesh.rotation.y += 0.22;
                        players.forEach(p => { if (p.alive && Math.hypot(p.x - h.x, p.z - h.z) < 6.5) { p.vy += 0.06; damagePlayer(p, 0.25, 0, 0); } });
                    } else if (h.type === 'blackhole') {
                        h.mesh.rotation.y += 0.09;
                        players.forEach(p => {
                            if (!p.alive) return;
                            const dx = h.x - p.x, dz = h.z - p.z, d = Math.hypot(dx, dz) || 1;
                            if (d < 18) { p.vx += (dx / d) * 0.045; p.vz += (dz / d) * 0.045; }
                            if (d < 3.2) damagePlayer(p, 0.4, 0, 0);
                        });
                    } else if (h.type === 'bomb') {
                        h.mesh.position.y += h.vy;
                        if (h.mesh.position.y <= 0.8) {
                            triggerExplosion(h.mesh.position.x, 0.8, h.mesh.position.z, h.isNuke ? 22 : 10, h.isNuke ? 54 : 30, !!h.isNuke);
                            scene.remove(h.mesh); hazards.splice(i, 1);
                        }
                    }
                }

                for (let i = debrisList.length - 1; i >= 0; i--) {
                    const d = debrisList[i];
                    d.vy += -0.025;
                    d.mesh.position.x += d.vx; d.mesh.position.y += d.vy; d.mesh.position.z += d.vz;
                    d.mesh.rotation.x += d.rx; d.mesh.rotation.y += d.ry;
                    if (d.mesh.position.y < 0.2) { d.mesh.position.y = 0.2; d.vy *= -0.35; d.vx *= 0.8; d.vz *= 0.8; }
                    if (--d.life <= 0) { scene.remove(d.mesh); debrisList.splice(i, 1); }
                }

                for (let i = bloodDrops.length - 1; i >= 0; i--) {
                    const b = bloodDrops[i];
                    b.vy += -0.025;
                    b.mesh.position.x += b.vx; b.mesh.position.y += b.vy; b.mesh.position.z += b.vz;
                    if (b.mesh.position.y <= 0.06) {
                        addFloorBloodStain(b.mesh.position.x, b.mesh.position.z, b.color);
                        scene.remove(b.mesh); bloodDrops.splice(i, 1);
                    }
                }
            }

            renderer.render(scene, camera);
        }

        // --- 로비 이벤트 ---
        document.querySelectorAll('.aiCountBtn').forEach(btn => {
            btn.addEventListener('click', () => {
                selectedAiCount = parseInt(btn.dataset.ai, 10);
                document.querySelectorAll('.aiCountBtn').forEach(b => {
                    b.className = 'aiCountBtn flex-1 py-1.5 rounded-xl text-xs font-black bg-white/70 text-slate-700 border border-slate-300 cursor-pointer';
                });
                btn.className = 'aiCountBtn flex-1 py-1.5 rounded-xl text-xs font-black bg-emerald-600 text-white cursor-pointer';
            });
        });

        document.getElementById('startLocalBtn').addEventListener('click', () => {
            isOnline = false; isHost = true; currentRoomCode = null; myPlayerId = 'local-0';
            const myName = (myNameInput.value || '플레이어 1').trim();
            const list = [{ uid: 'local-0', id: 0, name: myName, x: 0, y: 0, z: 12, hp: 100, shield: 0, alive: true, isAI: false }];
            for (let i = 1; i <= selectedAiCount; i++) {
                const ang = (i / (selectedAiCount + 1)) * Math.PI * 2;
                list.push({ uid: `ai-${i}`, id: i, name: `AI ${i}`, x: Math.cos(ang) * 18, y: 0, z: Math.sin(ang) * 18, hp: 100, shield: 0, alive: true, isAI: true });
            }
            enterPlayMode(list);
            roomCodeHud.classList.add('hidden'); syncDot.classList.add('hidden');
        });

        document.getElementById('createRoomBtn').addEventListener('click', async () => {
            lobbyStatus.textContent = '서버 연결 중...';
            if (!firebaseReady) await initFirebase();
            if (!firebaseReady) { lobbyStatus.textContent = '⚠️ 온라인 서버 미지원 환경. [혼자 / AI 대전]을 이용하세요!'; return; }
            const code = genRoomCode();
            myPlayerId = user.uid; currentRoomCode = code; isOnline = true; isHost = true;
            const myName = (myNameInput.value || '방장').trim();
            await setDoc(roomRef(code), {
                status: 'waiting', hostUid: myPlayerId, turnIndex: 0, turnCount: 1, turnTimeLeft: 25,
                players: [{ uid: myPlayerId, id: 0, name: myName, x: 0, y: 0, z: 12, rotY: 0, hp: 100, shield: 0, alive: true, isAI: false }],
                cmdSeq: 0, lastCmd: null, updatedAt: Date.now()
            });
            subscribeRoom(code);
            document.getElementById('lobbyMainActions').classList.add('hidden');
            document.getElementById('waitingRoomBox').classList.remove('hidden');
            document.getElementById('displayRoomCode').textContent = code;
            document.getElementById('hostStartBtn').classList.remove('hidden');
            lobbyStatus.textContent = '다른 기기에서 방 코드를 입력하고 시작하세요!';
        });

        document.getElementById('joinRoomBtn').addEventListener('click', async () => {
            const code = joinCodeInput.value.trim().toUpperCase();
            if (code.length < 4) { lobbyStatus.textContent = '방 코드 6자리를 입력하세요.'; return; }
            if (!firebaseReady) await initFirebase();
            if (!firebaseReady) { lobbyStatus.textContent = '⚠️ 온라인 서버 미지원 환경. [혼자 / AI 대전]을 이용하세요!'; return; }
            const snap = await getDoc(roomRef(code));
            if (!snap.exists()) { lobbyStatus.textContent = '없는 방 코드입니다.'; return; }
            const data = snap.data();
            myPlayerId = user.uid; currentRoomCode = code; isOnline = true; isHost = false;
            const myName = (myNameInput.value || `플레이어 ${data.players.length + 1}`).trim();
            const np = { uid: myPlayerId, id: data.players.length, name: myName, x: 10, y: 0, z: -10, rotY: 0, hp: 100, shield: 0, alive: true, isAI: false };
            await updateDoc(roomRef(code), { players: [...data.players, np], updatedAt: Date.now() });
            subscribeRoom(code);
            document.getElementById('lobbyMainActions').classList.add('hidden');
            document.getElementById('waitingRoomBox').classList.remove('hidden');
            document.getElementById('displayRoomCode').textContent = code;
            document.getElementById('hostStartBtn').classList.add('hidden');
            lobbyStatus.textContent = '방장이 시작하기를 기다리는 중...';
        });

        document.getElementById('hostStartBtn').addEventListener('click', async () => {
            if (isHost && currentRoomCode) await updateDoc(roomRef(currentRoomCode), { status: 'playing', updatedAt: Date.now() });
        });
        document.getElementById('copyCodeBtn').addEventListener('click', () => {
            const ta = document.createElement('textarea');
            ta.value = document.getElementById('displayRoomCode').textContent;
            document.body.appendChild(ta); ta.select(); document.execCommand('copy'); ta.remove();
            showAlert('📋 방 코드가 복사되었습니다!');
        });
        document.getElementById('leaveRoomBtn').addEventListener('click', () => {
            if (roomUnsub) { roomUnsub(); roomUnsub = null; }
            if (syncTimer) { clearInterval(syncTimer); syncTimer = null; }
            isOnline = false; currentRoomCode = null;
            document.getElementById('waitingRoomBox').classList.add('hidden');
            document.getElementById('lobbyMainActions').classList.remove('hidden');
            lobbyStatus.textContent = '';
        });
        document.getElementById('lobbyBtn').addEventListener('click', () => {
            if (syncTimer) { clearInterval(syncTimer); syncTimer = null; }
            if (document.pointerLockElement) document.exitPointerLock();
            hideCountdown();
            game.mode = 'lobby';
            winOverlay.classList.add('hidden'); winOverlay.classList.remove('flex');
            lobbyOverlay.classList.remove('hidden');
            turnHud.classList.add('hidden'); hudControls.classList.add('hidden');
            hpChipBar.classList.add('hidden'); crosshair.classList.add('hidden');
            lockHint.classList.add('hidden'); idleHud.classList.remove('hidden');
            syncDot.classList.add('hidden');
            renderFeedbackList();
        });
        document.getElementById('copyFeedbackBtn').addEventListener('click', () => {
            if (feedbackItems.length === 0) { showAlert('복사할 피드백이 없습니다.'); return; }
            const text = feedbackItems.map(i => i.count > 1 ? `${i.text} (×${i.count})` : i.text).join('\n');
            const ta = document.createElement('textarea');
            ta.value = text; document.body.appendChild(ta); ta.select();
            document.execCommand('copy'); ta.remove();
            showAlert('📋 피드백 목록이 복사되었습니다!');
        });
        document.getElementById('clearFeedbackBtn').addEventListener('click', () => {
            if (!isAdmin) {
                showAlert('🔒 관리자 인증 후 피드백을 비울 수 있습니다.', 'danger');
                openAdminModal();
                return;
            }
            clearAllFeedbacks();
        });
        document.getElementById('adminAuthBtn').addEventListener('click', () => {
            if (isAdmin) { showAlert('✅ 이미 관리자 인증이 완료되었습니다.', 'heal'); return; }
            openAdminModal();
        });
        document.getElementById('adminCancelBtn').addEventListener('click', closeAdminModal);
        document.getElementById('adminConfirmBtn').addEventListener('click', () => {
            const inp = document.getElementById('adminCodeInput');
            const err = document.getElementById('adminError');
            const entered = inp.value.normalize('NFC').replace(/\s+/g, '');
            const expected = ADMIN_CODE.normalize('NFC').replace(/\s+/g, '');
            if (entered === expected) {
                isAdmin = true;
                updateAdminUI();
                closeAdminModal();
                showAlert('✅ 관리자 인증이 완료되었습니다!', 'heal');
            } else {
                err.textContent = '관리자 코드가 올바르지 않습니다.';
                inp.select();
            }
        });
        document.getElementById('adminCodeInput').addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.isComposing) { e.preventDefault(); document.getElementById('adminConfirmBtn').click(); }
        });
        document.getElementById('adminCodeInput').addEventListener('keydown', (e) => {
            if (e.key === 'Enter') { e.preventDefault(); document.getElementById('adminConfirmBtn').click(); }
        });
        document.getElementById('addManualFeedbackBtn').addEventListener('click', () => {
            const inp = document.getElementById('manualFeedbackInput');
            if (inp.value.trim()) { addFeedbackCommand(inp.value.trim()); inp.value = ''; }
        });
        document.getElementById('playAgainBtn').addEventListener('click', () => document.getElementById('startLocalBtn').click());
        document.getElementById('backLobbyBtn').addEventListener('click', () => document.getElementById('lobbyBtn').click());
        document.getElementById('muteBtn').addEventListener('click', () => {
            muted = !muted;
            document.getElementById('muteBtn').textContent = muted ? '🔇' : '🔊';
        });
        cmdForm.addEventListener('submit', e => {
            e.preventDefault();
            if (cmdInput.value.trim()) { submitCommand(cmdInput.value); cmdInput.value = ''; cmdInput.blur(); }
        });

        window.onload = async () => {
            buildForest();
            updateAdminUI();
            renderFeedbackList();
            await initFirebase();
            subscribeFeedbacks();
            lastTs = performance.now();
            requestAnimationFrame(animate);
        };
    </script>
</body>
</html>
