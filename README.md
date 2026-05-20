<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Balu Portfolio | Kunchala Balakrishna</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Share+Tech+Mono&family=Rajdhani:wght@400;600&display=swap" rel="stylesheet">
    
    <script src="https://cdn.jsdelivr.net/particles.js/2.0.0/particles.min.js"></script>

    <style>
        :root {
            --cyan-glow: 0 0 10px rgba(0, 255, 255, 0.7), 0 0 20px rgba(0, 255, 255, 0.5);
            --magenta-glow: 0 0 10px rgba(255, 0, 255, 0.7), 0 0 20px rgba(255, 0, 255, 0.5);
            --bg-color: #02020a;
            --text-primary: #e0e0ff;
            --font-main: 'Orbitron', sans-serif;
            --font-mono: 'Share Tech Mono', monospace;
            --transition-smooth: cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: var(--font-main);
            scroll-behavior: smooth;
        }

        body {
            background: var(--bg-color);
            color: var(--text-primary);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* --- DYNAMIC NEON SPACE & HUD LAYERS --- */
        #particles-js {
            position: fixed;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
        }

        .cyber-atmosphere {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: 
                radial-gradient(circle at 80% 20%, rgba(255, 0, 255, 0.15) 0%, transparent 40%),
                radial-gradient(circle at 20% 60%, rgba(0, 255, 255, 0.12) 0%, transparent 50%),
                radial-gradient(circle at 50% 30%, rgba(138, 43, 226, 0.1) 0%, transparent 60%),
                linear-gradient(to bottom, #020206, #05051a);
            z-index: -7;
        }

        .cyber-moon {
            position: fixed;
            top: 12%;
            right: 15%;
            width: 150px;
            height: 150px;
            background: radial-gradient(circle at 30% 30%, #ffffff 20%, #e0ffff 50%, rgba(0, 255, 255, 0.4) 70%, transparent 100%);
            border-radius: 50%;
            box-shadow: 
                0 0 40px rgba(0, 255, 255, 0.5), 
                0 0 70px rgba(255, 0, 255, 0.4),
                0 0 120px rgba(0, 255, 255, 0.2);
            z-index: -6;
            opacity: 0.9;
            animation: moon-prism 10s ease-in-out infinite alternate;
        }

        @keyframes moon-prism {
            0% { transform: scale(1); filter: hue-rotate(0deg); }
            100% { transform: scale(1.03); filter: hue-rotate(45deg); }
        }

        .cyber-rocket {
            position: fixed;
            bottom: -150px;
            width: 4px;
            height: 80px;
            z-index: -4;
            opacity: 0.8;
        }
        
        .rocket-1 {
            left: 15%;
            background: linear-gradient(to top, transparent, #ff3300, #ffaa00, #ffffff);
            box-shadow: 0 0 20px #ff5500, 0 0 40px #ffaa00;
            animation: launch-rocket 7s cubic-bezier(0.4, 0, 1, 1) infinite;
            animation-delay: 1s;
        }

        .rocket-2 {
            right: 25%;
            background: linear-gradient(to top, transparent, #ff00ff, #00ffff, #ffffff);
            box-shadow: 0 0 20px #ff00ff, 0 0 40px #00ffff;
            animation: launch-rocket 9s cubic-bezier(0.4, 0, 1, 1) infinite;
            animation-delay: 4s;
        }

        @keyframes launch-rocket {
            0% { transform: translateY(0) translateX(0) rotate(25deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-120vh) translateX(300px) rotate(25deg); opacity: 0; }
        }

        .cyber-plane {
            position: fixed;
            left: -200px;
            width: 40px;
            height: 2px;
            z-index: -3;
            opacity: 0.7;
        }

        .plane-1 {
            top: 25%;
            background: #00ffff;
            box-shadow: -50px 0 15px 2px rgba(0, 255, 255, 0.6), -120px 0 30px 4px rgba(0, 255, 255, 0.3);
            animation: fly-plane-right 12s linear infinite;
            animation-delay: 0s;
        }

        .plane-2 {
            top: 45%;
            background: #ff00ff;
            box-shadow: -50px 0 15px 2px rgba(255, 0, 255, 0.6), -120px 0 30px 4px rgba(255, 0, 255, 0.3);
            animation: fly-plane-right 15s linear infinite;
            animation-delay: 6s;
        }

        @keyframes fly-plane-right {
            0% { transform: translateX(0) scaleY(1); }
            50% { transform: translateX(60vw) translateY(20px); }
            100% { transform: translateX(125vw); }
        }

        .cyber-skyline {
            position: fixed;
            bottom: 0; left: 0; width: 100%; height: 38vh;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 400" preserveAspectRatio="none"><path d="M0,400 L0,220 L40,220 L40,180 L90,180 L90,250 L150,250 L150,140 L210,140 L210,280 L280,280 L280,110 L320,110 L320,80 L340,80 L340,110 L390,110 L390,230 L460,230 L460,160 L520,160 L520,290 L600,290 L600,100 L650,100 L650,50 L665,50 L665,100 L720,100 L720,220 L800,220 L800,150 L870,150 L870,270 L950,270 L950,120 L1020,120 L1020,240 L1100,240 L1100,170 L1200,170 L1200,400 Z" fill="%23050515"/><rect x="160" y="160" width="12" height="25" fill="%2300ffff" opacity="0.6"/><rect x="300" y="130" width="10" height="40" fill="%23ff00ff" opacity="0.5"/><rect x="615" y="120" width="18" height="50" fill="%2300ffff" opacity="0.6"/><rect x="820" y="170" width="12" height="30" fill="%23ffff00" opacity="0.5"/><rect x="980" y="140" width="14" height="40" fill="%23ff00ff" opacity="0.6"/></svg>');
            background-size: 100% 100%;
            z-index: -5;
            opacity: 0.75;
        }

        .cyber-trees {
            position: fixed;
            bottom: -5px; left: 0; width: 100%; height: 13vh;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0,120 Q15,85 30,120 Q50,70 70,120 Q95,80 120,120 Q140,90 160,120 Q195,60 230,120 Q260,75 290,120 Q325,65 360,120 Q390,85 420,120 Q455,70 490,120 Q520,80 550,120 Q585,55 620,120 Q650,80 680,120 Q715,65 750,120 Q780,85 810,120 Q845,70 880,120 Q910,80 940,120 Q975,60 1010,120 Q1040,80 1070,120 Q1110,65 1150,120 Q1175,85 1200,120 Z" fill="%23010107"/><path d="M0,120 Q25,95 50,120 Q100,85 140,120 Q180,100 220,120 Q280,90 330,120 Q380,95 420,120 Q480,85 530,120 Q590,100 640,120 Q700,90 760,120 Z" fill="%23030310" opacity="0.8"/></svg>');
            background-size: 100% 100%;
            z-index: -3;
            filter: drop-shadow(0 -4px 12px rgba(0, 255, 255, 0.35)) drop-shadow(0 -6px 20px rgba(255, 0, 255, 0.2));
        }

        .cyber-fog {
            position: fixed;
            bottom: 0; left: 0; width: 100%; height: 20vh;
            background: linear-gradient(to top, rgba(2,2,10,0.95), transparent);
            z-index: -2;
            pointer-events: none;
        }

        body::before {
            content: "";
            position: fixed;
            top: -50%; left: 0; width: 100%; height: 200%;
            background: 
                linear-gradient(rgba(0, 255, 255, 0.02) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 255, 0.02) 1px, transparent 1px);
            background-size: 65px 65px;
            transform: perspective(1000px) rotateX(68deg);
            z-index: -1;
            animation: grid-scroll 35s linear infinite;
        }

        @keyframes grid-scroll {
            100% { transform: perspective(1000px) rotateX(68deg) translateY(65px); }
        }

        /* --- NAVIGATION --- */
        .sidebar {
            position: fixed;
            width: 260px;
            height: 100vh;
            background: rgba(2, 4, 18, 0.82);
            backdrop-filter: blur(25px) saturate(190%);
            padding: 40px 25px;
            border-right: 2px solid rgba(0, 255, 255, 0.25);
            box-shadow: 10px 0 40px rgba(0, 255, 255, 0.05);
            z-index: 100;
            transition: transform var(--transition-smooth);
        }

        .logo-container { text-align: center; margin-bottom: 50px; }
        .logo { font-size: 38px; color: #fff; text-shadow: var(--cyan-glow); letter-spacing: 4px; }
        
        .status-indicator {
            font-family: var(--font-mono); font-size: 11px; color: #39ff14;
            letter-spacing: 1px; text-shadow: 0 0 5px #39ff14;
        }
        .status-indicator::before {
            content: ''; display: inline-block; width: 8px; height: 8px;
            background: #39ff14; border-radius: 50%; margin-right: 8px;
            animation: status-pulse 1.5s infinite;
        }
        @keyframes status-pulse {
            0% { box-shadow: 0 0 0 0 rgba(57, 255, 20, 0.8); }
            70% { box-shadow: 0 0 0 10px rgba(57, 255, 20, 0); }
            100% { box-shadow: 0 0 0 0 rgba(57, 255, 20, 0); }
        }

        .sidebar ul { list-style: none; }
        .sidebar li { margin: 20px 0; perspective: 1000px; }
        .sidebar a {
            color: #a0a5c0; text-decoration: none; font-size: 15px;
            letter-spacing: 2px; font-weight: 600; display: block; padding: 12px 15px;
            transition: all 0.4s var(--transition-smooth);
        }
        .sidebar a:hover { color: #fff; background: rgba(0, 255, 255, 0.08); border-left: 4px solid #00ffff; padding-left: 20px; text-shadow: 0 0 10px #00ffff; }
        .sidebar .insta-nav { color: #ff00ff; border-color: #ff00ff; }
        .sidebar .insta-nav:hover { color: #fff; background: rgba(255, 0, 255, 0.1); border-left: 4px solid #ff00ff; text-shadow: var(--magenta-glow); }

        .main { margin-left: 260px; position: relative; z-index: 2; }

        /* --- HERO SECTION --- */
        .hero {
            min-height: 100vh; display: flex; align-items: center; justify-content: center;
            gap: 70px; padding: 80px; position: relative;
        }

        .hacker-container { position: relative; width: 320px; height: 320px; }
        .hacker-rings { position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 50%; pointer-events: none; }
        .ring { position: absolute; border-radius: 50%; animation: ring-rotate linear infinite; }
        .ring-1 { top: -15px; left: -15px; right: -15px; bottom: -15px; border: 3px solid rgba(0, 255, 255, 0.5); border-top-color: transparent; border-bottom-color: transparent; animation-duration: 6s; }
        .ring-2 { top: -30px; left: -30px; right: -30px; bottom: -30px; border: 1px dashed rgba(255, 0, 255, 0.4); animation-duration: 12s; animation-direction: reverse; }
        @keyframes ring-rotate { 100% { transform: rotate(360deg); } }

        /* FIX: Render direct profile image wrapper securely */
        .hacker {
            width: 100%; height: 100%; border-radius: 50%;
            border: 4px solid #00ffff; box-shadow: 0 0 30px rgba(0, 255, 255, 0.5);
            animation: hacker-float 6s var(--transition-smooth) infinite;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            background: #040814;
        }
        .hacker img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        @keyframes hacker-float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }

        .name-wrapper { position: relative; display: inline-block; }
        .name { font-size: 70px; color: #fff; text-shadow: var(--cyan-glow); line-height: 1.05; margin: 15px 0; }
        .hero-text h3 { font-family: var(--font-mono); color: #ff00ff; font-size: 19px; letter-spacing: 5px; opacity: 0.8; }
        .sub { font-size: 26px; color: #00ffff; background: rgba(0, 255, 255, 0.1); display: inline-block; padding: 7px 18px; border-right: 4px solid #00ffff; font-family: var(--font-mono); }
        .desc { color: #a0a5c0; margin-top: 30px; max-width: 550px; font-size: 16px; font-family: 'Rajdhani', sans-serif; font-weight: 500; }

        .btn {
            display: inline-block; margin-top: 40px; padding: 16px 40px; border: 2px solid #00ffff;
            text-decoration: none; color: #00ffff; font-weight: bold; letter-spacing: 4px; font-size: 14px;
            position: relative; background: transparent; transition: all 0.4s var(--transition-smooth); z-index: 1;
        }
        .btn::before { content: ''; position: absolute; top: 0; left: 0; width: 0; height: 100%; background: #00ffff; transition: width 0.4s var(--transition-smooth); z-index: -1; }
        .btn:hover { color: #020208; box-shadow: 0 0 40px rgba(0, 255, 255, 0.6); transform: scale(1.05); }
        .btn:hover::before { width: 100%; }

        section { padding: 110px 80px; position: relative; }
        .title { font-size: 40px; color: #fff; text-shadow: var(--cyan-glow); margin-bottom: 50px; letter-spacing: 4px; position: relative; display: inline-block; }
        .title::after { content: ''; position: absolute; bottom: -10px; left: 0; width: 60%; height: 3px; background: linear-gradient(90deg, #00ffff, transparent); }
        
        .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .card { background: rgba(6, 10, 31, 0.75); padding: 35px; border-radius: 16px; border: 1px solid rgba(0, 255, 255, 0.15); backdrop-filter: blur(20px); position: relative; transition: all 0.4s var(--transition-smooth); }
        .card:hover { transform: translateY(-8px); border-color: rgba(0, 255, 255, 0.5); box-shadow: 0 10px 40px rgba(0, 255, 255, 0.15); background: rgba(6, 10, 31, 0.9); }

        .skill-box { margin-bottom: 25px; }
        .skill-info { display: flex; justify-content: space-between; font-family: var(--font-mono); margin-bottom: 10px; }
        .bar-bg { width: 100%; height: 10px; background: rgba(255, 255, 255, 0.1); border-radius: 5px; overflow: hidden; }
        .bar-fill { height: 100%; background: linear-gradient(90deg, #8a2be2, #00ffff); width: 0; transition: width 1.5s var(--transition-smooth); }

        .terminal-contact { font-family: var(--font-mono); background: #040814; border-left: 5px solid #ff00ff; color: #39ff14; padding: 30px; line-height: 2.2; font-size: 15px; box-shadow: inset 0 0 30px rgba(0,0,0,0.8); }
        .terminal-cmd { color: #00ffff; font-weight: bold; }
        .terminal-link { color: #ff00ff; text-decoration: none; font-weight: bold; }
        .cursor { display: inline-block; width: 10px; height: 1.2em; background: #39ff14; margin-left: 5px; animation: cursor-blink 1s steps(2, start) infinite; vertical-align: middle; }
        @keyframes cursor-blink { to { visibility: hidden; } }

        .hud-footer { width: 100%; text-align: right; padding: 20px 40px; font-family: var(--font-mono); font-size: 12px; color: rgba(0, 255, 255, 0.6); border-top: 1px solid rgba(0, 255, 255, 0.1); background: rgba(2,2,8,0.9); }

        @media(max-width:1100px) { .hero { gap: 40px; padding: 60px; } .name { font-size: 55px; } .sidebar { width: 220px; } .main { margin-left: 220px; } .cyber-moon { width: 110px; height: 110px; right: 8px; } }
        @media(max-width:992px) { .sidebar { transform: translateX(-100%); } .main { margin-left: 0; } section { padding: 80px 30px; } }
        @media(max-width:768px) { .hero { flex-direction: column-reverse; text-align: center; padding-top: 120px; } .hacker-container { width: 260px; height: 260px; } .name { font-size: 42px; } .cyber-moon { width: 85px; height: 85px; top: 4%; right: 4%; } }
    </style>
</head>
<body>

    <div class="cyber-atmosphere"></div>
    <div id="particles-js"></div>
    <div class="cyber-moon"></div>
    
    <div class="cyber-rocket rocket-1"></div>
    <div class="cyber-rocket rocket-2"></div>
    
    <div class="cyber-plane plane-1"></div>
    <div class="cyber-plane plane-2"></div>

    <div class="cyber-skyline"></div>
    <div class="cyber-trees"></div>
    <div class="cyber-fog"></div>

    <div class="sidebar">
        <div class="logo-container">
            <h1 class="logo">ROLEX</h1>
            <div class="status-indicator">Portfolio</div>
        </div>
        <ul>
            <li><a href="#about">> <span>ABOUT</span></a></li>
            <li><a href="#education">> <span>EDUCATION</span></a></li>
            <li><a href="#skills">> <span>SKILLS</span></a></li>
            <li><a href="#projects">> <span>PROJECTS</span></a></li>
            <li><a href="#contact">> <span>CONTACT</span></a></li>
            <!-- 1. INSTAGRAM LINK FIXED BELOW -->
            <li><a href="https://instagram.com/k_bala_123" target="_blank" class="insta-nav">> <span>INSTAGRAM</span></a></li>
        </ul>
    </div>

    <div class="main">
        <section class="hero" id="home">
            <div class="hacker-container">
                <div class="hacker-rings">
                    <div class="ring ring-1"></div>
                    <div class="ring ring-2"></div>
                </div>
                <div class="hacker">
                    <!-- 2. PHOTO FIX: PUT YOUR IMAGE NAME INSIDE src="..." BELOW -->
                    <img src="balu-portfolio.jpg.jpeg" alt="Bala Krishna">
                </div>
            </div>

            <div class="hero-text">
                <h3>[ IDENTITY INITIALIZED ]</h3>
                <div class="name-wrapper">
                    <h1 class="name">KUNCHALA<br>BALAKRISHNA</h1>
                </div>
                <br>
                <div class="sub">B.Tech 3rd Year — AI & Data Science</div>
                <p class="desc">
                    Architecting cognitive neural networks, deploying responsive full-stack cyber-systems, and exploring multi-dimensional future computing models at S V College Of Engineering.
                </p>
                <a href="#projects" class="btn">INITIALIZE EXPLORATION</a>
            </div>
        </section>

        <section id="about">
            <h1 class="title">CORE_BIOGRAPHY</h1>
            <div class="card">
                <h2 style="color:#00ffff; margin-bottom:15px; font-family:'Share Tech Mono';">OPERATOR: BALAKRISHNA.K</h2>
                <p style="line-height:2; color:#b0b5d0; font-size: 15px; font-family:'Rajdhani'; font-weight:500;">
                    Currently pursuing a Bachelor of Technology in Artificial Intelligence & Data Science at S V College Of Engineering. 
                    Specializing in Python algorithms, intelligent core applications, full-stack architectures, and high-performance neural networks.
                </p>
            </div>
        </section>

        <section id="education">
            <h1 class="title">EDUCATION_TIMELINE</h1>
            <div class="cards">
                <div class="card">
                    <h2 style="color:#00ffff; font-size: 21px;">B.Tech — AI & DS</h2>
                    <p style="font-family:var(--font-mono); color:#ff00ff; margin: 12px 0; font-weight:600;">S V College Of Engineering, Puttur</p>
                    <p style="color:#a0a5c0; font-family:'Rajdhani'; font-weight:500;">2026 - Present</p>
                </div>
                <div class="card">
                    <h2 style="color:#00ffff; font-size: 21px;">Intermediate</h2>
                    <p style="font-family:var(--font-mono); color:#ff00ff; margin: 12px 0; font-weight:600;">Vagdevi Junior College,Narasaraopeta</p>

                    <p style="color:#a0a5c0; font-family:'Rajdhani'; font-weight:500;">2022 - 2024</p>
                </div>
                <div class="card">
                    <h2 style="color:#00ffff; font-size: 21px;">SSC</h2>
                    <p style="font-family:var(--font-mono); color:#ff00ff; margin: 12px 0; font-weight:600;">Govt High School,Santhamaguluru</p>
                    <p style="color:#a0a5c0; font-family:'Rajdhani'; font-weight:500;">2021 - 2022</p>
                </div>
            </div>
        </section>

        <section id="skills">
            <h1 class="title">TECH_STACK_MATRIX</h1>
            <div class="cards">
                <div class="card">
                    <div class="skill-box">
                        <div class="skill-info"><span>Python (AI Core)</span><span>90%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 90%;"></div></div>
                    </div>
                    <div class="skill-box">
                        <div class="skill-info"><span>Java</span><span>75%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 75%;"></div></div>
                    </div>
                </div>
                <div class="card">
                    <div class="skill-box">
                        <div class="skill-info"><span>AI / ML Frameworks</span><span>85%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 85%;"></div></div>
                    </div>
                    <div class="skill-box">
                        <div class="skill-info"><span>React.js</span><span>70%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 70%;"></div></div>
                    </div>
                </div>
                <div class="card">
                    <div class="skill-box">
                        <div class="skill-info"><span>HTML5 / CSS3 Neon</span><span>95%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 95%;"></div></div>
                    </div>
                    <div class="skill-box">
                        <div class="skill-info"><span>JavaScript (ES6+)</span><span>80%</span></div>
                        <div class="bar-bg"><div class="bar-fill" style="width: 80%;"></div></div>
                    </div>
                </div>
            </div>
        </section>

        <section id="projects">
            <h1 class="title">DEPLOYED_PROJECTS</h1>
            <div class="cards">
                <div class="card">
                    <h3 style="color:#00ffff; margin-bottom:12px;">⚡ Attendance App</h3>
                    <p style="color:#a0a5c0; font-size:14px; margin-bottom:18px; font-family:'Rajdhani'; font-weight:500;">Smart automation system leveraging cloud backend for secure logs.</p>
                    <span style="color:#ff00ff; font-family:var(--font-mono); font-size:12px; font-weight:600;">[ STATUS: ACTIVE ]</span>
                </div>
                <div class="card">
                    <h3 style="color:#00ffff; margin-bottom:12px;">🤖 AI Chatbot</h3>
                    <p style="color:#a0a5c0; font-size:14px; margin-bottom:18px; font-family:'Rajdhani'; font-weight:500;">Natural language processor responding with dynamic matrix algorithms.</p>
                    <span style="color:#ff00ff; font-family:var(--font-mono); font-size:12px; font-weight:600;">[ STATUS: OPTIMIZING ]</span>
                </div>
                <div class="card">
                    <h3 style="color:#00ffff; margin-bottom:12px;">🏛️ College App</h3>
                    <p style="color:#a0a5c0; font-size:14px; margin-bottom:18px; font-family:'Rajdhani'; font-weight:500;">Centralized portal infrastructure for database synchronization at SVCE.</p>
                    <span style="color:#ff00ff; font-family:var(--font-mono); font-size:12px; font-weight:600;">[ STATUS: DEPLOYED ]</span>
                </div>
            </div>
        </section>

        <section id="contact">
            <h1 class="title">ESTABLISH_CONNECTION</h1>
            <div class="terminal-contact">
                <div class="terminal-line"><span class="terminal-cmd">root@balakrishna:~#</span> <span>get --email</span></div>
                <!-- 3. EMAIL EDIT BELOW -->
                <div>>> 📥 balukunchala2005@gmail.com</div>
                <br>
                <div class="terminal-line"><span class="terminal-cmd">root@balakrishna:~#</span> <span>get --phone</span></div>
                <!-- 4. PHONE NUMBER EDIT BELOW -->
                <div>>> 📞 +91 7702150395</div>
                <br>
                <div class="terminal-line"><span class="terminal-cmd">root@balakrishna:~#</span> <span>get --location</span></div>
                <div>>> 📍 Santhamaguluru,Prakasham Dt,Andhra Pradesh, India</div>
                <br>
                <div class="terminal-line"><span class="terminal-cmd">root@balakrishna:~#</span> <span>connect --instagram</span></div>
                <!-- 5. INSTAGRAM USERNAME LINK BELOW -->
                <div>>> 🌐 <a href="https://instagram.com/k_bala_123" target="_blank" class="terminal-link">@lb__balu_075</a></div>
                <br>
                <div class="terminal-line"><span class="terminal-cmd">root@balakrishna:~#</span> <span class="cursor"></span></div>
            </div>
        </section>

        <div class="hud-footer">
            <span>DATA STREAMING...</span> NEURAL NETWORK STATUS: OPTIMAL
        </div>
    </div>

    <script>
        particlesJS("particles-js", {
            "particles": {
                "number": { "value": 85, "density": { "enable": true, "value_area": 1000 } },
                "color": { "value": "#00ffff" },
                "shape": { "type": "circle" },
                "opacity": { "value": 0.4, "random": true, "anim": { "enable": true, "speed": 0.5, "opacity_min": 0.1, "sync": false } },
                "size": { "value": 2, "random": true, "anim": { "enable": true, "speed": 1, "size_min": 0.4, "sync": false } },
                "line_linked": { "enable": true, "distance": 110, "color": "#00ffff", "opacity": 0.05, "width": 1 },
                "move": { "enable": true, "speed": 0.4, "direction": "none", "random": true, "straight": false, "out_mode": "out", "bounce": false }
            },
            "interactivity": {
                "detect_on": "canvas",
                "events": { "onhover": { "enable": true, "mode": "grab" }, "resize": true },
                "modes": { "grab": { "distance": 120, "line_linked": { "opacity": 0.2 } } }
            },
            "retina_detect": true
        });

        window.addEventListener('DOMContentLoaded', () => {
            document.querySelectorAll('.bar-fill').forEach(bar => {
                bar.style.width = bar.parentElement.previousElementSibling.lastElementChild.textContent;
            });
        });
    </script>
</body>
</html>
