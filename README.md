<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>วิทยาลัยเทคโนโลยีดิจิทัล - Digital Technology College</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@200;300;400;500;600;700;800&family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #0066FF;
            --light-blue: #4D94FF;
            --sky-blue: #E6F2FF;
            --deep-blue: #003D99;
            --dark: #0A0E27;
            --charcoal: #1A1D35;
            --white: #FFFFFF;
            --off-white: #F8FAFC;
            --light-gray: #E2E8F0;
            --text-gray: #64748B;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Prompt', sans-serif;
            color: var(--dark);
            overflow-x: hidden;
            background: var(--white);
        }

        /* ========== HEADER SECTION ========== */
        header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--light-gray);
            transition: all 0.3s ease;
        }

        header.scrolled {
            box-shadow: 0 10px 40px rgba(0, 102, 255, 0.08);
        }

        .announcement-bar {
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            color: white;
            padding: 12px 0;
            text-align: center;
            font-size: 0.9rem;
            font-weight: 500;
            animation: slideDown 0.5s ease-out;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-100%);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .announcement-bar a {
            color: white;
            text-decoration: underline;
            margin-left: 10px;
            font-weight: 600;
        }

        .header-top {
            background: var(--dark);
            color: white;
            padding: 10px 0;
        }

        .header-top .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.85rem;
        }

        .contact-links a {
            color: rgba(255, 255, 255, 0.9);
            text-decoration: none;
            margin-right: 30px;
            transition: color 0.3s;
        }

        .contact-links a:hover {
            color: var(--light-blue);
        }

        .social-bar a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 32px;
            height: 32px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            color: white;
            text-decoration: none;
            margin-left: 8px;
            transition: all 0.3s;
        }

        .social-bar a:hover {
            background: var(--primary-blue);
            transform: translateY(-3px);
        }

        .header-main {
            padding: 20px 0;
        }

        .header-main .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .logo-box {
            width: 70px;
            height: 70px;
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            position: relative;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 102, 255, 0.3);
        }

        .logo-box::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }

        .brand-text h1 {
            font-family: 'Kanit', sans-serif;
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--dark);
            letter-spacing: -0.5px;
            margin-bottom: 3px;
        }

        .brand-text p {
            color: var(--text-gray);
            font-size: 0.85rem;
            font-weight: 400;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 5px;
        }

        nav ul li a {
            display: block;
            color: var(--dark);
            text-decoration: none;
            padding: 12px 24px;
            border-radius: 10px;
            font-weight: 500;
            transition: all 0.3s;
            position: relative;
        }

        nav ul li a::before {
            content: '';
            position: absolute;
            bottom: 6px;
            left: 50%;
            transform: translateX(-50%) scaleX(0);
            width: 30px;
            height: 3px;
            background: var(--primary-blue);
            border-radius: 2px;
            transition: transform 0.3s;
        }

        nav ul li a:hover,
        nav ul li.active a {
            color: var(--primary-blue);
            background: var(--sky-blue);
        }

        nav ul li a:hover::before,
        nav ul li.active a::before {
            transform: translateX(-50%) scaleX(1);
        }

        /* ========== MAIN CONTENT ========== */
        main {
            min-height: 600px;
            margin-top: 155px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 40px;
        }

        /* Hero Section */
        .hero-section {
            position: relative;
            min-height: 90vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, var(--dark) 0%, var(--charcoal) 100%);
            overflow: hidden;
        }

        .hero-bg-pattern {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            opacity: 0.05;
            background-image: 
                repeating-linear-gradient(45deg, transparent, transparent 50px, var(--primary-blue) 50px, var(--primary-blue) 51px),
                repeating-linear-gradient(-45deg, transparent, transparent 50px, var(--primary-blue) 50px, var(--primary-blue) 51px);
        }

        .hero-decoration {
            position: absolute;
            top: 0;
            right: 0;
            width: 50%;
            height: 100%;
            background: radial-gradient(circle at 80% 20%, rgba(0, 102, 255, 0.15) 0%, transparent 60%);
        }

        .floating-shapes {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        .shape {
            position: absolute;
            background: var(--primary-blue);
            opacity: 0.1;
            border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
            animation: float-shape 20s ease-in-out infinite;
        }

        .shape:nth-child(1) {
            width: 300px;
            height: 300px;
            top: 10%;
            right: 10%;
            animation-delay: 0s;
        }

        .shape:nth-child(2) {
            width: 200px;
            height: 200px;
            bottom: 20%;
            right: 30%;
            animation-delay: 5s;
        }

        .shape:nth-child(3) {
            width: 150px;
            height: 150px;
            top: 50%;
            right: 5%;
            animation-delay: 10s;
        }

        @keyframes float-shape {
            0%, 100% {
                transform: translate(0, 0) rotate(0deg);
                border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
            }
            25% {
                transform: translate(20px, -20px) rotate(90deg);
                border-radius: 58% 42% 75% 25% / 76% 46% 54% 24%;
            }
            50% {
                transform: translate(-20px, 20px) rotate(180deg);
                border-radius: 50% 50% 33% 67% / 55% 27% 73% 45%;
            }
            75% {
                transform: translate(20px, 20px) rotate(270deg);
                border-radius: 33% 67% 58% 42% / 63% 68% 32% 37%;
            }
        }

        .hero-content {
            position: relative;
            z-index: 10;
            max-width: 750px;
        }

        .hero-label {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: white;
            padding: 12px 24px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 500;
            margin-bottom: 35px;
            animation: fadeInUp 0.8s ease-out;
        }

        .hero-label .dot {
            width: 8px;
            height: 8px;
            background: var(--light-blue);
            border-radius: 50%;
            animation: pulse-dot 2s ease-in-out infinite;
        }

        @keyframes pulse-dot {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.3); opacity: 0.8; }
        }

        .hero-content h1 {
            font-family: 'Kanit', sans-serif;
            font-size: 5.5rem;
            font-weight: 800;
            color: white;
            line-height: 1.1;
            margin-bottom: 30px;
            letter-spacing: -2px;
            animation: fadeInUp 0.8s ease-out 0.2s both;
        }

        .hero-content h1 .highlight {
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-content p {
            font-size: 1.25rem;
            color: rgba(255, 255, 255, 0.85);
            line-height: 1.9;
            margin-bottom: 45px;
            font-weight: 300;
            animation: fadeInUp 0.8s ease-out 0.4s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            animation: fadeInUp 0.8s ease-out 0.6s both;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 18px 40px;
            border-radius: 12px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid transparent;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            color: white;
            box-shadow: 0 10px 30px rgba(0, 102, 255, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0, 102, 255, 0.5);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-color: rgba(255, 255, 255, 0.3);
            color: white;
        }

        .btn-secondary:hover {
            background: white;
            color: var(--primary-blue);
            border-color: white;
        }

        /* Welcome Section */
        .welcome-section {
            padding: 120px 0;
            background: var(--white);
            position: relative;
        }

        .welcome-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 150px;
            background: linear-gradient(to bottom, var(--sky-blue), transparent);
        }

        .section-header {
            text-align: center;
            margin-bottom: 80px;
            position: relative;
            z-index: 2;
        }

        .section-tag {
            display: inline-block;
            color: var(--primary-blue);
            font-weight: 700;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 20px;
            position: relative;
        }

        .section-tag::before,
        .section-tag::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 40px;
            height: 2px;
            background: var(--primary-blue);
        }

        .section-tag::before {
            left: -60px;
        }

        .section-tag::after {
            right: -60px;
        }

        .section-header h2 {
            font-family: 'Kanit', sans-serif;
            font-size: 3.8rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 25px;
            letter-spacing: -1.5px;
        }

        .section-header p {
            font-size: 1.2rem;
            color: var(--text-gray);
            max-width: 800px;
            margin: 0 auto;
            line-height: 1.9;
        }

        .stats-wrapper {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-top: 60px;
        }

        .stat-box {
            text-align: center;
            padding: 50px 30px;
            background: white;
            border: 2px solid var(--light-gray);
            border-radius: 20px;
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
        }

        .stat-box::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-blue), var(--light-blue));
            transform: scaleX(0);
            transition: transform 0.4s;
        }

        .stat-box:hover {
            transform: translateY(-10px);
            border-color: var(--primary-blue);
            box-shadow: 0 20px 50px rgba(0, 102, 255, 0.15);
        }

        .stat-box:hover::before {
            transform: scaleX(1);
        }

        .stat-value {
            font-family: 'Kanit', sans-serif;
            font-size: 4.5rem;
            font-weight: 800;
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
            line-height: 1;
        }

        .stat-description {
            font-size: 1.1rem;
            color: var(--dark);
            font-weight: 600;
        }

        /* Features Section */
        .features-section {
            padding: 120px 0;
            background: var(--off-white);
            position: relative;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 35px;
        }

        .feature-item {
            background: white;
            padding: 45px;
            border-radius: 20px;
            border: 2px solid var(--light-gray);
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
        }

        .feature-item::before {
            content: '';
            position: absolute;
            top: -100%;
            left: 0;
            right: 0;
            height: 100%;
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            transition: top 0.4s;
            z-index: 1;
        }

        .feature-item:hover::before {
            top: 0;
        }

        .feature-item:hover {
            border-color: var(--primary-blue);
            transform: translateY(-8px);
            box-shadow: 0 20px 50px rgba(0, 102, 255, 0.2);
        }

        .feature-item > * {
            position: relative;
            z-index: 2;
            transition: color 0.4s;
        }

        .feature-item:hover > * {
            color: white;
        }

        .feature-icon-wrapper {
            width: 85px;
            height: 85px;
            background: linear-gradient(135deg, var(--sky-blue), white);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.8rem;
            margin-bottom: 30px;
            transition: all 0.4s;
        }

        .feature-item:hover .feature-icon-wrapper {
            background: rgba(255, 255, 255, 0.2);
            transform: scale(1.1) rotate(5deg);
        }

        .feature-item h3 {
            font-family: 'Kanit', sans-serif;
            font-size: 1.6rem;
            color: var(--dark);
            margin-bottom: 15px;
            font-weight: 700;
        }

        .feature-item p {
            color: var(--text-gray);
            line-height: 1.9;
            font-size: 1rem;
        }

        /* News Section */
        .news-section {
            padding: 120px 0;
            background: white;
        }

        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 40px;
        }

        .news-item {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            border: 2px solid var(--light-gray);
            transition: all 0.4s;
        }

        .news-item:hover {
            transform: translateY(-10px);
            border-color: var(--primary-blue);
            box-shadow: 0 25px 60px rgba(0, 102, 255, 0.15);
        }

        .news-thumbnail {
            width: 100%;
            height: 280px;
            background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3rem;
            position: relative;
            overflow: hidden;
        }

        .news-thumbnail::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.2) 0%, transparent 60%),
                radial-gradient(circle at 70% 70%, rgba(255, 255, 255, 0.1) 0%, transparent 60%);
        }

        .news-content {
            padding: 35px;
        }

        .news-meta {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
            font-size: 0.9rem;
        }

        .news-badge {
            background: var(--sky-blue);
            color: var(--primary-blue);
            padding: 6px 18px;
            border-radius: 50px;
            font-weight: 600;
        }

        .news-date {
            color: var(--text-gray);
        }

        .news-content h3 {
            font-family: 'Kanit', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 15px;
            line-height: 1.5;
        }

        .news-content p {
            color: var(--text-gray);
            line-height: 1.9;
            margin-bottom: 25px;
        }

        .read-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: var(--primary-blue);
            text-decoration: none;
            font-weight: 700;
            transition: gap 0.3s;
        }

        .read-link:hover {
            gap: 15px;
        }

        /* ========== FOOTER SECTION ========== */
        footer {
            background: var(--dark);
            color: white;
            padding: 80px 0 0;
            position: relative;
            overflow: hidden;
        }

        footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, 
                var(--primary-blue) 0%, 
                var(--light-blue) 25%, 
                var(--primary-blue) 50%, 
                var(--light-blue) 75%, 
                var(--primary-blue) 100%);
            background-size: 200% 100%;
            animation: gradient-flow 4s linear infinite;
        }

        @keyframes gradient-flow {
            0% { background-position: 0% 0%; }
            100% { background-position: 200% 0%; }
        }

        .footer-main {
            display: grid;
            grid-template-columns: 2.5fr 1fr 1fr 1.5fr;
            gap: 60px;
            padding-bottom: 60px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .footer-brand h3 {
            font-family: 'Kanit', sans-serif;
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .footer-brand p {
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.9;
            margin-bottom: 30px;
        }

        .footer-socials {
            display: flex;
            gap: 12px;
        }

        .footer-socials a {
            width: 48px;
            height: 48px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
            font-size: 1.2rem;
        }

        .footer-socials a:hover {
            background: var(--primary-blue);
            border-color: var(--primary-blue);
            transform: translateY(-5px);
        }

        .footer-column h4 {
            font-family: 'Kanit', sans-serif;
            font-size: 1.2rem;
            margin-bottom: 25px;
            font-weight: 700;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 15px;
        }

        .footer-column ul li a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            transition: all 0.3s;
            display: inline-block;
        }

        .footer-column ul li a:hover {
            color: var(--light-blue);
            transform: translateX(5px);
        }

        .footer-bottom {
            padding: 30px 0;
            text-align: center;
        }

        .footer-bottom p {
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 1200px) {
            .hero-content h1 {
                font-size: 4rem;
            }

            .footer-main {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 768px) {
            main {
                margin-top: 130px;
            }

            .header-main .container {
                flex-direction: column;
                gap: 20px;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }

            .hero-content h1 {
                font-size: 2.8rem;
            }

            .section-header h2 {
                font-size: 2.5rem;
            }

            .footer-main {
                grid-template-columns: 1fr;
            }

            .features-grid,
            .news-grid,
            .stats-wrapper {
                grid-template-columns: 1fr;
            }

            .hero-buttons {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- ========== HEADER ========== -->
    <header>
        <div class="announcement-bar">
            🎉 ประกาศ: เปิดรับสมัครหลักสูตรใหม่ AI & Machine Learning ประจำปี 2568
            <a href="#admission">สมัครเลย →</a>
        </div>

        <div class="header-top">
            <div class="container">
                <div class="contact-links">
                    <a href="tel:0212345678">📞 02-123-45678</a>
                    <a href="mailto:info@digitaltech.ac.th">✉️ info@digitaltech.ac.th</a>
                </div>
                <div class="social-bar">
                    <a href="#" title="Facebook">f</a>
                    <a href="#" title="Instagram">📷</a>
                    <a href="#" title="YouTube">▶</a>
                    <a href="#" title="LinkedIn">in</a>
                </div>
            </div>
        </div>

        <div class="header-main">
            <div class="container">
                <div class="brand">
                    <div class="logo-box">💻</div>
                    <div class="brand-text">
                        <h1>วิทยาลัยเทคโนโลยีดิจิทัล</h1>
                        <p>Digital Technology College</p>
                    </div>
                </div>

                <nav>
                    <ul>
                        <li class="active"><a href="#hero">หน้าหลัก</a></li>
                        <li><a href="#welcome">เกี่ยวกับ</a></li>
                        <li><a href="#features">หลักสูตร</a></li>
                        <li><a href="#admission">รับสมัคร</a></li>
                        <li><a href="#news">ข่าวสาร</a></li>
                        <li><a href="#footer">ติดต่อ</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- ========== MAIN CONTENT ========== -->
    <main>
        <!-- Hero Section -->
        <section class="hero-section" id="hero">
            <div class="hero-bg-pattern"></div>
            <div class="hero-decoration"></div>
            <div class="floating-shapes">
                <div class="shape"></div>
                <div class="shape"></div>
                <div class="shape"></div>
            </div>

            <div class="container">
                <div class="hero-content">
                    <div class="hero-label">
                        <span class="dot"></span>
                        <span>เปิดรับสมัคร ปีการศึกษา 2568</span>
                    </div>
                    <h1>
                        สร้างอนาคต<br>
                        ด้วย<span class="highlight">เทคโนโลยี</span>
                    </h1>
                    <p>สถาบันการศึกษาชั้นนำด้านเทคโนโลยีดิจิทัล พร้อมหลักสูตรที่ทันสมัย อาจารย์ผู้เชี่ยวชาญ และโอกาสในการพัฒนาทักษะที่จำเป็นสำหรับยุคดิจิทัล</p>
                    <div class="hero-buttons">
                        <a href="#admission" class="btn btn-primary">
                            สมัครเรียนตอนนี้
                            <span>→</span>
                        </a>
                        <a href="#about" class="btn btn-secondary">
                            ดูข้อมูลเพิ่มเติม
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Welcome Section -->
        <section class="welcome-section" id="welcome">
            <div class="container">
                <div class="section-header">
                    <span class="section-tag">เกี่ยวกับเรา</span>
                    <h2>ผู้นำด้านการศึกษาเทคโนโลยี</h2>
                    <p>วิทยาลัยเทคโนโลยีดิจิทัลคือสถาบันการศึกษาที่มุ่งมั่นพัฒนาบุคลากรด้านเทคโนโลยีให้มีความรู้ ทักษะ และความเชี่ยวชาญที่ตอบโจทย์ความต้องการของอุตสาหกรรมในยุคดิจิทัล</p>
                </div>

                <div class="stats-wrapper">
                    <div class="stat-box">
                        <div class="stat-value">20+</div>
                        <div class="stat-description">ปีประสบการณ์</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-value">5,000+</div>
                        <div class="stat-description">นักศึกษา</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-value">95%</div>
                        <div class="stat-description">อัตราการมีงานทำ</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-value">100+</div>
                        <div class="stat-description">บริษัทพันธมิตร</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Features Section -->
        <section class="features-section" id="features">
            <div class="container">
                <div class="section-header">
                    <span class="section-tag">จุดเด่น</span>
                    <h2>ทำไมต้องเลือกเรียนกับเรา</h2>
                    <p>สิ่งที่ทำให้วิทยาลัยของเราแตกต่างและเป็นทางเลือกอันดับหนึ่งของนักเรียน</p>
                </div>

                <div class="features-grid">
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">🎓</div>
                        <h3>หลักสูตรทันสมัย</h3>
                        <p>หลักสูตรที่ออกแบบร่วมกับผู้เชี่ยวชาญจากอุตสาหกรรม อัปเดตให้ทันกับเทคโนโลยีล่าสุดอยู่เสมอ</p>
                    </div>
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">👨‍💼</div>
                        <h3>อาจารย์ผู้เชี่ยวชาญ</h3>
                        <p>ทีมอาจารย์ที่มีประสบการณ์จริงในสายงาน พร้อมถ่ายทอดความรู้และประสบการณ์</p>
                    </div>
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">🏢</div>
                        <h3>ฝึกงานกับบริษัทชั้นนำ</h3>
                        <p>โอกาสฝึกงานกับบริษัทเทคโนโลยีชั้นนำกว่า 100 บริษัททั่วประเทศ</p>
                    </div>
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">💡</div>
                        <h3>Innovation Lab</h3>
                        <p>ห้องปฏิบัติการที่ทันสมัย พร้อมอุปกรณ์และเครื่องมือสำหรับการเรียนรู้และพัฒนาโปรเจกต์</p>
                    </div>
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">🌐</div>
                        <h3>เครือข่ายสากล</h3>
                        <p>ความร่วมมือกับสถาบันการศึกษาและบริษัทเทคโนโลยีชั้นนำทั่วโลก</p>
                    </div>
                    <div class="feature-item">
                        <div class="feature-icon-wrapper">📜</div>
                        <h3>ใบรับรองสากล</h3>
                        <p>ได้รับการรับรองจากองค์กรระดับสากล พร้อมเส้นทางสู่การทำงานทั่วโลก</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- News Section -->
        <section class="news-section" id="news">
            <div class="container">
                <div class="section-header">
                    <span class="section-tag">ข่าวสาร</span>
                    <h2>ข่าวและกิจกรรมล่าสุด</h2>
                    <p>อัพเดทข่าวสาร กิจกรรม และความเคลื่อนไหวต่างๆ จากวิทยาลัย</p>
                </div>

                <div class="news-grid">
                    <div class="news-item">
                        <div class="news-thumbnail">
                            <span>🏆</span>
                        </div>
                        <div class="news-content">
                            <div class="news-meta">
                                <span class="news-badge">รางวัล</span>
                                <span class="news-date">10 ก.พ. 2568</span>
                            </div>
                            <h3>นักศึกษาคว้ารางวัลแฮกกาธอนระดับชาติ</h3>
                            <p>ทีมนักศึกษาจากวิทยาลัยได้รับรางวัลชนะเลิศในงาน Thailand Digital Hackathon 2025 ด้วยโปรเจกต์ AI for Healthcare</p>
                            <a href="#" class="read-link">
                                อ่านต่อ
                                <span>→</span>
                            </a>
                        </div>
                    </div>

                    <div class="news-item">
                        <div class="news-thumbnail">
                            <span>📚</span>
                        </div>
                        <div class="news-content">
                            <div class="news-meta">
                                <span class="news-badge">หลักสูตรใหม่</span>
                                <span class="news-date">5 ก.พ. 2568</span>
                            </div>
                            <h3>เปิดหลักสูตร AI & Machine Learning</h3>
                            <p>วิทยาลัยเปิดหลักสูตรใหม่ด้าน Artificial Intelligence และ Machine Learning พร้อมอาจารย์ผู้เชี่ยวชาญจากต่างประเทศ</p>
                            <a href="#" class="read-link">
                                อ่านต่อ
                                <span>→</span>
                            </a>
                        </div>
                    </div>

                    <div class="news-item">
                        <div class="news-thumbnail">
                            <span>🤝</span>
                        </div>
                        <div class="news-content">
                            <div class="news-meta">
                                <span class="news-badge">ความร่วมมือ</span>
                                <span class="news-date">1 ก.พ. 2568</span>
                            </div>
                            <h3>MOU กับบริษัทเทคโนโลยีชั้นนำ</h3>
                            <p>ลงนามบันทึกความร่วมมือกับบริษัทเทคโนโลยีชั้นนำ 5 บริษัท เพื่อเปิดโอกาสฝึกงานและทำงานให้กับนักศึกษา</p>
                            <a href="#" class="read-link">
                                อ่านต่อ
                                <span>→</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Admission Section -->
        <section class="features-section" id="admission" style="padding: 120px 0; background: linear-gradient(135deg, var(--primary-blue), var(--light-blue));">
            <div class="container">
                <div class="section-header">
                    <span class="section-tag" style="color: white;">การรับสมัคร</span>
                    <h2 style="color: white;">เปิดรับสมัครนักศึกษาใหม่</h2>
                    <p style="color: rgba(255, 255, 255, 0.9);">เริ่มต้นการเดินทางสู่อนาคตด้านเทคโนโลยีดิจิทัลกับเรา</p>
                </div>

                <div style="max-width: 900px; margin: 60px auto 0; background: white; padding: 60px; border-radius: 24px; box-shadow: 0 30px 80px rgba(0, 0, 0, 0.15);">
                    <h3 style="font-family: 'Kanit', sans-serif; font-size: 2rem; color: var(--dark); margin-bottom: 30px; text-align: center;">คุณสมบัติผู้สมัคร</h3>
                    
                    <div style="display: grid; gap: 25px; margin-bottom: 40px;">
                        <div style="display: flex; gap: 20px; align-items: start;">
                            <div style="width: 50px; height: 50px; background: var(--sky-blue); border-radius: 12px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: 1.5rem;">✓</div>
                            <div>
                                <h4 style="font-size: 1.2rem; color: var(--dark); margin-bottom: 8px;">สำเร็จการศึกษาระดับมัธยมศึกษาตอนปลาย</h4>
                                <p style="color: var(--text-gray); line-height: 1.7;">หรือเทียบเท่า (ม.6, ปวช.) ทุกสาขาวิชา</p>
                            </div>
                        </div>

                        <div style="display: flex; gap: 20px; align-items: start;">
                            <div style="width: 50px; height: 50px; background: var(--sky-blue); border-radius: 12px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: 1.5rem;">✓</div>
                            <div>
                                <h4 style="font-size: 1.2rem; color: var(--dark); margin-bottom: 8px;">มีความสนใจด้านเทคโนโลยี</h4>
                                <p style="color: var(--text-gray); line-height: 1.7;">ไม่จำเป็นต้องมีพื้นฐานเขียนโปรแกรม</p>
                            </div>
                        </div>

                        <div style="display: flex; gap: 20px; align-items: start;">
                            <div style="width: 50px; height: 50px; background: var(--sky-blue); border-radius: 12px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: 1.5rem;">✓</div>
                            <div>
                                <h4 style="font-size: 1.2rem; color: var(--dark); margin-bottom: 8px;">GPAX ไม่ต่ำกว่า 2.00</h4>
                                <p style="color: var(--text-gray); line-height: 1.7;">หรือผ่านการสอบคัดเลือก</p>
                            </div>
                        </div>
                    </div>

                    <div style="text-align: center; padding-top: 30px; border-top: 2px solid var(--light-gray);">
                        <p style="color: var(--text-gray); margin-bottom: 25px; font-size: 1.1rem;">📅 รับสมัคร: 1 มกราคม - 31 มีนาคม 2568</p>
                        <a href="#" class="btn btn-primary" style="display: inline-flex;">
                            สมัครออนไลน์ตอนนี้
                            <span>→</span>
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ========== FOOTER ========== -->
    <footer id="footer">
        <div class="container">
            <div class="footer-main">
                <div class="footer-brand">
                    <h3>วิทยาลัยเทคโนโลยีดิจิทัล</h3>
                    <p>สถาบันการศึกษาชั้นนำด้านเทคโนโลยีดิจิทัล มุ่งมั่นพัฒนาบุคลากรที่มีคุณภาพ พร้อมรับมือกับการเปลี่ยนแปลงในยุคดิจิทัล</p>
                    <div class="footer-socials">
                        <a href="#">f</a>
                        <a href="#">📷</a>
                        <a href="#">🐦</a>
                        <a href="#">▶</a>
                        <a href="#">in</a>
                    </div>
                </div>

                <div class="footer-column">
                    <h4>เมนูหลัก</h4>
                    <ul>
                        <li><a href="#about">เกี่ยวกับเรา</a></li>
                        <li><a href="#courses">หลักสูตร</a></li>
                        <li><a href="#admission">รับสมัคร</a></li>
                        <li><a href="#faculty">คณาจารย์</a></li>
                        <li><a href="#alumni">ศิษย์เก่า</a></li>
                    </ul>
                </div>

                <div class="footer-column">
                    <h4>บริการ</h4>
                    <ul>
                        <li><a href="#portal">ระบบสารสนเทศ</a></li>
                        <li><a href="#library">ห้องสมุด</a></li>
                        <li><a href="#elearning">E-Learning</a></li>
                        <li><a href="#career">ศูนย์อาชีพ</a></li>
                        <li><a href="#support">ฝ่ายสนับสนุน</a></li>
                    </ul>
                </div>

                <div class="footer-column">
                    <h4>ติดต่อเรา</h4>
                    <ul>
                        <li><a href="#">📍 123 ถนนเทคโนโลยี<br>แขวงดิจิทัล เขตนวัตกรรม<br>กรุงเทพฯ 10250</a></li>
                        <li><a href="tel:0212345678">📞 02-123-45678</a></li>
                        <li><a href="mailto:info@digitaltech.ac.th">✉️ info@digitaltech.ac.th</a></li>
                        <li><a href="#">🕐 จันทร์-ศุกร์: 08:00-17:00 น.</a></li>
                    </ul>
                </div>
            </div>

            <div class="footer-bottom">
                <p>&copy; 2568 วิทยาลัยเทคโนโลยีดิจิทัล | Digital Technology College | All Rights Reserved</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    const headerOffset = 160;
                    const elementPosition = target.getBoundingClientRect().top;
                    const offsetPosition = elementPosition + window.pageYOffset - headerOffset;

                    window.scrollTo({
                        top: offsetPosition,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Header scroll effect
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 50) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });

        // Active menu on scroll
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section[id]');
            const navLinks = document.querySelectorAll('nav ul li');
            
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (window.pageYOffset >= (sectionTop - 200)) {
                    current = section.getAttribute('id');
                }
            });

            navLinks.forEach(li => {
                li.classList.remove('active');
                const link = li.querySelector('a');
                if (link.getAttribute('href') === `#${current}`) {
                    li.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
