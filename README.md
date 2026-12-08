<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Z H Store | هدايا فاخرة حسب الطلب</title>
    <!-- خطوط عصرية جداً -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --black: #0a0a0a;
            --dark-gray: #1a1a1a;
            --pink: #d46a8e; /* درجة زهر فخمة */
            --light-pink: #fce8ee;
            --white: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--white);
            color: var(--black);
            overflow-x: hidden;
        }

        /* شريط علوي فخم */
        .navbar {
            background-color: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            border-bottom: 1px solid rgba(212, 106, 142, 0.3);
        }

        .navbar h1 {
            color: var(--white);
            font-size: 1.5rem;
            letter-spacing: 2px;
        }

        .navbar h1 span {
            color: var(--pink);
        }

        /* القسم الرئيسي (الواجهة) */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(135deg, #fdfbfb 0%, #f7e6eb 100%);
            padding: 0 20px;
            position: relative;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50px;
            right: -50px;
            width: 300px;
            height: 300px;
            background: var(--pink);
            border-radius: 50%;
            filter: blur(150px);
            opacity: 0.3;
            z-index: 0;
        }

        .hero h2 {
            font-size: 3rem;
            font-weight: 900;
            margin-bottom: 20px;
            line-height: 1.2;
            z-index: 1;
            animation: fadeInDown 1s ease;
        }

        .hero h2 span {
            color: var(--pink);
        }

        .hero p {
            font-size: 1.3rem;
            color: #444;
            max-width: 700px;
            margin-bottom: 40px;
            z-index: 1;
            animation: fadeInUp 1s ease 0.3s both;
        }

        /* زر الواتساب الفخم */
        .btn-main {
            background-color: var(--black);
            color: var(--white);
            padding: 18px 45px;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: 700;
            border-radius: 50px;
            transition: all 0.4s ease;
            z-index: 1;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
            animation: fadeInUp 1s ease 0.6s both;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }

        .btn-main:hover {
            background-color: var(--pink);
            color: var(--black);
            transform: translateY(-5px);
            box-shadow: 0 15px 25px rgba(212, 106, 142, 0.4);
        }

        /* قسم الخدمات */
        .services {
            padding: 100px 5%;
            background-color: var(--white);
            text-align: center;
        }

        .section-title {
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 60px;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            width: 60px;
            height: 4px;
            background-color: var(--pink);
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 2px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .card {
            background: var(--white);
            border-radius: 20px;
            padding: 40px 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            transition: all 0.4s ease;
            border: 1px solid #f0f0f0;
            position: relative;
            overflow: hidden;
            text-align: right;
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 5px;
            height: 100%;
            background-color: var(--pink);
            transition: width 0.4s ease;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(212, 106, 142, 0.15);
        }

        .card:hover::before {
            width: 100%;
            opacity: 0.05;
        }

        .card h3 {
            font-size: 1.5rem;
            margin-bottom: 25px;
            color: var(--black);
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid #eee;
            padding-bottom: 15px;
        }

        .card ul {
            list-style: none;
        }

        .card ul li {
            margin-bottom: 15px;
            color: #555;
            font-size: 1.1rem;
            display: flex;
            align-items: start;
            gap: 10px;
        }

        .card ul li::before {
            content: '✦';
            color: var(--pink);
            font-weight: bold;
        }

        /* قسم التواصل */
        .contact {
            background-color: var(--black);
            color: var(--white);
            padding: 100px 20px;
            text-align: center;
            position: relative;
        }

        .contact h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .contact h2 span {
            color: var(--pink);
        }

        .contact p {
            font-size: 1.2rem;
            color: #bbb;
            margin-bottom: 40px;
        }

        .phone-box {
            background: rgba(255,255,255,0.05);
            padding: 20px 40px;
            border-radius: 15px;
            display: inline-block;
            margin-bottom: 30px;
            border: 1px solid rgba(212, 106, 142, 0.3);
        }

        .phone-number {
            font-size: 2rem;
            font-weight: 700;
            color: var(--pink);
            direction: ltr;
            display: block;
        }

        /* التذييل */
        footer {
            background-color: #050505;
            color: #666;
            text-align: center;
            padding: 30px;
            font-size: 0.9rem;
            border-top: 1px solid #111;
        }

        /* حركات (Animations) */
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* تجاوب الهواتف */
        @media (max-width: 768px) {
            .hero h2 { font-size: 2rem; }
            .hero p { font-size: 1.1rem; }
            .section-title { font-size: 2rem; }
            .card { padding: 30px 20px; }
        }
    </style>
</head>
<body>

    <!-- شريط التنقل -->
    <nav class="navbar">
        <h1>Z H <span>STORE</span></h1>
    </nav>

    <!-- الواجهة الرئيسية -->
    <section class="hero">
        <h2>هدايا <span>فاخرة</span> حسب الطلب</h2>
        <p>🎁 بدك هدية مميّزة، شخصية، وما بتنتسى؟ معنا فيك تحوّل أي صورة، اسم أو عبارة لقطعة مميّزة معمولة خصيصاً إلك.</p>
        <a href="https://wa.me/96176034514" class="btn-main" target="_blank">
            <span>📩</span> اطلب هديتك الآن
        </a>
    </section>

    <!-- قسم الخدمات -->
    <section class="services">
        <h2 class="section-title">شو منقدّم؟</h2>
        
        <div class="grid">
            <!-- الكنزات -->
            <div class="card">
                <h3>👕 كنزات وملابس</h3>
                <ul>
                    <li>كنزات كوبل (Couple) مع صوركم</li>
                    <li>طباعة أي صورة أو لوغو</li>
                    <li>رجالي ونسواني (قماش مصوفي)</li>
                    <li>لوغوهات المدارس والمؤسسات</li>
                </ul>
            </div>

            <!-- الحفر -->
            <div class="card">
                <h3>🔥 حفر وستانلس</h3>
                <ul>
                    <li>قدّاحات، مسابح، وعلب دخان</li>
                    <li>بلاكات، سناسل، ستانلس ستيل</li>
                    <li>حفر أسماء على الجزادين</li>
                    <li>لوغو على شنط الأرغيلة</li>
                </ul>
            </div>

            <!-- طباعة الصور -->
            <div class="card">
                <h3>📸 طباعة الصور</h3>
                <ul>
                    <li>سناسل عليها صور تذكارية</li>
                    <li>كفرات تلفون بصوركم</li>
                    <li>ماغات وصخور مخصصة</li>
                    <li>صور مع برواز مراية</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- قسم التواصل -->
    <section class="contact">
        <h2>فكرتك منك، <span>وشغلنا علينا</span>!</h2>
        <p>🚚 توصيل دليفري لكل لبنان 🇱🇧</p>
        
        <div class="phone-box">
            <span class="phone-number">+961 76 034 514</span>
        </div>
        <br>
        <a href="https://wa.me/96176034514" class="btn-main" target="_blank">
            تواصل معنا عبر واتساب
        </a>
    </section>

    <!-- التذييل -->
    <footer>
        <p>© 2024 Z H STORE. All rights reserved.</p>
    </footer>

</body>
</html>
