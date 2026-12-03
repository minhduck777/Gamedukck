<button type="submit" class="btn-primary">Vào Chơi Ngay</button>
      </form>
      <div class="auth-note">Tài khoản mới được tặng ngay 10,000 xu miễn phí!</div>
    </div>
  </div>

  <!-- GIAO DIỆN CHÍNH -->
  <div id="game-screen">
    <header>
      <div class="brand">🎡 VÒNG ĐU QUAY</div>
      <div class="user-info">
        <span>Xin chào, <strong id="display-user">Người chơi</strong></span>
        <div class="coin-badge">💰 <span id="coin-balance">0</span> xu</div>
        <button type="button" class="btn-sm" id="refill-btn" title="Nhận thêm xu khi hết">🎁 +5,000 xu</button>
        <button type="button" class="btn-sm" id="logout-btn">Đăng xuất</button>
      </div>
    </header>

    <div class="main-grid">
      <!-- KHU VỰC VÒNG QUAY -->
      <div class="wheel-card">
        <div class="wheel-wrapper">
          <div class="pointer"></div>
          <canvas id="wheelCanvas" width="340" height="340"></canvas>
          <button type="button" class="spin-btn" id="spin-btn">QUAY</button>
        </div>

        <div class="status-banner" id="status-banner">Chọn mệnh giá và nhấp vào biểu tượng để đặt cược!</div>

        <div class="history-bar">
          <div class="history-title">Lịch sử kết quả gần đây</div>
          <div class="history-list" id="history-list"></div>
        </div>
      </div>

      <!-- BẢNG CHỌN BIỂU TƯỢNG -->
      <div class="board-card">
        <div class="chip-selector">
          <span style="font-size: 13px; color: var(--text-muted);">Chọn mệnh giá đặt cược:</span>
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
    const SYMBOLS = [
      { id: 'bau',   name: 'Bầu',   icon: '🍐', mult: 2, color: '#16a34a' },
      { id: 'cua',   name: 'Cua',   icon: '🦀', mult: 2, color: '#dc2626' },
      { id: 'tom',   name: 'Tôm',   icon: '🦐', mult: 2, color: '#ea580c' },
      { id: 'ca',    name: 'Cá',    icon: '🐟', mult: 2, color: '#0284c7' },
      { id: 'ga',    name: 'Gà',    icon: '🐓', mult: 2, color: '#ca8a04' },
      { id: 'huou',  name: 'Hươu',  icon: '🦌', mult: 3, color: '#7c3aed' }
    ];

    const STORAGE_KEY = 'gamedukc_vong_du_quay_v1';

    let state = {
      currentUser: null,
      users: {},
      selectedChip: 100,
      bets: {},
      lastBets: {},
      isSpinning: false,
      currentAngle: 0
    };

    const authScreen = document.getElementById('auth-screen');
    const gameScreen = document.getElementById('game-screen');
    const loginForm = document.getElementById('login-form');
    const displayUser = document.getElementById('display-user');
    const coinBalance = document.getElementById('coin-balance');
    const statusBanner = document.getElementById('status-banner');
    const symbolsGrid = document.getElementById('symbols-grid');
    const totalBetEl = document.getElementById('total-bet');
    const historyList = document.getElementById('history-list');
    const spinBtn = document.getElementById('spin-btn');
    const canvas = document.getElementById('wheelCanvas');
    const ctx = canvas.getContext('2d');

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
      } catch (e) {
        console.warn('Không đọc được localStorage:', e);
      }
    }

    function saveStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          currentUser: state.currentUser,
          users: state.users
        }));
      } catch (e) {
        console.warn('Không lưu được localStorage:', e);
      }
    }

    function getUserData() {
      return state.users[state.currentUser];
    }

    function getTotalBet(betsObj = state.bets) {
      return Object.values(betsObj).reduce((sum, v) => sum + (v || 0), 0);
    }

    function updateUI() {
      if (!state.currentUser) {
        authScreen.style.display = 'flex';
        gameScreen.style.display = 'none';
        return;
      }

      authScreen.style.display = 'none';
      gameScreen.style.display = 'block';

      const user = getUserData();
      displayUser.textContent = state.currentUser;
      coinBalance.textContent = user.coins.toLocaleString('vi-VN');
      totalBetEl.textContent = getTotalBet().toLocaleString('vi-VN');

      document.querySelectorAll('.symbol-card').forEach(card => {
        const id = card.dataset.id;
        const bet = state.bets[id] || 0;
        card.classList.toggle('has-bet', bet > 0);
        card.querySelector('.sym-bet').textContent = bet > 0 ? `${bet.toLocaleString('vi-VN')} xu` : 'Đặt cược';
      });

      historyList.innerHTML = '';
      (user.history || []).slice(0, 12).forEach(item => {
        const div = document.createElement('div');
        div.className = 'history-item';
        div.textContent = `${item.icon} ${item.name}`;
        historyList.appendChild(div);
      });

      spinBtn.disabled = state.isSpinning || getTotalBet() <= 0;
    }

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

        card.addEventListener('click', () => {
          if (state.isSpinning) return;
          const user = getUserData();
          const currentTotal = getTotalBet();
          const chip = state.selectedChip;

          if (user.coins - currentTotal < chip) {
            statusBanner.textContent = '⚠️ Không đủ xu để đặt thêm mức này! Nhấn "+5,000 xu" nếu hết.';
            return;
          }

          state.bets[sym.id] = (state.bets[sym.id] || 0) + chip;
          clearWinners();
          statusBanner.textContent = `Đã đặt +${chip.toLocaleString('vi-VN')} xu vào ${sym.icon} ${sym.name}.`;
          updateUI();
        });

        // Chuột phải để bớt cược
        card.addEventListener('contextmenu', e => {
          e.preventDefault();
          if (state.isSpinning) return;
          const current = state.bets[sym.id] || 0;
          if (current <= 0) return;
          state.bets[sym.id] = Math.max(0, current - state.selectedChip);
          statusBanner.textContent = `Đã giảm cược ${sym.icon} ${sym.name}.`;
          updateUI();
        });

        symbolsGrid.appendChild(card);
      });
    }

    function clearWinners() {
      document.querySelectorAll('.symbol-card').forEach(c => c.classList.remove('winner'));
    }

    function drawWheel(angle = 0) {
      const w = canvas.width;
      const h = canvas.height;
      const cx = w / 2;
      const cy = h / 2;
      const radius = Math.min(cx, cy) - 8;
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
        ctx.lineWidth = 2;
        ctx.strokeStyle = '#fff';
        ctx.stroke();

        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(startAngle + sliceAngle / 2);
        ctx.textAlign = 'right';
        ctx.fillStyle = '#fff';
        ctx.font = 'bold 26px "Segoe UI Emoji", sans-serif';
        ctx.fillText(sym.icon, radius - 18, 8);
        ctx.font = 'bold 13px "Segoe UI", sans-serif';
        ctx.fillText(sym.name, radius - 54, 5);
        ctx.restore();
      });

      // Viền ngoài vàng
      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI * 2);
      ctx.lineWidth = 6;
      ctx.strokeStyle = '#f59e0b';
      ctx.stroke();
    }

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

      statusBanner.textContent = '🎡 Vòng quay đang quay... Chúc bạn may mắn!';

      const winIndex = Math.floor(Math.random() * SYMBOLS.length);
      const sliceDeg = 360 / SYMBOLS.length;
      // Kim chỉ ở đỉnh (270 độ trong hệ tọa độ canvas hoặc -90 độ)
      const targetCenterDeg = 270 - (winIndex * sliceDeg + sliceDeg / 2);
      const extraSpins = 5 * 360;
      const currentDeg = (state.currentAngle * 180) / Math.PI;
      const normalizedCurrent = ((currentDeg % 360) + 360) % 360;
      const deltaDeg = extraSpins + (((targetCenterDeg - normalizedCurrent) % 360) + 360) % 360;

      const startAngle = state.currentAngle;
      const endAngle = startAngle + (deltaDeg * Math.PI) / 180;
      const duration = 3600;
      const startTime = performance.now();

      function animate(now) {
        const elapsed = now - startTime;
        const t = Math.min(1, elapsed / duration);
        const easeOut = 1 - Math.pow(1 - t, 3);
        state.currentAngle = startAngle + (endAngle - startAngle) * easeOut;
        drawWheel(state.currentAngle);

        if (t < 1) {
          requestAnimationFrame(animate);
        } else {
          finishSpin(winIndex, totalBet);
        }
      }

      requestAnimationFrame(animate);
    }

    function finishSpin(winIndex, totalBet) {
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
        statusBanner.textContent = `🎉 Về ${winner.icon} ${winner.name}! Bạn nhận được +${payout.toLocaleString('vi-VN')} xu!`;
      } else {
        statusBanner.textContent = `🎯 Về ${winner.icon} ${winner.name}. Chúc bạn may mắn ở lượt sau!`;
      }

      state.bets = {};
      state.isSpinning = false;
      saveStorage();
      updateUI();
    }

    // Sự kiện đăng nhập
    loginForm.addEventListener('submit', e => {
      e.preventDefault();
      const username = document.getElementById('username').value.trim();
      const password = document.getElementById('password').value;
      if (username.length < 3 || password.length < 3) return;

      if (!state.users[username]) {
        state.users[username] = {
          password,
          coins: 10000,
          history: []
        };
      } else if (state.users[username].password !== password) {
        alert('Sai mật khẩu cho tài khoản này!');
        return;
      }

      state.currentUser = username;
      state.bets = {};
      saveStorage();
      updateUI();
      drawWheel(state.currentAngle);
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
      statusBanner.textContent = '🎁 Đã cộng thêm +5,000 xu miễn phí!';
      updateUI();
    });

    document.querySelectorAll('.chip').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.chip').forEach(c => c.classList.remove('active'));
        btn.classList.add('active');
        state.selectedChip = Number(btn.dataset.value);
      });
    });

    document.getElementById('clear-bet-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      state.bets = {};
      clearWinners();
      statusBanner.textContent = 'Đã xóa toàn bộ cược vòng này.';
      updateUI();
    });

    document.getElementById('rebet-btn').addEventListener('click', () => {
      if (state.isSpinning) return;
      const lastTotal = getTotalBet(state.lastBets);
      const user = getUserData();
      if (lastTotal <= 0) {
        statusBanner.textContent = 'Chưa có cược nào ở vòng trước để cược lại.';
        return;
      }
      if (user.coins < lastTotal) {
        statusBanner.textContent = 'Không đủ xu để cược lại toàn bộ vòng trước.';
        return;
      }
      state.bets = { ...state.lastBets };
      clearWinners();
      statusBanner.textContent = `Đã đặt lại ${lastTotal.toLocaleString('vi-VN')} xu như vòng trước.`;
      updateUI();
    });

    spinBtn.addEventListener('click', spinWheel);

    // Khởi tạo
    loadStorage();
    renderSymbolCards();
    drawWheel(0);
    updateUI();
  </script>
</body>
</html>
