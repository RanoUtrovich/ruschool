<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Ru School — Панель управления</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    :root {
      --bg: #f5f6f8;
      --card: #ffffff;
      --text: #172033;
      --muted: #788195;
      --border: #e6e9ef;
      --accent: #172033;
      --accent-light: #eef1f6;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* Верхняя панель */

    .topbar {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 18px 24px;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .topbar-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.5px;
    }

    .profile {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--accent-light);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
    }

    /* Основной контейнер */

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 28px 24px 100px;
    }

    .welcome {
      margin-bottom: 24px;
    }

    .welcome h1 {
      font-size: 30px;
      margin-bottom: 6px;
      letter-spacing: -0.7px;
    }

    .welcome p {
      color: var(--muted);
      font-size: 15px;
    }

    /* Статистика */

    .section-title {
      font-size: 18px;
      margin-bottom: 14px;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-bottom: 28px;
    }

    .stat {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
    }

    .stat-label {
      color: var(--muted);
      font-size: 13px;
      margin-bottom: 10px;
    }

    .stat-number {
      font-size: 28px;
      font-weight: 800;
    }

    /* Быстрые действия */

    .actions {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-bottom: 28px;
    }

    .action {
      border: 1px solid var(--border);
      background: var(--card);
      border-radius: 14px;
      padding: 17px;
      cursor: pointer;
      text-align: left;
      font-family: inherit;
      transition: 0.2s;
    }

    .action:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
    }

    .action-icon {
      font-size: 22px;
      margin-bottom: 9px;
    }

    .action-title {
      font-weight: 700;
      font-size: 14px;
      margin-bottom: 4px;
    }

    .action-text {
      color: var(--muted);
      font-size: 12px;
    }

    /* Расписание */

    .schedule {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
    }

    .schedule-header {
      padding: 18px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .schedule-header h2 {
      font-size: 18px;
    }

    .date {
      color: var(--muted);
      font-size: 13px;
    }

    .empty {
      padding: 45px 20px;
      text-align: center;
    }

    .empty-icon {
      font-size: 36px;
      margin-bottom: 12px;
    }

    .empty h3 {
      font-size: 16px;
      margin-bottom: 6px;
    }

    .empty p {
      color: var(--muted);
      font-size: 13px;
    }

    /* Нижняя навигация */

    .bottom-nav {
      display: none;
    }

    /* Планшет */

    @media (max-width: 850px) {

      .stats {
        grid-template-columns: repeat(2, 1fr);
      }

      .actions {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    /* Телефон */

    @media (max-width: 600px) {

      .topbar {
        padding: 15px 16px;
      }

      .logo {
        font-size: 21px;
      }

      .container {
        padding: 22px 15px 90px;
      }

      .welcome h1 {
        font-size: 25px;
      }

      .stats {
        gap: 9px;
        margin-bottom: 24px;
      }

      .stat {
        padding: 15px;
        border-radius: 13px;
      }

      .stat-number {
        font-size: 23px;
      }

      .actions {
        gap: 9px;
      }

      .action {
        padding: 15px;
      }

      .schedule-header {
        padding: 16px;
      }

      .bottom-nav {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        height: 65px;
        background: rgba(255, 255, 255, 0.97);
        border-top: 1px solid var(--border);
        display: flex;
        justify-content: space-around;
        align-items: center;
        z-index: 20;
      }

      .nav-item {
        text-decoration: none;
        color: var(--muted);
        font-size: 11px;
        text-align: center;
      }

      .nav-icon {
        display: block;
        font-size: 20px;
        margin-bottom: 3px;
      }

      .nav-item.active {
        color: var(--text);
        font-weight: 700;
      }
    }
  </style>
</head>

<body>

  <header class="topbar">
    <div class="topbar-inner">
      <div class="logo">Ru School</div>
      <div class="profile">R</div>
    </div>
  </header>

  <main class="container">

    <section class="welcome">
      <h1>Добро пожаловать 👋</h1>
      <p>Панель управления школой</p>
    </section>

    <h2 class="section-title">Сегодня</h2>

    <section class="stats">

      <div class="stat">
        <div class="stat-label">Ученики</div>
        <div class="stat-number">0</div>
      </div>

      <div class="stat">
        <div class="stat-label">Занятия</div>
        <div class="stat-number">0</div>
      </div>

      <div class="stat">
        <div class="stat-label">Заявки</div>
        <div class="stat-number">0</div>
      </div>

      <div class="stat">
        <div class="stat-label">Оплаты</div>
        <div class="stat-number">0 ₽</div>
      </div>

    </section>

    <h2 class="section-title">Быстрые действия</h2>

    <section class="actions">

      <button class="action">
        <div class="action-icon">👨‍🎓</div>
        <div class="action-title">Добавить ученика</div>
        <div class="action-text">Создать карточку ученика</div>
      </button>

      <button class="action">
        <div class="action-icon">👥</div>
        <div class="action-title">Создать группу</div>
        <div class="action-text">Новая учебная группа</div>
      </button>

      <button class="action">
        <div class="action-icon">📅</div>
        <div class="action-title">Добавить занятие</div>
        <div class="action-text">Запланировать урок</div>
      </button>

      <button class="action">
        <div class="action-icon">📝</div>
        <div class="action-title">Новая заявка</div>
        <div class="action-text">Добавить обращение</div>
      </button>

    </section>

    <h2 class="section-title">Расписание</h2>

    <section class="schedule">

      <div class="schedule-header">
        <h2>Сегодняшние занятия</h2>
        <div class="date">Сегодня</div>
      </div>

      <div class="empty">
        <div class="empty-icon">📚</div>
        <h3>Занятий пока нет</h3>
        <p>Когда появятся занятия, они будут отображаться здесь.</p>
      </div>

    </section>

  </main>

  <nav class="bottom-nav">

    <a href="#" class="nav-item active">
      <span class="nav-icon">🏠</span>
      Главная
    </a>

    <a href="#" class="nav-item">
      <span class="nav-icon">👨‍🎓</span>
      Ученики
    </a>

    <a href="#" class="nav-item">
      <span class="nav-icon">📅</span>
      Расписание
    </a>

    <a href="#" class="nav-item">
      <span class="nav-icon">📝</span>
      Заявки
    </a>

    <a href="#" class="nav-item">
      <span class="nav-icon">☰</span>
      Ещё
    </a>

  </nav>

</body>
</html>
