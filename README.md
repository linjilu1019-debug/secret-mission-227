# secret-mission-227
A secret surprise for my boyfriend 💗

<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>給最辛苦的你 💗</title>

<style>
/* 基本重置與字型 */
* { box-sizing: border-box; }
body {
  margin: 0;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang TC", "Noto Sans TC", sans-serif;
  background: linear-gradient(135deg,#fff1f5,#ffe1eb);
  color: #5b3b45;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  overflow-x: hidden;
}

/* 主卡片 */
.card {
  width: min(430px,100%);
  background: rgba(255,255,255,0.94);
  border-radius: 30px;
  padding: 30px 22px;
  text-align: center;
  box-shadow: 0 15px 45px rgba(150,70,95,0.18);
}

/* Emoji（裝飾） */
.emoji { font-size: 58px; animation: float 2.5s ease-in-out infinite; }
@keyframes float { 50% { transform: translateY(-8px); } }

/* 標題 */
h1 { font-size: 27px; margin: 10px 0; }

/* 說明 */
.sub { line-height: 1.8; color: #876773; font-size: 15px; }

/* 輸入（密碼） */
.sr-only {
  position: absolute !important;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0,0,0,0);
  white-space: nowrap; border: 0;
}
input {
  width: 100%;
  padding: 15px;
  border: 2px solid #ffd0dc;
  border-radius: 16px;
  text-align: center;
  font-size: 22px;
  letter-spacing: 4px;
  outline: none;
  margin: 18px 0 10px;
  background: #fffafa;
}
input:focus { border-color: #ff9db5; box-shadow: 0 0 0 3px rgba(255,157,181,0.12); }

/* 按鈕 */
button {
  border: none;
  border-radius: 18px;
  padding: 14px 20px;
  font-size: 16px;
  font-weight: 700;
  background: #ff8fab;
  color: white;
  box-shadow: 0 7px 18px rgba(255,143,171,0.3);
  cursor: pointer;
  transition: 0.2s;
}
button:active { transform: scale(0.96); }
button[type="button"].muted {
  background: #fff7f9; color: #6d4a55; border: 2px solid #ffd8e2; box-shadow: none;
}

/* focus 可見性（鍵盤使用者）*/
button:focus-visible, input:focus-visible, .choice:focus-visible {
  outline: 3px solid rgba(255,157,181,0.28);
  outline-offset: 2px;
}

/* 隱藏 */
.hidden { display: none; }

/* 六個選項 */
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 20px;
}
.choice {
  background: #fff7f9;
  border: 2px solid #ffd8e2;
  color: #6d4a55;
  box-shadow: none;
  min-height: 115px;
  transition: 0.2s;
  text-align: center;
  padding: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.choice:hover { transform: translateY(-3px); }
.choice .big { font-size: 35px; display: block; margin-bottom: 6px; }
.choice.selected {
  background: #ffe0e9; border-color: #ff9db5; transform: scale(0.97);
}

/* 小訊息 */
.message {
  background: #fff6f8;
  border-radius: 18px;
  padding: 16px;
  margin-top: 18px;
  line-height: 1.8;
}

/* 進度 */
.progress { font-size: 13px; color: #a17784; margin-top: 14px; }

/* 小提示 */
.small { font-size: 13px; color: #a17784; margin-top: 14px; }

/* 情書 */
.letter {
  text-align: left;
  background: #fff6f8;
  border-radius: 20px;
  padding: 22px;
  margin-top: 18px;
  font-size: 16px;
  line-height: 2;
}

/* 愛心動畫 */
.heart {
  position: fixed;
  pointer-events: none;
  animation: rise 4s linear forwards;
  font-size: 22px;
  z-index: 999;
}
@keyframes rise {
  from { transform: translateY(0) scale(0.8); opacity: 0; }
  15% { opacity: 1; }
  to { transform: translateY(-110vh) rotate(20deg); opacity: 0; }
}

/* 密碼錯誤 */
.shake { animation: shake 0.35s; }
@keyframes shake {
  25% { transform: translateX(-7px); }
  50% { transform: translateX(7px); }
  75% { transform: translateX(-5px); }
}

/* 成功 */
.success { font-size: 14px; color: #c85c78; margin-top: 12px; }

/* 小按鈕列 */
.controls { display:flex; gap:8px; justify-content:center; margin-top:12px; }
</style>
</head>

<body>
<div class="card" role="main" aria-labelledby="pageTitle">

<!-- 第一頁：密碼 -->
<section id="lock" aria-labelledby="lockHeading">
  <div class="emoji" aria-hidden="true">💌</div>

  <h1 id="lockHeading">叮咚！你有一份秘密訊息</h1>

  <div class="sub">這是一份女朋友偷偷準備的驚喜。<br>只有最重要的人才可以打開喔 🤫💗</div>

  <label for="code" class="sr-only">輸入紀念日（例如 2/27 或 227）</label>
  <input id="code" type="tel" inputmode="numeric" maxlength="5" placeholder="輸入紀念日" aria-describedby="codeHint" />

  <div class="controls">
    <button id="unlockBtn" type="button">🔓 解鎖驚喜</button>
    <button id="resetBtn" type="button" class="muted">重設進度</button>
  </div>

  <div id="error" class="small" role="alert" aria-live="assertive"></div>

  <div id="codeHint" class="small">提示：是我們的紀念日 💗</div>
</section>

<!-- 第二頁：六個獎勵 -->
<section id="game" class="hidden" aria-labelledby="gameHeading">
  <div class="emoji" aria-hidden="true">🫶🏻</div>

  <h1 id="gameHeading">歡迎回來，我的超級英雄</h1>

  <div class="sub">今天也辛苦你了。<br>現在選一個你想要的獎勵吧！</div>

  <div class="grid" id="choicesGrid">
    <!-- 按鈕以 data-* 儲存標題與說明，JS 綁定事件 -->
    <button type="button" class="choice" data-title="🫂 抱抱兌換券" data-text="今天的抱抱不限時、不限次數。想抱多久就抱多久。" aria-pressed="false">
      <span class="big" aria-hidden="true">🫂</span>
      給一個抱抱
    </button>

    <button type="button" class="choice" data-title="💋 親一下兌換券" data-text="這張券可以兌換女朋友的親親一枚（以上）💋" aria-pressed="false">
      <span class="big" aria-hidden="true">💋</span>
      親一下
    </button>

    <button type="button" class="choice" data-title="💆🏻 按摩兌換券" data-text="肩膀、背、手手都可以指定，今天讓你當一下被服務的人。" aria-pressed="false">
      <span class="big" aria-hidden="true">💆🏻</span>
      按摩一下
    </button>

    <button type="button" class="choice" data-title="🔋 充電兌換券" data-text="今天的疲憊通通交給我，女朋友負責幫你充電。" aria-pressed="false">
      <span class="big" aria-hidden="true">🔋</span>
      幫你充電
    </button>

    <button type="button" class="choice" data-title="☕ 咖啡兌換券" data-text="下次見面請你喝一杯，讓辛苦的你補充一點能量。" aria-pressed="false">
      <span class="big" aria-hidden="true">☕</span>
      一杯咖啡
    </button>

    <button type="button" class="choice" data-title="🏠 下班獎勵券" data-text="下班後什麼都不用想，只要來找我，我負責把你哄好。" aria-pressed="false">
      <span class="big" aria-hidden="true">🏠</span>
      下班獎勵
    </button>
  </div>

  <div id="progress" class="progress">已收下 0 / 6 個獎勵</div>

  <div id="message" class="message hidden" role="status" aria-live="polite"></div>
</section>

<!-- 第三頁：情書 -->
<section id="letterPage" class="hidden" aria-labelledby="letterHeading">
  <div class="emoji" aria-hidden="true">💗</div>

  <h1 id="letterHeading">六個獎勵全部解鎖！</h1>

  <div class="success">🎉 恭喜你，全部收集完成！</div>

  <div class="letter" id="letterContent">
    親愛的你：<br><br>
    今天辛苦了。<br>
    不管今天遇到什麼事情、累不累、心情好不好，都要記得，有一個人在下班後等你。<br><br>
    謝謝你每天認真工作，也謝謝你成為我的男朋友。<br>
    我可能沒有辦法替你承擔所有辛苦，但我希望你每次累的時候，都知道我會一直站在你這邊。<br><br>
    <b>2/27 是我們的紀念日，<br>而我想和你一起過很多很多個 2/27。</b><br><br>
    所以今天先給你一個任性的要求：<br><br>
    <b>下班之後，記得把自己交給我一下。🥺</b><br><br>
    愛你的女朋友 💗
  </div>

  <button style="margin-top:18px" id="repeatHeartsBtn" type="button">💗 再收一次愛心</button>
</section>
</div>

<script>
/* ======= 常數與元素 ======= */
const UNLOCK_KEY = 'gift_unlocked';
const SELECTED_KEY = 'gift_selected';

const lockSection = document.getElementById('lock');
const gameSection = document.getElementById('game');
const letterSection = document.getElementById('letterPage');

const codeInput = document.getElementById('code');
const unlockBtn = document.getElementById('unlockBtn');
const resetBtn = document.getElementById('resetBtn');
const errorEl = document.getElementById('error');

const choicesGrid = document.getElementById('choicesGrid');
const choiceButtons = Array.from(document.querySelectorAll('.choice'));
const progressEl = document.getElementById('progress');
const messageEl = document.getElementById('message');
const repeatHeartsBtn = document.getElementById('repeatHeartsBtn');

/* ======= 初始化：還原狀態 ======= */
document.addEventListener('DOMContentLoaded', () => {
  // 如果之前已解鎖，直接跳到 game 或 letter
  const unlocked = localStorage.getItem(UNLOCK_KEY) === '1';
  const stored = JSON.parse(localStorage.getItem(SELECTED_KEY) || '[]');

  // 綁定按鈕事件
  unlockBtn.addEventListener('click', unlock);
  resetBtn.addEventListener('click', resetProgress);
  repeatHeartsBtn.addEventListener('click', () => hearts(12));

  // Enter 鍵也能解鎖
  codeInput.addEventListener('keydown', (e) => { if (e.key === 'Enter') unlock(); });

  // 綁定每個選項
  choiceButtons.forEach(btn => {
    btn.addEventListener('click', () => pick(btn));
    // 將 data-title name 儲存為可辨識 key
    btn.dataset.key = btn.dataset.title;
  });

  // 還原已選項
  if (Array.isArray(stored) && stored.length) {
    stored.forEach(key => {
      const btn = choiceButtons.find(b => b.dataset.key === key);
      if (btn) {
        markSelected(btn, false);
      }
    });
  }

  updateProgress();

  if (unlocked) {
    lockSection.classList.add('hidden');
    // 若已收集 6 個則顯示情書
    if (stored.length === choiceButtons.length) {
      showLetter();
    } else {
      gameSection.classList.remove('hidden');
      hearts(12);
    }
  }
});

/* ======= 解鎖邏輯 ======= */
function unlock() {
  const value = codeInput.value.replace(/\s/g, '');
  // 允許輸入 2/27 或 227（前端仍可看到 - 若需機密請移至後端）
  if (value === '2/27' || value === '227') {
    localStorage.setItem(UNLOCK_KEY, '1');
    errorEl.textContent = '';
    lockSection.classList.add('hidden');
    gameSection.classList.remove('hidden');
    hearts(20);
  } else {
    errorEl.textContent = '欸～好像不是這個日期，再想一下 🥺';
    codeInput.classList.remove('shake');
    // 重新觸發 CSS 動畫
    void codeInput.offsetWidth;
    codeInput.classList.add('shake');
    codeInput.focus();
  }
}

/* ======= 選取/進度管理 ======= */
function pick(button) {
  const title = button.dataset.title;
  const text = button.dataset.text;

  // 如果尚未選取（不要重複加）
  if (button.getAttribute('aria-pressed') !== 'true') {
    markSelected(button, true);
    saveSelected();
  }

  // 顯示兌換訊息（使用安全方式建立 DOM）
  messageEl.classList.remove('hidden');
  messageEl.innerHTML = '';
  const b = document.createElement('b');
  b.textContent = title;
  const p = document.createElement('div');
  p.textContent = text;
  messageEl.appendChild(b);
  messageEl.appendChild(document.createElement('br'));
  messageEl.appendChild(p);

  updateProgress();
  hearts(8);

  // 若全部選完
  const selectedCount = getSelected().length;
  if (selectedCount === choiceButtons.length) {
    setTimeout(() => {
      gameSection.classList.add('hidden');
      showLetter();
      hearts(12);
      hearts(12);
      hearts(12);
    }, 900);
  }
}

function markSelected(button, announce) {
  button.classList.add('selected');
  button.setAttribute('aria-pressed', 'true');
  // 若 announce 為 true，短暫在 message 顯示已加入
  if (announce) {
    // (用作可及性提示)
    messageEl.classList.remove('hidden');
    messageEl.textContent = `${button.dataset.title} 已加入收藏。`;
    setTimeout(() => {
      // 不自動隱藏 message，讓使用者看見描述（僅在 pick 中我們會替換內容）
    }, 500);
  }
}

function getSelected() {
  return choiceButtons.filter(b => b.getAttribute('aria-pressed') === 'true').map(b => b.dataset.key);
}

function saveSelected() {
  const keys = getSelected();
  localStorage.setItem(SELECTED_KEY, JSON.stringify(keys));
}

function updateProgress() {
  const count = getSelected().length;
  progressEl.textContent = `已收下 ${count} / ${choiceButtons.length} 個獎勵`;
}

/* ======= 顯示情書 ======= */
function showLetter() {
  letterSection.classList.remove('hidden');
  hearts(10);
}

/* ======= hearts 特效（封裝） ======= */
function hearts(n = 12) {
  const emojis = ["💗","💕","💖","💞","💓"];
  for (let i = 0; i < n; i++) {
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.textContent = emojis[Math.floor(Math.random()*emojis.length)];
    heart.style.left = Math.random()*100 + 'vw';
    heart.style.bottom = '-30px';
    heart.style.animationDelay = (Math.random()*0.8) + 's';
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 4500);
  }
}

/* ======= 重設 ======= */
function resetProgress() {
  if (!confirm('確定要重設進度嗎？這會清除已選獎勵與解鎖狀態。')) return;
  localStorage.removeItem(UNLOCK_KEY);
  localStorage.removeItem(SELECTED_KEY);
  // 還原 UI
  codeInput.value = '';
  codeInput.focus();
  errorEl.textContent = '';
  lockSection.classList.remove('hidden');
  gameSection.classList.add('hidden');
  letterSection.classList.add('hidden');
  messageEl.classList.add('hidden');
  // reset buttons
  choiceButtons.forEach(b => {
    b.classList.remove('selected');
    b.setAttribute('aria-pressed', 'false');
  });
  updateProgress();
}
</script>
</body>
</html>
