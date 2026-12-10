<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Essonline | Обществознание</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
    font-family: 'Inter', sans-serif;
    background: #f0f4f8;
    color: #1e3a8a;
    line-height: 1.6;
    overflow-x: hidden;
}

/* --- Главный экран --- */
.screen {
    display: none;
    min-height: 100vh;
    padding: 40px 20px;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}
.screen.active { display: flex; animation: fadeIn 0.8s ease; }

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

/* --- Приветствие --- */
.welcome-title {
    font-size: 48px;
    font-weight: 800;
    color: #1e40af;
    text-align: center;
    margin-bottom: 10px;
    text-shadow: 0 4px 15px rgba(30, 64, 175, 0.2);
}
.welcome-sub {
    font-size: 18px;
    color: #64748b;
    text-align: center;
    margin-bottom: 50px;
    font-weight: 400;
}

/* --- Главное меню --- */
.main-buttons {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
    justify-content: center;
    max-width: 900px;
}

.main-btn {
    background: #ffffff;
    border: none;
    border-radius: 24px;
    padding: 40px 30px;
    width: 260px;
    cursor: pointer;
    box-shadow: 0 10px 30px rgba(37, 99, 235, 0.08);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    text-align: left;
    position: relative;
    overflow: hidden;
}
.main-btn:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(37, 99, 235, 0.15);
}
.main-btn::before {
    content: '';
    position: absolute;
    top: 0; left: 0; width: 100%; height: 6px;
    background: #3b82f6;
    transition: height 0.3s;
}
.main-btn:hover::before { height: 10px; }

.main-btn h2 {
    font-size: 22px;
    font-weight: 700;
    color: #1e3a8a;
    margin-bottom: 8px;
}
.main-btn p {
    font-size: 14px;
    color: #64748b;
    line-height: 1.5;
}

/* --- Внутренние экраны (Фокус, Теория, Практика) --- */
.back-btn {
    position: absolute;
    top: 30px;
    left: 30px;
    background: none;
    border: none;
    color: #64748b;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 5px;
    transition: color 0.2s;
}
.back-btn:hover { color: #1e40af; }

.section-title {
    font-size: 36px;
    font-weight: 800;
    color: #1e40af;
    margin-bottom: 40px;
    text-align: center;
}

/* --- Блок фокуса (Таймер) --- */
.focus-container {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    justify-content: center;
    max-width: 800px;
}

.time-card {
    background: #fff;
    border-radius: 20px;
    padding: 30px;
    width: 160px;
    text-align: center;
    cursor: pointer;
    box-shadow: 0 8px 20px rgba(37, 99, 235, 0.08);
    transition: all 0.3s;
    border: 2px solid transparent;
}
.time-card:hover { border-color: #3b82f6; transform: scale(1.05); }
.time-card h3 { font-size: 28px; font-weight: 800; color: #1e3a8a; margin-bottom: 5px; }
.time-card p { font-size: 13px; color: #64748b; }

/* --- Сетка секций (Теория и Практика) --- */
.grid-sections {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 900px;
}

.section-card {
    background: #fff;
    border-radius: 20px;
    padding: 30px;
    cursor: pointer;
    box-shadow: 0 10px 25px rgba(37, 99, 235, 0.08);
    transition: all 0.3s;
    display: flex;
    align-items: center;
    gap: 20px;
    border: 2px solid transparent;
}
.section-card:hover {
    transform: translateY(-5px);
    border-color: #3b82f6;
    box-shadow: 0 15px 35px rgba(37, 99, 235, 0.15);
}

.icon-box {
    width: 60px;
    height: 60px;
    border-radius: 16px;
    background: #eff6ff;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 28px;
}

.section-card h3 {
    font-size: 18px;
    font-weight: 700;
    color: #1e3a8a;
}

/* Анимация задержки для выплывания карточек */
.section-card, .main-btn {
    opacity: 0;
    animation: slideUp 0.6s ease forwards;
}

@keyframes slideUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}

.main-btn:nth-child(1) { animation-delay: 0.1s; }
.main-btn:nth-child(2) { animation-delay: 0.2s; }
.main-btn:nth-child(3) { animation-delay: 0.3s; }

/* --- Экран таймера --- */
.timer-display {
    font-size: 80px;
    font-weight: 800;
    color: #1e40af;
    font-variant-numeric: tabular-nums;
    margin: 30px 0;
    text-shadow: 0 10px 20px rgba(30, 64, 175, 0.1);
}
.btn-start-stop {
    padding: 15px 40px;
    border-radius: 16px;
    border: none;
    background: #3b82f6;
    color: white;
    font-size: 18px;
    font-weight: 700;
    cursor: pointer;
    transition: 0.3s;
}
.btn-start-stop:hover { background: #2563eb; transform: scale(1.05); }
.btn-start-stop.stop { background: #ef4444; }

@media (max-width: 600px) {
    .welcome-title { font-size: 32px; }
    .main-btn { width: 100%; }
    .timer-display { font-size: 60px; }
}
</style>
</head>
<body>

<!-- 1. ГЛАВНЫЙ ЭКРАН -->
<div class="screen active" id="main-screen">
    <h1 class="welcome-title">Добро пожаловать в Essonline</h1>
    <p class="welcome-sub">Твой персональный тренажер по обществознанию</p>
    
    <div class="main-buttons">
        <button class="main-btn" onclick="showScreen('focus-menu')">
            <h2>Ботать с фокусом!!</h2>
            <p>Таймер для глубокой работы и концентрации.</p>
        </button>
        <button class="main-btn" onclick="showScreen('theory-menu')">
            <h2>Теоретические материалы</h2>
            <p>Конспекты по философии, экономике, праву и другим разделам.</p>
        </button>
        <button class="main-btn" onclick="showScreen('practice-menu')">
            <h2>Прааактика</h2>
            <p>Интерактивные тесты, задачи и практикумы для закрепления.</p>
        </button>
    </div>
</div>

<!-- 2. ЭКРАН ФОКУСА -->
<div class="screen" id="focus-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← На главную</button>
    <h1 class="section-title">Выбери время для фокуса</h1>
    <div class="focus-container">
        <div class="time-card" onclick="startTimer(20)">
            <h3>20</h3>
            <p>минут</p>
        </div>
        <div class="time-card" onclick="startTimer(40)">
            <h3>40</h3>
            <p>минут</p>
        </div>
        <div class="time-card" onclick="startTimer(60)">
            <h3>1</h3>
            <p>час</p>
        </div>
        <div class="time-card" onclick="startTimer(180)">
            <h3>3</h3>
            <p>часа</p>
        </div>
    </div>
</div>

<!-- 2.1. ЭКРАН РАБОТАЮЩЕГО ТАЙМЕРА -->
<div class="screen" id="timer-screen">
    <h1 class="section-title">Режим фокуса</h1>
    <div class="timer-display" id="timer-display">00:00</div>
    <button class="btn-start-stop" id="timer-btn" onclick="toggleTimer()">Пауза</button>
    <button class="back-btn" style="top: auto; bottom: 30px; position: relative; margin-top: 30px;" onclick="stopAndExit()">Завершить</button>
</div>

<!-- 3. ЭКРАН ТЕОРИИ -->
<div class="screen" id="theory-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← На главную</button>
    <h1 class="section-title">Теоретические материалы</h1>
    <div class="grid-sections">
        <!-- ВАЖНО: Здесь в href="#" ты потом вставишь ссылку на файл, например href="theory_philosophy.html" -->
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">🧠</div>
            <h3>Философия</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">👥</div>
            <h3>Социология</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">🏛️</div>
            <h3>Политология</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">📈</div>
            <h3>Экономика</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">⚖️</div>
            <h3>Право</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">📜</div>
            <h3>Исторические кейсы</h3>
        </div>
    </div>
</div>

<!-- 4. ЭКРАН ПРАКТИКИ -->
<div class="screen" id="practice-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← На главную</button>
    <h1 class="section-title">Практикумы</h1>
    <div class="grid-sections">
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">🧠</div>
            <h3>Философия</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">👥</div>
            <h3>Социология</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">🏛️</div>
            <h3>Политология</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">📈</div>
            <h3>Экономика</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">⚖️</div>
            <h3>Право</h3>
        </div>
        <div class="section-card" onclick="alert('В разработке. Скоро здесь появится оглавление!')">
            <div class="icon-box">📜</div>
            <h3>Исторические кейсы</h3>
        </div>
    </div>
</div>

<script>
// --- Навигация между экранами ---
function showScreen(screenId) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(screenId).classList.add('active');
}

// --- Логика таймера ---
let timerInterval;
let timeRemaining = 0;
let isTimerRunning = false;

function startTimer(minutes) {
    timeRemaining = minutes * 60;
    updateTimerDisplay();
    showScreen('timer-screen');
    
    isTimerRunning = true;
    document.getElementById('timer-btn').textContent = 'Пауза';
    document.getElementById('timer-btn').classList.remove('stop');
    
    clearInterval(timerInterval);
    timerInterval = setInterval(() => {
        if (isTimerRunning && timeRemaining > 0) {
            timeRemaining--;
            updateTimerDisplay();
        } else if (timeRemaining === 0) {
            clearInterval(timerInterval);
            alert('Время вышло! Отличная работа.');
            showScreen('focus-menu');
        }
    }, 1000);
}

function updateTimerDisplay() {
    const h = Math.floor(timeRemaining / 3600);
    const m = Math.floor((timeRemaining % 3600) / 60);
    const s = timeRemaining % 60;
    
    let display = '';
    if (h > 0) {
        display = `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
    } else {
        display = `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
    }
    document.getElementById('timer-display').textContent = display;
}

function toggleTimer() {
    isTimerRunning = !isTimerRunning;
    const btn = document.getElementById('timer-btn');
    if (isTimerRunning) {
        btn.textContent = 'Пауза';
        btn.classList.remove('stop');
    } else {
        btn.textContent = 'Продолжить';
        btn.classList.add('stop');
    }
}

function stopAndExit() {
    clearInterval(timerInterval);
    isTimerRunning = false;
    showScreen('focus-menu');
}
</script>

</body>
</html>