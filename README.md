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
    background: #f8fafc; /* Очень светлый серо-голубой фон */
    color: #0f172a; /* Глубокий темно-синий для текста */
    line-height: 1.6;
    overflow-x: hidden;
}

/* --- Экраны --- */
.screen {
    display: none;
    min-height: 100vh;
    padding: 60px 20px;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
}
.screen.active { display: flex; animation: fadeIn 0.6s ease; }

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(15px); }
    to { opacity: 1; transform: translateY(0); }
}

/* --- Приветствие --- */
.welcome-container {
    text-align: center;
    margin-bottom: 70px;
}
.welcome-title {
    font-size: 52px;
    font-weight: 800;
    color: #0f172a;
    letter-spacing: -1px;
    margin-bottom: 16px;
}
.welcome-sub {
    font-size: 18px;
    color: #64748b;
    font-weight: 400;
}

/* --- Главное меню --- */
.main-menu {
    display: flex;
    gap: 24px;
    flex-wrap: wrap;
    justify-content: center;
    max-width: 1000px;
}

.menu-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    padding: 40px 32px;
    width: 300px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
    position: relative;
    overflow: hidden;
}
.menu-card:hover {
    border-color: #3b82f6;
    box-shadow: 0 20px 40px rgba(15, 23, 42, 0.05);
    transform: translateY(-4px);
}
.menu-card::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; width: 100%; height: 4px;
    background: #3b82f6;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s ease;
}
.menu-card:hover::after {
    transform: scaleX(1);
}

.menu-card h2 {
    font-size: 22px;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 12px;
}
.menu-card p {
    font-size: 15px;
    color: #64748b;
    line-height: 1.5;
}

/* Анимация появления */
.menu-card {
    opacity: 0;
    animation: slideUp 0.6s ease forwards;
}
.menu-card:nth-child(1) { animation-delay: 0.1s; }
.menu-card:nth-child(2) { animation-delay: 0.2s; }
.menu-card:nth-child(3) { animation-delay: 0.3s; }

@keyframes slideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

/* --- Кнопка "Назад" --- */
.back-btn {
    position: absolute;
    top: 40px;
    left: 40px;
    background: none;
    border: none;
    color: #64748b;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: color 0.2s;
    font-family: 'Inter', sans-serif;
}
.back-btn:hover { color: #0f172a; }

/* --- Заголовки разделов --- */
.section-header {
    text-align: center;
    margin-bottom: 50px;
}
.section-title {
    font-size: 36px;
    font-weight: 800;
    color: #0f172a;
    letter-spacing: -0.5px;
}

/* --- Таймер --- */
.focus-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 800px;
}

.time-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    padding: 32px 20px;
    text-align: center;
    cursor: pointer;
    transition: all 0.2s;
}
.time-card:hover {
    border-color: #3b82f6;
    background: #f0f9ff;
}
.time-card h3 {
    font-size: 32px;
    font-weight: 800;
    color: #0f172a;
    margin-bottom: 4px;
}
.time-card p {
    font-size: 14px;
    color: #64748b;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.timer-display {
    font-size: 96px;
    font-weight: 800;
    color: #0f172a;
    font-variant-numeric: tabular-nums;
    margin: 20px 0 40px;
    letter-spacing: -2px;
}
.timer-controls {
    display: flex;
    gap: 16px;
}
.btn-timer {
    padding: 16px 32px;
    border-radius: 12px;
    border: none;
    background: #0f172a;
    color: #ffffff;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.2s;
    font-family: 'Inter', sans-serif;
}
.btn-timer:hover { background: #1e293b; }
.btn-timer.outline {
    background: transparent;
    color: #0f172a;
    border: 1px solid #cbd5e1;
}
.btn-timer.outline:hover { background: #f1f5f9; }

/* --- Сетки разделов (Теория/Практика) --- */
.grid-sections {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 950px;
}

.section-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    padding: 30px;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
.section-card:hover {
    border-color: #3b82f6;
    box-shadow: 0 10px 25px rgba(15, 23, 42, 0.05);
}
.section-card h3 {
    font-size: 20px;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 8px;
}
.section-card p {
    font-size: 14px;
    color: #64748b;
}

@media (max-width: 600px) {
    .welcome-title { font-size: 38px; }
    .menu-card { width: 100%; padding: 30px 24px; }
    .timer-display { font-size: 72px; }
    .back-btn { top: 20px; left: 20px; }
    .section-title { font-size: 28px; }
}
</style>
</head>
<body>

<!-- 1. ГЛАВНЫЙ ЭКРАН -->
<div class="screen active" id="main-screen">
    <div class="welcome-container">
        <h1 class="welcome-title">Добро пожаловать</h1>
        <p class="welcome-sub">Твой путь к олимпиадному обществознанию</p>
    </div>
    
    <div class="main-menu">
        <div class="menu-card" onclick="showScreen('focus-menu')">
            <h2>Ботать с фокусом!!</h2>
            <p>Настрой таймер и погрузись в работу без отвлечений.</p>
        </div>
        <div class="menu-card" onclick="showScreen('theory-menu')">
            <h2>Теоретические материалы</h2>
            <p>Структурированные конспекты по всем разделам.</p>
        </div>
        <div class="menu-card" onclick="showScreen('practice-menu')">
            <h2>Прааактика</h2>
            <p>Тесты, задачи и интерактивы для закрепления знаний.</p>
        </div>
    </div>
</div>

<!-- 2. ЭКРАН ФОКУСА -->
<div class="screen" id="focus-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← Назад в меню</button>
    <div class="section-header">
        <h1 class="section-title">Настройка таймера</h1>
    </div>
    
    <div class="focus-grid">
        <div class="time-card" onclick="startTimer(20)"><h3>20</h3><p>минут</p></div>
        <div class="time-card" onclick="startTimer(40)"><h3>40</h3><p>минут</p></div>
        <div class="time-card" onclick="startTimer(60)"><h3>1</h3><p>час</p></div>
        <div class="time-card" onclick="startTimer(180)"><h3>3</h3><p>часа</p></div>
    </div>
</div>

<!-- 2.1. РАБОТАЮЩИЙ ТАЙМЕР -->
<div class="screen" id="timer-screen">
    <div class="section-header">
        <h1 class="section-title">Режим фокуса</h1>
    </div>
    <div class="timer-display" id="timer-display">00:00</div>
    <div class="timer-controls">
        <button class="btn-timer" id="timer-btn" onclick="toggleTimer()">Пауза</button>
        <button class="btn-timer outline" onclick="stopAndExit()">Завершить</button>
    </div>
</div>

<!-- 3. ТЕОРИЯ -->
<div class="screen" id="theory-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← Назад в меню</button>
    <div class="section-header">
        <h1 class="section-title">Теория</h1>
    </div>
    
    <div class="grid-sections">
        <!-- Сюда потом вставишь ссылки на свои файлы -->
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Философия</h3>
            <p>Досократики, Сократ, Платон и другие.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Социология</h3>
            <p>Стратификация, мобильность, институты.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Политология</h3>
            <p>Режимы, формы правления, элиты.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Экономика</h3>
            <p>Спрос, предложение, издержки, рынки.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Право</h3>
            <p>Отрасли права, Конституция, кодексы.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Исторические кейсы</h3>
            <p>Редкие примеры и логические задачи.</p>
        </div>
    </div>
</div>

<!-- 4. ПРАКТИКА -->
<div class="screen" id="practice-menu">
    <button class="back-btn" onclick="showScreen('main-screen')">← Назад в меню</button>
    <div class="section-header">
        <h1 class="section-title">Практика</h1>
    </div>
    
    <div class="grid-sections">
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Философия</h3>
            <p>Тесты на знание терминов и концепций.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Социология</h3>
            <p>Задачи на социальные процессы.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Политология</h3>
            <p>Анализ политических ситуаций.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Экономика</h3>
            <p>Расчётные задачи по микро- и макроэкономике.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Право</h3>
            <p>Правовые казусы и ситуации из практики.</p>
        </div>
        <div class="section-card" onclick="alert('Раздел в разработке')">
            <h3>Исторические кейсы</h3>
            <p>Анализ исторических документов.</p>
        </div>
    </div>
</div>

<script>
// --- Навигация ---
function showScreen(screenId) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(screenId).classList.add('active');
}

// --- Таймер ---
let timerInterval;
let timeRemaining = 0;
let isTimerRunning = false;

function startTimer(minutes) {
    timeRemaining = minutes * 60;
    updateTimerDisplay();
    showScreen('timer-screen');
    
    isTimerRunning = true;
    document.getElementById('timer-btn').textContent = 'Пауза';
    
    clearInterval(timerInterval);
    timerInterval = setInterval(() => {
        if (isTimerRunning && timeRemaining > 0) {
            timeRemaining--;
            updateTimerDisplay();
        } else if (timeRemaining === 0) {
            clearInterval(timerInterval);
            alert('Сессия завершена. Отличная работа.');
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
    btn.textContent = isTimerRunning ? 'Пауза' : 'Продолжить';
}

function stopAndExit() {
    clearInterval(timerInterval);
    isTimerRunning = false;
    showScreen('focus-menu');
}
</script>

</body>
</html>