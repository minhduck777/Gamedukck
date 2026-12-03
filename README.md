<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vòng Đu Quay 🎡</title>
  <style>
    :root {
      --bg-dark: #0f172a;
      --bg-card: #1e293b;
      --gold: #f59e0b;
      --gold-light: #fde047;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --danger: #ef4444;
      --success: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #1e1b4b, var(--bg-dark));
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      overflow-x: hidden;
    }

    /* Màn hình đăng nhập */
    #auth-screen {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      width: 100%;
      padding: 16px;
    }

    .auth-box {
      background: var(--bg-card);
      border: 1px solid rgba(245, 158, 11, 0.45);
      border-radius: 20px;
      padding: 32px 28px;
      width: 100%;
      max-width: 400px;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.55);
      text-align: center;
    }

    .auth-box h1 {
      font-size: 28px;
      color: var(--gold-light);
      margin-bottom: 8px;
    }

    .auth-box p {
      color: var(--text-muted);
      font-size: 14px;
      margin-bottom: 22px;
    }

    .auth-error {
      display: none;
      background: rgba(239, 68, 68, 0.15);
      border: 1px solid var(--danger);
      color: #fca5a5;
      font-size: 13px;
      padding: 10px 12px;
      border-radius: 10px;
      margin-bottom: 16px;
      text-align: left;
    }

    .input-group {
      text-align: left;
      margin-bottom: 16px;
    }

    .input-group label {
      display: block;
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .input-group input {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #fff;
      font-size: 15px;
      outline: none;
      transition: border-color 0.2s;
    }

    .input-group input:focus {
      border-color: var(--gold);
    }

    .btn-primary {
      width: 100%;
      padding: 13px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, #fde047, #f59e0b, #d97706);
      color: #000;
      font-weight: 800;
      font-size: 16px;
      cursor: pointer;
      transition: transform 0.15s, opacity 0.15s;
      box-shadow: 0 6px 18px rgba(245, 158, 11, 0.35);
    }

    .btn-primary:hover {
      opacity: 0.94;
      transform: translateY(-1px);
    }

    .btn-guest {
      width: 100%;
      margin-top: 10px;
      padding: 12px;
      border: 1px solid #475569;
      border-radius: 12px;
      background: rgba(15, 23, 42, 0.6);
      color: var(--text-main);
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
    }

    .btn-guest:hover {
      background: rgba(255, 255, 255, 0.08);
      border-color: #64748b;
    }

    .auth-note {
      margin-top: 16px;
      font-size: 13px;
      color: var(--gold-light);
    }

    /* Giao diện chính */
    #game-screen {
      display: none;
      width: 100%;
      max-width: 1120px;
      padding: 16px;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      background: var(--bg-card);
      padding: 14px 20px;
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      margin-bottom: 20px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
    }

    .brand {
      font-size: 21px;
      font-weight: 800;
      color: var(--gold-light);
      letter-spacing: 0.4px;
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .coin-badge {
      background: rgba(245, 158, 11, 0.16);
      border: 1px solid var(--gold);
      color: var(--gold-light);
      padding: 7px 14px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 15px;
    }

    .btn-sm {
      padding: 8px 13px;
      border-radius: 10px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #fff;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
      transition: background 0.15s, border-color 0.15s;
    }

    .btn-sm:hover {
      background: #334155;
      border-color: #64748b;
    }

    .main-grid {
      display: grid;
      grid-template-columns: 1fr 1.25fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 880px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    /* Khu vực vòng quay */
    .wheel-card {
      background: var(--bg-card);
      border-radius: 18px;
      padding: 22px 20px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      flex-direction: column;
      align-items: center;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }

    .wheel-wrapper {
      position: relative;
      width: 340px;
      height: 340px;
      max-width: 82vw;
      max-height: 82vw;
      margin: 10px 0 20px;
    }

    canvas#wheelCanvas {
      width: 100%;
      height: 100%;
      display: block;
      filter: drop-shadow(0 12px 24px rgba(0, 0, 0, 0.55));
    }

    .pointer {
      position: absolute;
      top: -14px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 16px solid transparent;
      border-right: 16px solid transparent;
      border-top: 32px solid var(--danger);
      filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.7));
      z-index: 10;
    }

    .pointer::after {
      content: '';
      position: absolute;
      top: -34px;
      left: -6px;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: #fff;
    }

    .spin-btn {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 82px;
      height: 82px;
      border-radius: 50%;
      border: 4px solid #fff;
      background: radial-gradient(circle, #fde047, #f59e0b, #b45309);
      color: #000;
      font-weight: 900;
      font-size: 16px;
      cursor: pointer;
      box-shadow: 0 0 24px rgba(245, 158, 11, 0.85);
      z-index: 5;
      transition: transform 0.15s, box-shadow 0.15s;
    }

    .spin-btn:hover:not(:disabled) {
      transform: translate(-50%, -50%) scale(1.07);
      box-shadow: 0 0 30px rgba(253, 224, 71, 0.95);
    }

    .spin-btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      box-shadow: none;
    }

    .status-banner {
      width: 100%;
      text-align: center;
      padding: 13px 14px;
      border-radius: 12px;
      background: #0f172a;
      font-weight: 600;
      font-size: 15px;
      min-height: 50px;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 1px solid #334155;
      transition: border-color 0.25s, background 0.25s;
    }

    .status-banner.win {
      border-color: var(--success);
      background: rgba(16, 185, 129, 0.15);
      color: #6ee7b7;
    }

    .status-banner.warn {
      border-color: var(--gold);
      color: var(--gold-light);
    }

    .history-bar {
      width: 100%;
      margin-top: 16px;
    }

    .history-title {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .history-list {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
      min-height: 34px;
    }

    .history-item {
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 10px;
      padding: 6px 11px;
      font-size: 13px;
      font-weight: 600;
      white-space: nowrap;
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .history-item:first-child {
      border-color: var(--gold);
      color: var(--gold-light);
    }

    /* Bảng chọn biểu tượng */
    .board-card {
      background: var(--bg-card);
      border-radius: 18px;
      padding: 22px 20px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }

    .chip-selector {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 16px;
      background: #0f172a;
      padding: 14px;
      border-radius: 14px;
      border: 1px solid #334155;
    }

    .chips {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .chip {
      padding: 8px 15px;
      border-radius: 999px;
      border: 2px solid #475569;
      background: #1e293b;
      color: #fff;
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.15s;
    }

    .chip:hover {
      border-color: #94a3b8;
    }

    .chip.active {
      border-color: var(--gold-light);
      background: var(--gold);
      color: #000;
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(245, 158, 11, 0.4);
    }

    .symbols-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    @media (max-width: 480px) {
      .symbols-grid {
        grid-template-columns: 1fr;
      }
    }

    .symbol-card {
      background: #0f172a;
      border: 2px solid #334155;
      border-radius: 14px;
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      transition: border-color 0.15s, transform 0.1s, background 0.15s;
      user-select: none;
    }

    .symbol-card:hover {
      border-color: #64748b;
    }

    .symbol-card:active {
      transform: scale(0.98);
    }

    .symbol-card.has-bet {
      border-color: var(--gold);
      background: rgba(245, 158, 11, 0.1);
    }

    .symbol-card.winner {
      border-color: var(--success);
      box-shadow: 0 0 18px rgba(16, 185, 129, 0.5);
      background: rgba(16, 185, 129, 0.18);
    }

    .sym-left {
      display: flex;
      align-items: center;
      gap: 11px;
    }

    .sym-icon {
      font-size: 28px;
      width: 44px;
      height: 44px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.06);
    }

    .sym-name {
      font-weight: 700;
      font-size: 15px;
    }

    .sym-mult {
      font-size: 13px;
      color: var(--gold-light);
      font-weight: 700;
      margin-top: 2px;
    }

    .sym-bet {
      background: #1e293b;
      padding: 6px 10px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 13px;
      color: #38bdf8;
      min-width: 84px;
      text-align: right;
      border: 1px solid #334155;
    }

    .symbol-card.has-bet .sym-bet {
      color: var(--gold-light);
      border-color: rgba(245, 158, 11, 0.4);
    }

    .board-actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px solid #334155;
    }

    .total-bet-text {
      font-size: 14px;
      color: var(--text-muted);
    }

    .total-bet-text span {
      color: var(--gold-light);
      font-weight: 800;
      font-size: 16px;
    }

    .action-btns {
      display: flex;
      gap: 8px;
    }
  </style>
</head>
<body>

  <!-- MÀN HÌNH ĐĂNG NHẬP -->
  <div id="auth-screen">
    <div class="auth-box">
      <h1>🎡 Vòng Đu Quay</h1>
      <p>Đăng nhập hoặc tạo tài khoản mới để bắt đầu trải nghiệm</p>
      <div class="auth-error" id="auth-error"></div>
      <form id="login-form">
        <div class="input-group">
          <label for="username">Tên tài khoản</label>
          <input type="text" id="username" placeholder="Nhập tên của bạn..." required minlength="3" maxlength="20" />
        </div>
        <div class="input-group">
          <label for="password">Mật khẩu</label>
          <input type="password" id="password" placeholder="Nhập mật khẩu..." required minlength="3" />
        </div>
        <button type="submit" class="btn-primary">Vào Chơi Ngay</button>
      </form>
      <button type="button" class="btn-guest" id="guest-btn">⚡ Chơi Nhanh (Không cần mật khẩu)</button>
      <div class="auth-note">🎁 Tài khoản mới được tặng ngay 10,000,000,000 xu miễn phí!</div>
    </div>
  </div>

  <!-- GIAO DIỆN CHÍNH -->
  <div id="game-screen">
    <header>
      <div class="brand">🎡 VÒNG ĐU QUAY</div>
      <div class="user-info">
        <span>Xin chào, <strong id="display-user">Người chơi</strong></span>
        <div class="coin-badge">💰 <span id="coin-balance">0</span> xu</div>
        <button type="button" class="btn-sm" id="refill-btn" title="Nhận thêm xu miễn phí">🎁 +5,000,000,000 xu</button>
        <button type="button" class="btn-sm" id="logout-btn">Đăng xuất</button>
      </div>
    </header>

    <div class="main-grid">
      <!-- KHU VỰC VÒNG QUAY -->
      <div class="wheel-card">
        <div class="wheel-wrapper">
          <div class="pointer"></div>
          <canvas id="wheelCanvas" width="360" height="360"></canvas>
          <button type="button" class="spin-btn" id="spin-btn">QUAY</button>
        </div>

        <div class="status-banner" id="status-banner">Chọn mệnh giá chip và nhấp vào biểu tượng để đặt cược!</div>

        <div class="history-bar">
          <div class="history-title">Lịch sử kết quả gần đây</div>
          <div class="history-list" id="history-list"></div>
        </div>
      </div>

      <!-- BẢNG CHỌN BIỂU TƯỢNG -->
      <div class="board-card">
        <div class="chip-selector">
          <span style="font-size: 13px; color: var(--text-muted);">Chọn mệnh giá chip (Chuột trái: thêm cược | Chuột phải: bớt cược):</span>
          <div class="chips" id="chip-list">
            <button type="button" class="chip active" data-value="100">100</button>
            <button type="button" class="chip" data-value="500">500</button>
            <button type="button" class="chip" data-value="1000">1,000</button>
            <button type="button" class="chip" data-value="5000">5,000</button>
          </div>
        </div>

        <div class="symbols-grid" id="symbols-grid"></div>

        <div class="board-actions">
          <div class="total-bet-text">Tổng cược vòng này: <span id="total-bet">0</span> xu</div>
          <div class="action-btns">
            <button type="button" class="btn-sm" id="clear-bet-btn">Xóa cược</button>
            <button type="button" class="btn-sm" id="rebet-btn">Cược lại</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Danh sách 6 biểu tượng và hệ số thưởng
    const SYMBOLS = [
      { id: 'bau',  name: 'Bầu',  icon: '🍐', mult: 45, color: '#16a34a' },
      { id: 'cua',  name: 'Cua',  icon: '🦀', mult: 5, color: '#dc2626' },
      { id: 'tom',  name: 'Tôm',  icon: '🦐', mult: 5, color: '#ea580c' },
      { id: 'ca',   name: 'Cá',   icon: '🐟', mult: 25, color: '#0284c7' },
      { id: 'ga',   name: 'Gà',   icon: '🐓', mult: 15, color: '#ca8a04' },
      { id: 'huou', name: 'Hươu', icon: '🦌', mult: 10, color: '#7c3aed' }
    ];

    const STORAGE_KEY = 'gamedukc_vong_du_quay_v2';

    let state = {
      currentUser: null,
      users: {},
      selectedChip: 100,
      bets: {},
      lastBets: {},
      isSpinning: false,
      currentAngle: 0
    };

    // Tham chiếu DOM
    const authScreen = document.getElementById('auth-screen');
    const gameScreen = document.getElementById('game-screen');
    const authError = document.getElementById('auth-error');
    const loginForm = document.getElementById('login-form');
    const guestBtn = document.getElementById('guest-btn');
    const displayUser = document.getElementById('display-user');
    const coinBalance = document.getElementById('coin-balance');
    const statusBanner = document.getElementById('status-banner');
    const symbolsGrid = document.getElementById('symbols-grid');
    const totalBetEl = document.getElementById('total-bet');
    const historyList = document.getElementById('history-list');
    const spinBtn = document.getElementById('spin-btn');
    const canvas = document.getElementById('wheelCanvas');
    const ctx = canvas.getContext('2d');

    // Hiệu ứng âm thanh bằng Web Audio API
    let audioCtx = null;
    function playSound(freq = 520, duration = 0.04, type = 'triangle', volume = 0.09) {
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(volume, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (err) {
        // Bỏ qua nếu trình duyệt chặn âm thanh tự động
      }
    }

    function playWinFanfare() {
      playSound(523.25, 0.12, 'sine', 0.12);
      setTimeout(() => playSound(659.25, 0.12, 'sine', 0.12), 110);
      setTimeout(() => playSound(783.99, 0.25, 'sine', 0.14), 220);
    }

    // Lưu & đọc dữ liệu người chơi từ localStorage
    function loadStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          state.users = parsed.users || {};
          if (parsed.currentUser && state.users[parsed.currentUser]) {
            state.currentUser = parsed.currentUser;
          }
        }
      } catch (err) {
        console.warn('Không đọc được dữ liệu lưu trữ:', err);
      }
    }

    function saveStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          currentUser: state.currentUser,
          users: state.users
        }));
      } catch (err) {
        console.warn('Không lưu được dữ liệu:', err);
      }
    }

    function getUserData() {
      return state.users[state.currentUser];
    }

    function getTotalBet(betsObj = state.bets) {
      return Object.values(betsObj).reduce((sum, val) => sum + (val || 0), 0);
    }

    function setStatus(text, tone = '') {
      statusBanner.textContent = text;
      statusBanner.className = 'status-banner' + (tone ? ' ' + tone : '');
    }

    function showAuthError(msg) {
      authError.textContent = msg;
      authError.style.display = 'block';
    }

    function hideAuthError() {
      authError.style.display = 'none';
    }

    // Cập nhật toàn bộ giao diện
    function updateUI() {
      if (!state.currentUser) {
        authScreen.style.display = 'flex';
        gameScreen.style.display = 'none';
        return;
      }

      authScreen.style.display = 'none';
      gameScreen.style.display = 'block';

      const user = getUserData();
      const totalBet = getTotalBet();
      const availableCoins = user.coins - totalBet;

      displayUser.textContent = state.currentUser;
      coinBalance.textContent = (state.isSpinning ? user.coins : availableCoins).toLocaleString('vi-VN');
      totalBetEl.textContent = totalBet.toLocaleString('vi-VN');

      document.querySelectorAll('.symbol-card').forEach(card => {
        const id = card.dataset.id;
        const bet = state.bets[id] || 0;
        card.classList.toggle('has-bet', bet > 0);
        card.querySelector('.sym-bet').textContent = bet > 0
          ? `${bet.toLocaleString('vi-VN')} xu`
          : 'Đặt cược';
      });

      historyList.innerHTML = '';
      const history = user.history || [];
      if (history.length === 0) {
        const empty = document.createElement('div');
        empty.className = 'history-item';
        empty.style.color = 'var(--text-muted)';
        empty.textContent = 'Chưa có lượt quay nào';
        historyList.appendChild(empty);
      } else {
        history.slice(0, 12).forEach(item => {
          const div = document.createElement('div');
          div.className = 'history-item';
          div.textContent = `${item.icon} ${item.name}`;
          historyList.appendChild(div);
        });
      }

      spinBtn.disabled = state.isSpinning || totalBet <= 0;
      drawWheel(state.currentAngle);
    }

    // Tạo danh sách các ô đặt cược
    function renderSymbolCards() {
      symbolsGrid.innerHTML = '';
      SYMBOLS.forEach(sym => {
        const card = document.createElement('div');
        card.className = 'symbol-card';
        card.dataset.id = sym.id;
        card.innerHTML = `
          <div class="sym-left">
            <div class="sym-icon">${sym.icon}</div>
            <div>
              <div class="sym-name">${sym.name}</div>
              <div class="sym-mult">Thưởng x${sym.mult}</div>
            </div>
          </div>
          <div class="sym-bet">Đặt cược</div>
        `;

        // Nhấp chuột trái để thêm cược
        card.addEventListener('click', () => {
          if (state.isSpinning) return;
          const user = getUserData();
          const currentTotal = getTotalBet();
          const chip = state.selectedChip;

          if (user.coins - currentTotal < chip) {
            setStatus('⚠️ Không đủ xu để đặt thêm mức này! Nhấn "+5,000 xu" ở góc trên.', 'warn');
            playSound(220, 0.08, 'sawtooth', 0.06);
            return;
          }

          state.bets[sym.id] = (state.bets[sym.id] || 0) + chip;
          clearWinners();
          playSound(680, 0.04);
          setStatus(`Đã đặt +${chip.toLocaleString('vi-VN')} xu vào ${sym.icon} ${sym.name}.`);
          updateUI();
        });

        // Nhấp chuột phải để bớt cược
        card.addEventListener('contextmenu', e => {
          e.preventDefault();
          if (state.isSpinning) return;
          const current = state.bets[sym.id] || 0;
          if (current <= 0) return;

          const removed = Math.min(current, state.selectedChip);
          state.bets[sym.id] = current - removed;
          if (state.bets[sym.id] <= 0) delete state.bets[sym.id];

          playSound(420, 0.04);
          setStatus(`Đã giảm -${removed.toLocaleString('vi-VN')} xu ở ô ${sym.icon} ${sym.name}.`);
          updateUI();
        });

        symbolsGrid.appendChild(card);
      });
    }

    function clearWinners() {
      document.querySelectorAll('.symbol-card').forEach(c => c.classList.remove('winner'));
    }

    // Vẽ vòng quay 6 ô màu sắc trên Canvas
    function drawWheel(angle = 0) {
      const w = canvas.width;
      const h = canvas.height;
      const cx = w / 2;
      const cy = h / 2;
      const radius = Math.min(cx, cy) - 10;
      const sliceAngle = (Math.PI * 2) / SYMBOLS.length;

      ctx.clearRect(0, 0, w, h);

      SYMBOLS.forEach((sym, i) => {
        const startAngle = angle + i * sliceAngle;
        const endAngle = startAngle + sliceAngle;

        ctx.beginPath();
        ctx.moveTo(cx, cy);
        ctx.arc(cx, cy, radius, startAngle, endAngle);
        ctx.closePath();
        ctx.fillStyle = sym.color;
        ctx.fill();

        ctx.lineWidth = 2.5;
        ctx.strokeStyle = 'rgba(255, 255, 255, 0.85)';
        ctx.stroke();

        // Vẽ biểu tượng và tên trên từng nan vòng quay
        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(startAngle + sliceAngle / 2);
        ctx.textAlign = 'right';
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 28px "Segoe UI Emoji", "Apple Color Emoji", sans-serif';
        ctx.fillText(sym.icon, radius - 16, 10);
        ctx.font = 'bold 14px "Segoe UI", sans-serif';
        ctx.fillText(`${sym.name} x${sym.mult}`, radius - 54, 5);
        ctx.restore();
      });

      // Viền vàng bên ngoài và các đinh tán trang trí
      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI * 2);
      ctx.lineWidth = 7;
      ctx.strokeStyle = '#f59e0b';
      ctx.stroke();

      for (let i = 0; i < SYMBOLS.length * 2; i++) {
        const dotAngle = angle + (i * Math.PI) / SYMBOLS.length;
        const dx = cx + Math.cos(dotAngle) * radius;
        const dy = cy + Math.sin(dotAngle) * radius;
        ctx.beginPath();
        ctx.arc(dx, dy, 3.2, 0, Math.PI * 2);
        ctx.fillStyle = '#fde047';
        ctx.fill();
      }
    }

    // Xử lý quay vòng quay
    function spinWheel() {
      if (state.isSpinning) return;
      const totalBet = getTotalBet();
      const user = getUserData();
      if (totalBet <= 0 || user.coins < totalBet) return;

      state.isSpinning = true;
      clearWinners();
      user.coins -= totalBet;
      state.lastBets = { ...state.bets };
      saveStorage();
      updateUI();

      setStatus('🎡 Vòng quay đang xoay... Chúc bạn may mắn!');

      const winIndex = Math.floor(Math.random() * SYMBOLS.length);
      const sliceDeg = 360 / SYMBOLS.length;
      // Kim chỉ ở đỉnh (270 độ)
      const targetCenterDeg = 270 - (winIndex * sliceDeg + sliceDeg / 2);
      const extraSpins = 6 * 360;
      const currentDeg = (state.currentAngle * 180) / Math.PI;
      const normalizedCurrent = ((currentDeg % 360) + 360) % 360;
      const deltaDeg = extraSpins + (((targetCenterDeg - normalizedCurrent) % 360) + 360) % 360;

      const startAngle = state.currentAngle;
      const endAngle = startAngle + (deltaDeg * Math.PI) / 180;
      const duration = 3800;
      const startTime = performance.now();
      let lastSlice = -1;

      function animate(now) {
        const elapsed = now - startTime;
        const t = Math.min(1, elapsed / duration);
        // Hàm giảm tốc mượt mà (easeOutQuart)
        const easeOut = 1 - Math.pow(1 - t, 4);
        state.currentAngle = startAngle + (endAngle - startAngle) * easeOut;
        drawWheel(state.currentAngle);

        const curSlice = Math.floor(((state.currentAngle * 180) / Math.PI) / sliceDeg);
        if (curSlice !== lastSlice) {
          lastSlice = curSlice;
          playSound(460, 0.025, 'triangle', 0.08);
        }

        if (t < 1) {
          requestAnimationFrame(animate);
        } else {
          finishSpin(winIndex);
        }
      }

      requestAnimationFrame(animate);
    }

    function finishSpin(winIndex) {
      const winner = SYMBOLS[winIndex];
      const user = getUserData();
      const betOnWinner = state.bets[winner.id] || 0;
      const payout = betOnWinner * winner.mult;

      user.coins += payout;
      user.history = user.history || [];
      user.history.unshift({ icon: winner.icon, name: winner.name });
      if (user.history.length > 20) user.history.pop();

      const winCard = document.querySelector(`.symbol-card[data-id="${winner.id}"]`);
      if (winCard) winCard.classList.add('winner');

      if (payout > 0) {
        playWinFanfare();
        setStatus(`🎉 Kết quả: ${winner.icon} ${winner.name}! Bạn thắng +${payout.toLocaleString('vi-VN')} xu!`, 'win');
      } else {
        playSound(240, 0.16, 'sine', 0.09);
        setStatus(`🎯 Kết quả: ${winner.icon} ${winner.name}. Chúc bạn may mắn ở vòng sau!`);
      }

      state.bets = {};
      state.isSpinning = false;
      saveStorage();
      updateUI();
    }

    // Đăng nhập / Đăng ký
    function loginAs(username, password = '') {
      hideAuthError();
      if (!state.users[username]) {
        state.users[username] = {
          password,
          coins: 10000,
          history: []
        };
      }
      state.currentUser = username;
      state.bets = {};
      clearWinners();
      setStatus('Chọn mệnh giá chip và nhấp vào biểu tượng để đặt cược!');
      saveStorage();
      updateUI();
    }

    loginForm.addEventListener('submit', e => {
      e.preventDefault();
      const username = document.getElementById('username').value.trim();
      const password = document.getElementById('password').value;

      if (username.length < 3 || password.length < 3) {
        showAuthError('Tên tài khoản và mật khẩu phải có ít nhất 3 ký tự.');
        return;
      }

      if (state.users[username] && state.users[username].password !== password) {
        showAuthError('Sai mật khẩu cho tài khoản này! Vui lòng thử lại.');
        return;
      }

      loginAs(username, password);
    });

    guestBtn.addEventListener('click', () => {
      loginAs('Khách chơi', 'guest');
    });

    document.getElementById('logout-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      state.currentUser = null;
      state.bets = {};
      saveStorage();
      updateUI();
    });

    document.getElementById('refill-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      const user = getUserData();
      user.coins += 5000;
      saveStorage();
      playWinFanfare();
      setStatus('🎁 Đã cộng thêm +5,000 xu miễn phí vào tài khoản!', 'win');
      updateUI();
    });

    document.querySelectorAll('.chip').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.chip').forEach(c => c.classList.remove('active'));
        btn.classList.add('active');
        state.selectedChip = Number(btn.dataset.value);
        playSound(750, 0.03);
      });
    });

    document.getElementById('clear-bet-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      state.bets = {};
      clearWinners();
      setStatus('Đã xóa toàn bộ cược vòng này.');
      updateUI();
    });

    document.getElementById('rebet-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      const lastTotal = getTotalBet(state.lastBets);
      const user = getUserData();
      if (lastTotal <= 0) {
        setStatus('Chưa có dữ liệu cược từ vòng trước để cược lại.', 'warn');
        return;
      }
      if (user.coins < lastTotal) {
        setStatus('⚠️ Không đủ xu để cược lại toàn bộ vòng trước.', 'warn');
        return;
      }
      state.bets = { ...state.lastBets };
      clearWinners();
      playSound(680, 0.04);
      setStatus(`Đã đặt lại ${lastTotal.toLocaleString('vi-VN')} xu như vòng trước.`);
      updateUI();
    });

    spinBtn.addEventListener('click', spinWheel);

    // Khởi tạo trò chơi
    loadStorage();
    renderSymbolCards();
    updateUI();
  </script>
</body>
</html>
