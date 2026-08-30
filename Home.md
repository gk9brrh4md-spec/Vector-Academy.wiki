<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VECTOR — онлайн-школа английского</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --red: #E32636;
            --red-dark: #a11223;
            --cream: #EFDECD;
            --cream-dim: rgba(239, 222, 205, 0.65);
            --black: #000000;
            --black-soft: #0a0a0a;
            --black-card: #111111;
            --white: #ffffff;
            --line: rgba(239, 222, 205, 0.08);
            --font-display: 'Space Grotesk', sans-serif;
            --font-body: 'Inter', sans-serif;
            --font-accent: 'Manrope', sans-serif;
            --transition: 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: var(--font-body);
            background: var(--black);
            color: var(--cream);
            line-height: 1.6;
            overflow-x: hidden;
            position: relative;
        }

        /* Фоновые символы английского алфавита */
        .bg-symbols {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }
        .bg-symbols span {
            position: absolute;
            font-family: var(--font-display);
            font-size: 2rem;
            color: rgba(239, 222, 205, 0.03);
            user-select: none;
            animation: floatSymbol 20s infinite linear;
        }
        @keyframes floatSymbol {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 0.03; }
            50% { opacity: 0.06; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0.03; }
        }

        .container {
            width: 100%;
            max-width: 1240px;
            margin: 0 auto;
            padding: 0 24px;
            position: relative;
            z-index: 1;
        }

        /* Появление при скролле */
        .reveal {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }
        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Кнопки */
        .btn {
            display: inline-block;
            background: var(--red);
            color: var(--white);
            font-family: var(--font-accent);
            font-weight: 600;
            font-size: 0.85rem;
            padding: 16px 32px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            position: relative;
            overflow: hidden;
        }
        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }
        .btn:hover::before {
            left: 100%;
        }
        .btn:hover {
            background: var(--red-dark);
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(227, 38, 54, 0.3);
        }
        .btn-outline {
            background: transparent;
            border: 1px solid var(--cream);
            color: var(--cream);
        }
        .btn-outline:hover {
            background: var(--cream);
            color: var(--black);
        }

        /* Шапка */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 100;
            padding: 16px 0;
            background: rgba(0,0,0,0.85);
            border-bottom: 1px solid var(--line);
            backdrop-filter: blur(20px);
        }
        .header .container {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        .logo {
            font-family: var(--font-display);
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--white);
        }
        .logo span { color: var(--red); }
        .nav {
            display: flex;
            gap: 28px;
        }
        .nav a {
            font-size: 0.8rem;
            color: var(--cream);
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: color 0.3s;
            position: relative;
        }
        .nav a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--red);
            transition: width 0.3s;
        }
        .nav a:hover { color: var(--red); }
        .nav a:hover::after { width: 100%; }
        .burger {
            display: none;
            background: none;
            border: none;
            cursor: pointer;
        }
        .burger span {
            display: block;
            width: 24px;
            height: 2px;
            background: var(--cream);
            margin: 5px 0;
            transition: 0.3s;
        }
        .burger.active span:nth-child(1) { transform: rotate(45deg) translate(5px, 5px); }
        .burger.active span:nth-child(2) { opacity: 0; }
        .burger.active span:nth-child(3) { transform: rotate(-45deg) translate(5px, -5px); }

        /* Hero */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 120px 0 60px;
            background: radial-gradient(ellipse at 20% 30%, rgba(227,38,54,0.1) 0%, transparent 60%),
                        radial-gradient(ellipse at 80% 70%, rgba(239,222,205,0.05) 0%, transparent 40%),
                        var(--black);
            position: relative;
        }
        .hero::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 1px;
            background: linear-gradient(to right, transparent, var(--red), transparent);
            opacity: 0.5;
        }
        .hero .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        .hero-title {
            font-family: var(--font-display);
            font-size: 4rem;
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 24px;
            color: var(--white);
        }
        .hero-title span { color: var(--red); }
        .hero-subtitle {
            font-size: 1.1rem;
            color: var(--cream-dim);
            margin-bottom: 40px;
            max-width: 400px;
        }
        .hero-actions {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }
        .hero-image img {
            width: 100%;
            height: 480px;
            object-fit: cover;
            border-radius: 4px;
            filter: grayscale(100%) sepia(8%) brightness(0.9) contrast(1.05);
        }

        /* Секции */
        .section {
            padding: 80px 0;
            border-top: 1px solid var(--line);
            position: relative;
        }
        .section-label {
            font-family: var(--font-accent);
            font-size: 0.7rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: var(--red);
            margin-bottom: 12px;
        }
        .section-title {
            font-family: var(--font-display);
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--white);
            margin-bottom: 40px;
        }

        /* Преимущества */
        .adv-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }
        .adv-card {
            background: var(--black-card);
            border: 1px solid var(--line);
            padding: 28px 24px;
            border-radius: 4px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        .adv-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: var(--red);
            transform: scaleX(0);
            transition: transform 0.4s;
        }
        .adv-card:hover::before {
            transform: scaleX(1);
        }
        .adv-card:hover {
            border-color: var(--red);
            transform: translateY(-4px);
        }
        .adv-card h3 {
            font-family: var(--font-display);
            font-size: 1.2rem;
            color: var(--white);
            margin-bottom: 10px;
        }
        .adv-card p {
            font-size: 0.9rem;
            color: var(--cream-dim);
        }

        /* О нас */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        .about-text p {
            color: var(--cream-dim);
            margin-bottom: 16px;
        }
        .about-list {
            list-style: none;
            margin-top: 20px;
        }
        .about-list li {
            padding: 8px 0;
            border-bottom: 1px solid var(--line);
            color: var(--cream);
        }
        .about-list li::before {
            content: '— ';
            color: var(--red);
        }
        .about-image img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            border-radius: 4px;
            filter: grayscale(100%) sepia(8%) brightness(0.9) contrast(1.05);
        }

        /* Курсы */
        .courses-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
        }
        .course-card {
            background: var(--black-card);
            border: 1px solid var(--line);
            padding: 30px 24px;
            border-radius: 4px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        .course-card::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(to right, transparent, var(--red), transparent);
            opacity: 0;
            transition: opacity 0.3s;
        }
        .course-card:hover::after {
            opacity: 1;
        }
        .course-card:hover {
            border-color: var(--red);
            transform: translateY(-4px);
        }
        .course-card.hit {
            border-color: var(--red);
            box-shadow: 0 0 0 1px var(--red);
        }
        .badge-hit {
            position: absolute;
            top: -10px;
            right: 20px;
            background: var(--red);
            color: white;
            padding: 4px 12px;
            font-size: 0.65rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            border-radius: 2px;
            animation: glow 2s infinite;
        }
        @keyframes glow {
            0%, 100% { box-shadow: 0 0 10px rgba(227, 38, 54, 0.5); }
            50% { box-shadow: 0 0 20px rgba(227, 38, 54, 0.8); }
        }
        .course-card h3 {
            font-family: var(--font-display);
            font-size: 1.4rem;
            color: var(--white);
            margin-bottom: 12px;
        }
        .course-desc {
            color: var(--cream-dim);
            font-size: 0.9rem;
            margin-bottom: 20px;
        }
        .course-price {
            font-family: var(--font-display);
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--red);
            margin-bottom: 4px;
        }
        .course-duration {
            font-size: 0.8rem;
            color: var(--cream-dim);
            margin-bottom: 20px;
        }
        .btn-course {
            display: inline-block;
            padding: 12px 24px;
            border: 1px solid var(--cream);
            color: var(--cream);
            border-radius: 4px;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
        }
        .btn-course:hover {
            background: var(--red);
            border-color: var(--red);
            color: white;
        }

        /* Отзывы — листающийся слайдер */
        .reviews-slider-wrapper {
            position: relative;
            overflow: hidden;
        }
        .reviews-slider {
            display: flex;
            transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);
            gap: 24px;
        }
        .review-card {
            flex: 0 0 calc(33.333% - 16px);
            background: var(--black-card);
            border: 1px solid var(--line);
            padding: 28px 24px;
            border-radius: 4px;
            transition: all 0.3s;
        }
        .review-card:hover {
            border-color: var(--red);
        }
        .review-header {
            display: flex;
            align-items: center;
            gap: 14px;
            margin-bottom: 16px;
        }
        .review-avatar {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid var(--red);
            filter: grayscale(100%) sepia(8%) brightness(0.9) contrast(1.05);
        }
        .review-name {
            font-weight: 600;
            color: var(--white);
        }
        .review-profession {
            font-size: 0.8rem;
            color: var(--red);
        }
        .review-text {
            color: var(--cream-dim);
            font-style: italic;
        }
        .slider-controls {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin-top: 24px;
        }
        .slider-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 1px solid var(--line);
            background: transparent;
            color: var(--cream);
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .slider-btn:hover {
            background: var(--red);
            border-color: var(--red);
            color: white;
        }

        /* Форма */
        .form-wrapper {
            max-width: 600px;
            margin: 0 auto;
            background: var(--black-card);
            border: 1px solid var(--line);
            padding: 40px;
            border-radius: 4px;
            position: relative;
            overflow: hidden;
        }
        .form-wrapper::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(to right, transparent, var(--red), transparent);
        }
        .form-group {
            margin-bottom: 20px;
        }
        .form-group label {
            display: block;
            font-size: 0.8rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            color: var(--cream);
            margin-bottom: 8px;
        }
        .form-group input,
        .form-group select {
            width: 100%;
            padding: 14px 16px;
            background: rgba(0,0,0,0.5);
            border: 1px solid var(--line);
            color: var(--cream);
            border-radius: 4px;
            font-size: 0.95rem;
            outline: none;
            transition: border-color 0.3s;
        }
        .form-group input:focus,
        .form-group select:focus {
            border-color: var(--red);
        }
        .btn-submit {
            width: 100%;
            padding: 16px;
            background: var(--red);
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        .btn-submit::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }
        .btn-submit:hover::before {
            left: 100%;
        }
        .btn-submit:hover {
            background: var(--red-dark);
        }

        /* Таймер — компактный */
        .timer {
            display: flex;
            justify-content: center;
            gap: 16px;
            margin: 24px 0;
        }
        .timer-block {
            text-align: center;
        }
        .timer-number {
            font-family: var(--font-display);
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--white);
            line-height: 1;
        }
        .timer-label {
            font-size: 0.7rem;
            color: var(--white);
            opacity: 0.6;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 4px;
        }

        /* FAQ */
        .faq-list {
            max-width: 700px;
            margin: 0 auto;
        }
        .faq-item {
            border-bottom: 1px solid var(--line);
        }
        .faq-question {
            padding: 18px 0;
            cursor: pointer;
            font-weight: 600;
            color: var(--white);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .faq-icon {
            color: var(--red);
            font-size: 1.5rem;
            transition: transform 0.3s;
        }
        .faq-item.active .faq-icon {
            transform: rotate(45deg);
        }
        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease;
            color: var(--cream-dim);
        }
        .faq-item.active .faq-answer {
            max-height: 100px;
            padding-bottom: 16px;
        }

        /* Подвал */
        .footer {
            padding: 50px 0 20px;
            border-top: 1px solid var(--line);
            position: relative;
        }
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
            margin-bottom: 30px;
        }
        .footer h4 {
            font-size: 0.85rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            color: var(--white);
            margin-bottom: 14px;
        }
        .footer a, .footer p {
            color: var(--cream-dim);
            font-size: 0.85rem;
            display: block;
            margin-bottom: 8px;
        }
        .footer a:hover { color: var(--red); }
        .copyright {
            text-align: center;
            color: #555;
            font-size: 0.8rem;
            padding-top: 20px;
            border-top: 1px solid var(--line);
        }

        /* Адаптивность */
        @media (max-width: 1024px) {
            .adv-grid { grid-template-columns: repeat(2, 1fr); }
            .courses-grid { grid-template-columns: repeat(2, 1fr); }
            .review-card { flex: 0 0 calc(50% - 12px); }
        }
        @media (max-width: 768px) {
            .hero .container { grid-template-columns: 1fr; text-align: center; }
            .hero-title { font-size: 2.5rem; }
            .hero-actions { justify-content: center; }
            .hero-image img { height: 280px; }
            .about-grid { grid-template-columns: 1fr; }
            .courses-grid { grid-template-columns: 1fr; }
            .adv-grid { grid-template-columns: 1fr; }
            .review-card { flex: 0 0 100%; }
            .footer-grid { grid-template-columns: 1fr; }
            .nav {
                display: none;
                position: fixed;
                top: 0;
                left: 0;
                width: 100%;
                height: 100vh;
                background: rgba(0,0,0,0.98);
                flex-direction: column;
                justify-content: center;
                align-items: center;
                gap: 30px;
            }
            .nav.open { display: flex; }
            .burger { display: block; }
        }
    </style>
</head>
<body>

    <!-- ФОНОВЫЕ СИМВОЛЫ АНГЛИЙСКОГО АЛФАВИТА -->
    <div class="bg-symbols" id="bgSymbols"></div>

    <!-- ШАПКА -->
    <header class="header">
        <div class="container">
            <a href="#" class="logo">VECT<span>OR</span></a>
            <nav class="nav" id="nav">
                <a href="#courses">Курсы</a>
                <a href="#about">О нас</a>
                <a href="#reviews">Отзывы</a>
                <a href="#faq">FAQ</a>
                <a href="#signup">Записаться</a>
            </nav>
            <button class="burger" id="burger">
                <span></span><span></span><span></span>
            </button>
        </div>
    </header>

    <!-- ГЛАВНЫЙ ЭКРАН -->
    <section class="hero">
        <div class="container">
            <div class="hero-content reveal">
                <h1 class="hero-title">От нуля до<br><span>уверенного общения</span></h1>
                <p class="hero-subtitle">Онлайн-школа английского языка с фокусом на разговорную практику и реальный результат</p>
                <div class="hero-actions">
                    <a href="#signup" class="btn">Записаться</a>
                    <a href="#courses" class="btn btn-outline">Смотреть курсы</a>
                </div>
            </div>
            <div class="hero-image reveal">
                <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=800&auto=format&fit=crop" alt="Студент учит английский онлайн">
            </div>
        </div>
    </section>

    <!-- ПРЕИМУЩЕСТВА -->
    <section class="section" id="advantages">
        <div class="container">
            <div class="section-label">Преимущества</div>
            <h2 class="section-title">Что входит во все тарифы</h2>
            <div class="adv-grid">
                <div class="adv-card reveal">
                    <h3>Живые занятия</h3>
                    <p>Уроки в реальном времени с преподавателем-практиком</p>
                </div>
                <div class="adv-card reveal">
                    <h3>Домашние задания</h3>
                    <p>С проверкой и персональной обратной связью</p>
                </div>
                <div class="adv-card reveal">
                    <h3>Отслеживание прогресса</h3>
                    <p>Понятные метрики и еженедельные отчёты</p>
                </div>
                <div class="adv-card reveal">
                    <h3>Сертификат</h3>
                    <p>Международного образца по окончании</p>
                </div>
            </div>
        </div>
    </section>

    <!-- О НАС -->
    <section class="section" id="about">
        <div class="container">
            <div class="about-grid">
                <div class="about-text reveal">
                    <div class="section-label">О школе</div>
                    <h2 class="section-title">Образование, которое работает</h2>
                    <p>Мы создаем образование, которое работает на результат. Наши программы построены на реальных кейсах, а менторы — действующие специалисты из топовых языковых университетов.</p>
                    <ul class="about-list">
                        <li>Максимум разговорной речи</li>
                        <li>Актуальные темы и реальные ситуации</li>
                        <li>Индивидуальный темп</li>
                        <li>Постоянная обратная связь</li>
                        <li>Фокус на результате</li>
                    </ul>
                </div>
                <div class="about-image reveal">
                    <img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?q=80&w=700&auto=format&fit=crop" alt="Преподаватель английского">
                </div>
            </div>
        </div>
    </section>

    <!-- КУРСЫ -->
    <section class="section" id="courses">
        <div class="container">
            <div class="section-label">Курсы и цены</div>
            <h2 class="section-title">Выберите свой формат</h2>
            <div class="courses-grid">
                <div class="course-card reveal">
                    <h3>Мини-группа</h3>
                    <p class="course-desc">Занятия в группах по 4–6 человек. Живое общение и поддержка преподавателя.</p>
                    <div class="course-price">от 6 900 ₽</div>
                    <div class="course-duration">4–6 месяцев</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
                <div class="course-card reveal">
                    <h3>Индивидуальные</h3>
                    <p class="course-desc">Персональные уроки под ваши цели и темп. Максимум внимания.</p>
                    <div class="course-price">от 12 900 ₽</div>
                    <div class="course-duration">3–5 месяцев</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
                <div class="course-card hit reveal">
                    <span class="badge-hit">Хит продаж</span>
                    <h3>Интенсив</h3>
                    <p class="course-desc">Усиленная программа с повышенной нагрузкой и разговорной практикой.</p>
                    <div class="course-price">от 9 900 ₽</div>
                    <div class="course-duration">6–8 недель</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
                <div class="course-card reveal">
                    <h3>Премиум</h3>
                    <p class="course-desc">Индивидуальные занятия + куратор + разбор произношения.</p>
                    <div class="course-price">от 18 900 ₽</div>
                    <div class="course-duration">3–4 месяца</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
                <div class="course-card reveal">
                    <h3>English from Zero</h3>
                    <p class="course-desc">Для тех, кто начинает с нуля. Учимся говорить с первых занятий.</p>
                    <div class="course-price">от 6 900 ₽</div>
                    <div class="course-duration">4–6 месяцев</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
                <div class="course-card reveal">
                    <h3>Exam Prep (IELTS/TOEFL)</h3>
                    <p class="course-desc">Подготовка к международным экзаменам с акцентом на высокие баллы.</p>
                    <div class="course-price">от 9 900 ₽</div>
                    <div class="course-duration">2–4 месяца</div>
                    <a href="#signup" class="btn-course">Записаться</a>
                </div>
            </div>
        </div>
    </section>

    <!-- ОТЗЫВЫ — ЛИСТАЮЩИЙСЯ СЛАЙДЕР -->
    <section class="section" id="reviews">
        <div class="container">
            <div class="section-label">Отзывы</div>
            <h2 class="section-title">Что говорят студенты</h2>
            <div class="reviews-slider-wrapper">
                <div class="reviews-slider" id="reviewsSlider">
                    <div class="review-card">
                        <div class="review-header">
                            <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=100&auto=format&fit=crop" alt="Мария" class="review-avatar">
                            <div>
                                <div class="review-name">Мария, 28 лет</div>
                                <div class="review-profession">Маркетолог</div>
                            </div>
                        </div>
                        <p class="review-text">«За 3 месяца подняла английский с нуля до уверенного общения. Практика на каждом занятии!»</p>
                    </div>
                    <div class="review-card">
                        <div class="review-header">
                            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?q=80&w=100&auto=format&fit=crop" alt="Алексей" class="review-avatar">
                            <div>
                                <div class="review-name">Алексей, 34 года</div>
                                <div class="review-profession">IT-специалист</div>
                            </div>
                        </div>
                        <p class="review-text">«Через 2 месяца прошёл собеседование на английском в международную компанию.»</p>
                    </div>
                    <div class="review-card">
                        <div class="review-header">
                            <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?q=80&w=100&auto=format&fit=crop" alt="Ольга" class="review-avatar">
                            <div>
                                <div class="review-name">Ольга, 25 лет</div>
                                <div class="review-profession">Студентка</div>
                            </div>
                        </div>
                        <p class="review-text">«Сдала IELTS на 7.5 после курса. Практики больше, чем теории — это работает!»</p>
                    </div>
                </div>
            </div>
            <div class="slider-controls">
                <button class="slider-btn" id="prevBtn">←</button>
                <button class="slider-btn" id="nextBtn">→</button>
            </div>
        </div>
    </section>

    <!-- ФОРМА -->
    <section class="section" id="signup">
        <div class="container">
            <div class="form-wrapper reveal">
                <h2 class="section-title" style="text-align:center; margin-bottom:24px;">Записаться на курс</h2>
                <!-- Компактный таймер -->
                <div class="timer">
                    <div class="timer-block">
                        <div class="timer-number" id="days">02</div>
                        <div class="timer-label">дн</div>
                    </div>
                    <div class="timer-block">
                        <div class="timer-number" id="hours">14</div>
                        <div class="timer-label">ч</div>
                    </div>
                    <div class="timer-block">
                        <div class="timer-number" id="minutes">48</div>
                        <div class="timer-label">мин</div>
                    </div>
                    <div class="timer-block">
                        <div class="timer-number" id="seconds">22</div>
                        <div class="timer-label">сек</div>
                    </div>
                </div>
                <form id="signupForm">
                    <div class="form-group">
                        <label>Ваше имя</label>
                        <input type="text" id="name" placeholder="Иван" required>
                    </div>
                    <div class="form-group">
                        <label>Телефон</label>
                        <input type="tel" id="phone" placeholder="+7 900 000-00-00" required>
                    </div>
                    <div class="form-group">
                        <label>Email</label>
                        <input type="email" id="email" placeholder="you@example.com" required>
                    </div>
                    <div class="form-group">
                        <label>Выберите курс</label>
                        <select id="course">
                            <option>Мини-группа</option>
                            <option>Индивидуальные занятия</option>
                            <option>Интенсив</option>
                            <option>Премиум</option>
                            <option>English from Zero</option>
                            <option>Conversational English</option>
                            <option>Business English</option>
                            <option>Intensive Speaking</option>
                            <option>Exam Prep (IELTS/TOEFL)</option>
                        </select>
                    </div>
                    <button type="submit" class="btn-submit">Записаться на курс</button>
                </form>
                <div id="formMessage" style="text-align:center; margin-top:16px; font-weight:600; color:var(--red);"></div>
            </div>
        </div>
    </section>

    <!-- FAQ -->
    <section class="section" id="faq">
        <div class="container">
            <div class="section-label">FAQ</div>
            <h2 class="section-title">Частые вопросы</h2>
            <div class="faq-list">
                <div class="faq-item">
                    <div class="faq-question">Как быстро я заговорю на английском? <span class="faq-icon">+</span></div>
                    <div class="faq-answer">Уже после первого месяца вы начнёте строить простые фразы. Через 3-4 месяца уверенно общаетесь на бытовые темы.</div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">Можно ли совмещать с работой? <span class="faq-icon">+</span></div>
                    <div class="faq-answer">Да, гибкий график позволяет заниматься утром, вечером или в выходные. Материалы доступны 24/7.</div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">Что если я никогда не учил английский? <span class="faq-icon">+</span></div>
                    <div class="faq-answer">Курс English from Zero создан специально для вас. Мы начнём с алфавита и базовых фраз.</div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">Выдаёте ли вы сертификат? <span class="faq-icon">+</span></div>
                    <div class="faq-answer">Да, после успешного окончания курса вы получите именной сертификат Vector Academy.</div>
                </div>
            </div>
        </div>
    </section>

    <!-- ПОДВАЛ -->
    <footer class="footer" id="contacts">
        <div class="container">
            <div class="footer-grid">
                <div>
                    <h4>Vector Academy</h4>
                    <p>Онлайн-школа английского языка</p>
                </div>
                <div>
                    <h4>Контакты</h4>
                    <p>+7 800 555-35-35</p>
                    <p>hello@vector.academy</p>
                    <p>Москва, ул. Тверская, 12</p>
                </div>
                <div>
                    <h4>Навигация</h4>
                    <a href="#courses">Курсы</a>
                    <a href="#about">О нас</a>
                    <a href="#reviews">Отзывы</a>
                </div>
                <div>
                    <h4>Соцсети</h4>
                    <p>Telegram / YouTube / VK</p>
                </div>
            </div>
            <div class="copyright">© 2025 Vector Academy. Все права защищены.</div>
        </div>
    </footer>

    <script>
        // Фоновые символы английского алфавита
        const bgSymbols = document.getElementById('bgSymbols');
        const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
        for (let i = 0; i < 25; i++) {
            const span = document.createElement('span');
            span.textContent = letters[Math.floor(Math.random() * letters.length)];
            span.style.left = Math.random() * 100 + '%';
            span.style.animationDuration = (15 + Math.random() * 20) + 's';
            span.style.animationDelay = Math.random() * 10 + 's';
            span.style.fontSize = (1 + Math.random() * 3) + 'rem';
            bgSymbols.appendChild(span);
        }

        // Бургер-меню
        const burger = document.getElementById('burger');
        const nav = document.getElementById('nav');
        burger.addEventListener('click', () => {
            burger.classList.toggle('active');
            nav.classList.toggle('open');
        });
        document.querySelectorAll('.nav a').forEach(link => {
            link.addEventListener('click', () => {
                burger.classList.remove('active');
                nav.classList.remove('open');
            });
        });

        // Появление при скролле
        const revealElements = document.querySelectorAll('.reveal');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                    observer.unobserve(entry.target);
                }
            });
        }, { threshold: 0.1 });
        revealElements.forEach(el => observer.observe(el));

        // Слайдер отзывов
        const slider = document.getElementById('reviewsSlider');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        let currentSlide = 0;
        const slideCount = document.querySelectorAll('.review-card').length;
        const slideWidth = () => {
            const card = document.querySelector('.review-card');
            return card ? card.offsetWidth + 24 : 0;
        };

        function updateSlider() {
            slider.style.transform = `translateX(-${currentSlide * slideWidth()}px)`;
        }

        nextBtn.addEventListener('click', () => {
            if (currentSlide < slideCount - 1) {
                currentSlide++;
                updateSlider();
            }
        });

        prevBtn.addEventListener('click', () => {
            if (currentSlide > 0) {
                currentSlide--;
                updateSlider();
            }
        });

        window.addEventListener('resize', updateSlider);

        // Таймер обратного отсчёта
        let totalSeconds = 2 * 24 * 60 * 60 + 14 * 60 * 60 + 48 * 60 + 22;
        function updateTimer() {
            const days = Math.floor(totalSeconds / (24 * 3600));
            const hours = Math.floor((totalSeconds % (24 * 3600)) / 3600);
            const minutes = Math.floor((totalSeconds % 3600) / 60);
            const seconds = totalSeconds % 60;
            document.getElementById('days').textContent = String(days).padStart(2, '0');
            document.getElementById('hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('minutes').textContent = String(minutes).padStart(2, '0');
            document.getElementById('seconds').textContent = String(seconds).padStart(2, '0');
            if (totalSeconds > 0) totalSeconds--;
        }
        updateTimer();
        setInterval(updateTimer, 1000);

        // Форма
        const signupForm = document.getElementById('signupForm');
        const formMessage = document.getElementById('formMessage');
        signupForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('name').value.trim();
            const phone = document.getElementById('phone').value.trim();
            const email = document.getElementById('email').value.trim();
            const course = document.getElementById('course').value;
            if (name && phone && email) {
                formMessage.textContent = `Спасибо, ${name}! Мы свяжемся с вами по курсу «${course}».`;
                signupForm.reset();
            } else {
                formMessage.textContent = 'Пожалуйста, заполните все поля.';
            }
        });

        // FAQ аккордеон
        document.querySelectorAll('.faq-question').forEach(question => {
            question.addEventListener('click', () => {
                const parent = question.parentElement;
                const isActive = parent.classList.contains('active');
                document.querySelectorAll('.faq-item').forEach(item => item.classList.remove('active'));
                if (!isActive) parent.classList.add('active');
            });
        });
    </script>
</body>
</html>