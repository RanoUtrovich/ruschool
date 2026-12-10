<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0, maximum-scale=1.0, viewport-fit=cover"
  >

  <title>Ru School</title>

  <style>
    * {
      box-sizing: border-box;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-width: 0;
      overflow-x: hidden;
    }

    body {
      font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        Arial,
        sans-serif;

      background: #f5f6f8;
      color: #172033;
      -webkit-text-size-adjust: 100%;
    }

    /* ===== ВЕРХНЯЯ ПАНЕЛЬ ===== */

    .topbar {
      width: 100%;
      background: #ffffff;
      border-bottom: 1px solid #e6e9ef;
    }

    .topbar-inner {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 16px 20px;

      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-size: 23px;
      font-weight: 800;
      letter-spacing: -0.5px;
    }

    .profile {
      width: 40px;
      height: 40px;
      flex: 0 0 40px;

      border-radius: 50%;
      background: #eef1f6;

      display: flex;
      align-items: center;
      justify-content: center;

      font-weight: 700;
    }

    /* ===== ОСНОВНАЯ ОБЛАСТЬ ===== */

    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;

      padding: 24px 20px 90px;
    }

    .welcome {
      margin-bottom: 24px;
    }

    .welcome h1 {
      margin: 0 0 6px;
      font-size: 30px;
      line-height: 1.15;
      letter-spacing: -0.7px;
    }

    .welcome p {
      margin: 0;
      color: #788195;
      font-size: 15px;
    }

    .section-title {
      margin: 0 0 14px;
      font-size: 19px;
      line-height: 1.2;
    }

    /* ===== СТАТИСТИКА ===== */

    .stats {
      width: 100%;

      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;

      margin-bottom: 26px;
    }

    .stat {
      min-width: 0;

      background: #ffffff;
      border: 1px solid #e6e9ef;
      border-radius: 15px;

      padding: 18px;
    }

    .stat-label {
      margin-bottom: 9px;

      color: #788195;
      font-size: 13px;
    }

    .stat-number {
      font-size: 27px;
      font-weight: 800;
      line-height: 1;
    }

    /* ===== БЫСТРЫЕ ДЕЙСТВИЯ ===== */

    .actions {
      width: 100%;

      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;

      margin-bottom: 26px;
    }

    .action {
      width: 100%;
      min-width: 0;

      border: 1px solid #e6e9ef;
      background: #ffffff;
      border-radius: 14px;

      padding: 16px;

      text-align: left;
      font-family: inherit;
      cursor: pointer;
    }

    .action-icon {
      margin-bottom: 8px;
      font-size: 21px;
    }

    .action-title {
      margin-bottom: 4px;

      color: #2f80ed;
      font-size: 14px;
      font-weight: 700;
    }

    .action-text {
      color: #788195;
      font-size: 12px;
      line-height: 1.35;
    }

    /* ===== РАСПИСАНИЕ ===== */

    .schedule {
      width: 100%;

      background: #ffffff;
      border: 1px solid #e6e9ef;
      border-radius: 16px;

      overflow: hidden;
    }

    .schedule-header {
      padding: 17px 18px;
      border-bottom: 1px solid #e6e9ef;

      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .schedule-header h2 {
      margin: 0;
      font-size: 17px;
    }

    .date {
      color: #788195;
      font-size: 12px;
      white-space: nowrap;
    }

    .empty {
      min-height: 250px;

      padding: 40px 20px;

      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;

      text-align: center;
    }

    .empty-icon {
      margin-bottom: 10px;
      font-size: 34px;
    }

    .empty h3 {
      margin: 0 0 6px;
      font-size: 16px;
    }

    .empty p {
      max-width: 360px;
      margin: 0;

      color: #788195;
      font-size: 13px;
      line-height: 1.4;
    }

    /* ===== НИЖНЯЯ НАВИГАЦИЯ ===== */

    .bottom-nav {
      display: none;
    }

    /* ===== ПЛАНШЕТ ===== */

    @media (max-width: 850px) {

      .stats {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }

      .actions {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    /* ===== ТЕЛЕФОН ===== */

    @media (max-width: 600px) {

      .topbar-inner {
        padding: 14px 16px;
      }

      .logo {
        font-size: 21px;
      }

      .profile {
        width: 38px;
        height: 38px;
        flex-basis: 38px;
      }

      .container {
        padding: 21px 14px 88px;
      }

      .welcome {
        margin-bottom: 22px;
      }

      .welcome h1 {
        font-size: 25px;
      }

      .welcome p {
        font-size: 14px;
      }

      .section-title {
        font-size: 18px;
      }

      .stats {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 9px;
        margin-bottom: 24px;
      }

      .stat {
        padding: 15px;
        border-radius: 13px;
      }

      .stat-label {
        font-size: 12px;
      }

      .stat-number {
        font-size: 23px;
      }

      .actions {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 9px;
        margin-bottom: 24px;
      }

      .action {
        padding: 14px;
        border-radius: 13px;
      }

      .action-icon {
        font-size: 20px;
      }

      .action-title {
        font-size: 13px;
      }

      .action-text {
        font-size: 11px;
      }

      .schedule-header {
        padding: 15px;
      }

      .empty {
        min-height: 220px;
        padding: 30px 15px;
      }

      /* Нижнее меню */

      .bottom-nav {
        position: fixed;
        left: 0;
        right: 0;
        bottom: 0;

        width: 100%;
        height: 64px;

        padding-bottom: env(safe-area-inset-bottom);

        background: rgba(255, 255, 255, 0.98);
        border-top: 1px solid #e6e9ef;

        display: grid;
        grid-template-columns: repeat(5, minmax(0, 1fr));

        z-index: 100;
      }

      .nav-item {
        min-width: 0;

        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;

        text-decoration: none;
        color: #788195;

        font-size: 10px;
        line-height: 1;
      }

      .nav-icon {
        margin-bottom: 4px;
        font-size: 19px;
      }

      .nav-item.active {
        color: #172033;
        font-weight: 700;
      }
    }

    /* ===== ОЧЕНЬ МАЛЕНЬКИЕ ЭКРАНЫ ===== */

    @media (max-width: 380px) {

      .container {
        padding-left: 11px;
        padding-right: 11px;
      }

      .stats,
      .actions {
        gap: 7px;
      }

      .stat {
        padding: 13px;
      }

      .action {
        padding: 12px;
      }

      .welcome h1 {
        font-size: 23px;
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
