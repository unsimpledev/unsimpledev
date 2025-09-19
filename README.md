<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rubén Martínez Elhore - Full Stack Developer & Tech Entrepreneur</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Fira Code', 'Courier New', monospace;
            background: #0a0a0a;
            color: #00ff88;
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Terminal-like styling */
        .terminal {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            position: relative;
            overflow: hidden;
        }

        .terminal::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 80%, rgba(120, 119, 198, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(255, 119, 198, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(120, 219, 255, 0.2) 0%, transparent 50%);
            pointer-events: none;
        }

        /* Header Section */
        .header {
            text-align: center;
            padding: 80px 0;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            position: relative;
        }

        .terminal-prompt {
            font-family: 'Fira Code', monospace;
            font-size: 1.2rem;
            color: #ff6b9d;
            margin-bottom: 20px;
            text-align: left;
            max-width: 800px;
            margin: 0 auto 20px auto;
        }

        .typing-effect {
            overflow: hidden;
            border-right: 3px solid #00ff88;
            animation: typing 4s steps(40, end), blink-caret 0.75s step-end infinite;
        }

        @keyframes typing {
            from { width: 0; }
            to { width: 100%; }
        }

        @keyframes blink-caret {
            from, to { border-color: transparent; }
            50% { border-color: #00ff88; }
        }

        .header h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            background: linear-gradient(45deg, #00ff88, #00d4ff, #ff6b9d);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: glow 3s ease-in-out infinite;
            font-family: 'Fira Code', monospace;
        }

        @keyframes glow {
            0%, 100% { filter: brightness(1) drop-shadow(0 0 10px rgba(0, 255, 136, 0.5)); }
            50% { filter: brightness(1.2) drop-shadow(0 0 20px rgba(0, 255, 136, 0.8)); }
        }

        .subtitle {
            font-size: 1.4rem;
            margin-bottom: 10px;
            color: #00d4ff;
            font-weight: bold;
        }

        .tagline {
            font-size: 1.1rem;
            margin-bottom: 30px;
            color: #ff6b9d;
            font-style: italic;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .social-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 12px 24px;
            background: rgba(0, 255, 136, 0.1);
            border: 2px solid rgba(0, 255, 136, 0.3);
            border-radius: 8px;
            color: #00ff88;
            text-decoration: none;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            font-family: 'Fira Code', monospace;
        }

        .social-btn:hover {
            background: rgba(0, 255, 136, 0.2);
            border-color: #00ff88;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 255, 136, 0.3);
        }

        /* Section Styling */
        .section {
            padding: 80px 0;
            position: relative;
        }

        .section-title {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 50px;
            color: #00d4ff;
            font-family: 'Fira Code', monospace;
            position: relative;
        }

        .section-title::before {
            content: '// ';
            color: #666;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background: linear-gradient(45deg, #00ff88, #00d4ff);
            border-radius: 2px;
        }

        /* About Section */
        .about {
            background: rgba(0, 0, 0, 0.5);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 40px;
            align-items: center;
        }

        .code-block {
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid #333;
            border-radius: 8px;
            padding: 20px;
            font-family: 'Fira Code', monospace;
            font-size: 0.9rem;
            line-height: 1.5;
            overflow-x: auto;
            position: relative;
        }

        .code-block::before {
            content: attr(data-lang);
            position: absolute;
            top: -12px;
            right: 10px;
            background: #00ff88;
            color: #000;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.7rem;
            font-weight: bold;
        }

        .keyword { color: #ff6b9d; }
        .string { color: #00d4ff; }
        .comment { color: #666; }
        .function { color: #00ff88; }
        .variable { color: #ffeb3b; }

        /* Tech Stack Section */
        .tech-stack {
            background: rgba(16, 33, 62, 0.3);
        }

        .tech-categories {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .tech-category {
            background: rgba(0, 0, 0, 0.6);
            border: 1px solid rgba(0, 255, 136, 0.3);
            border-radius: 12px;
            padding: 30px;
            transition: all 0.3s ease;
        }

        .tech-category:hover {
            transform: translateY(-10px);
            border-color: #00ff88;
            box-shadow: 0 20px 40px rgba(0, 255, 136, 0.2);
        }

        .category-title {
            font-size: 1.4rem;
            color: #00d4ff;
            margin-bottom: 20px;
            font-family: 'Fira Code', monospace;
        }

        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
        }

        .tech-item {
            background: rgba(0, 255, 136, 0.1);
            border: 1px solid rgba(0, 255, 136, 0.2);
            border-radius: 8px;
            padding: 15px 10px;
            text-align: center;
            transition: all 0.3s ease;
            font-family: 'Fira Code', monospace;
        }

        .tech-item:hover {
            background: rgba(0, 255, 136, 0.2);
            border-color: #00ff88;
            transform: scale(1.05);
        }

        .tech-icon {
            font-size: 2rem;
            margin-bottom: 8px;
            display: block;
        }

        .tech-name {
            font-size: 0.9rem;
            color: #00ff88;
            font-weight: bold;
        }

        /* Projects Section */
        .projects {
            background: rgba(0, 0, 0, 0.3);
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .project-card {
            background: rgba(0, 0, 0, 0.7);
            border: 1px solid rgba(0, 212, 255, 0.3);
            border-radius: 12px;
            padding: 30px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .project-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #00ff88, #00d4ff, #ff6b9d);
        }

        .project-card:hover {
            transform: translateY(-10px);
            border-color: #00d4ff;
            box-shadow: 0 20px 40px rgba(0, 212, 255, 0.2);
        }

        .project-title {
            font-size: 1.5rem;
            color: #00d4ff;
            margin-bottom: 15px;
            font-family: 'Fira Code', monospace;
        }

        .project-description {
            margin-bottom: 20px;
            color: #ccc;
            line-height: 1.6;
        }

        .project-tech {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 20px;
        }

        .tech-tag {
            background: rgba(255, 107, 157, 0.2);
            color: #ff6b9d;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-family: 'Fira Code', monospace;
        }

        .project-links {
            display: flex;
            gap: 15px;
        }

        .project-link {
            padding: 10px 20px;
            background: rgba(0, 255, 136, 0.1);
            border: 1px solid rgba(0, 255, 136, 0.3);
            border-radius: 6px;
            color: #00ff88;
            text-decoration: none;
            font-family: 'Fira Code', monospace;
            transition: all 0.3s ease;
        }

        .project-link:hover {
            background: rgba(0, 255, 136, 0.2);
            border-color: #00ff88;
        }

        /* Stats Section */
        .stats {
            background: rgba(26, 26, 46, 0.8);
            text-align: center;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .stat-item {
            background: rgba(0, 0, 0, 0.6);
            border: 1px solid rgba(255, 107, 157, 0.3);
            border-radius: 12px;
            padding: 40px 20px;
            transition: all 0.3s ease;
        }

        .stat-item:hover {
            border-color: #ff6b9d;
            transform: scale(1.05);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            color: #ff6b9d;
            margin-bottom: 10px;
            font-family: 'Fira Code', monospace;
        }

        .stat-label {
            font-size: 1.1rem;
            color: #00d4ff;
        }

        /* Contact Section */
        .contact {
            background: rgba(0, 0, 0, 0.8);
            text-align: center;
        }

        .contact-info {
            font-size: 1.2rem;
            margin-top: 30px;
        }

        .email-link {
            color: #00ff88;
            text-decoration: none;
            font-weight: bold;
            font-family: 'Fira Code', monospace;
        }

        .email-link:hover {
            text-decoration: underline;
            text-shadow: 0 0 10px rgba(0, 255, 136, 0.5);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2.5rem;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .tech-categories {
                grid-template-columns: 1fr;
            }

            .projects-grid {
                grid-template-columns: 1fr;
            }

            .social-links {
                flex-direction: column;
                align-items: center;
            }
        }

        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease-out forwards;
        }

        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .fade-in:nth-child(1) { animation-delay: 0.1s; }
        .fade-in:nth-child(2) { animation-delay: 0.2s; }
        .fade-in:nth-child(3) { animation-delay: 0.3s; }
        .fade-in:nth-child(4) { animation-delay: 0.4s; }

        /* Matrix effect */
        .matrix {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
            opacity: 0.1;
        }
    </style>
</head>
<body class="terminal">
    <canvas class="matrix"></canvas>

    <!-- Header Section -->
    <section class="header">
        <div class="container">
            <div class="terminal-prompt typing-effect">
                ruben@localhost:~$ whoami
            </div>
            <h1>Rubén Martínez Elhore</h1>
            <p class="subtitle">Full Stack Developer & Tech Entrepreneur</p>
            <p class="tagline">Building the future of EdTech, one line of code at a time</p>
            
            <div class="social-links">
                <a href="mailto:ruben.elhore@gmail.com" class="social-btn">
                    📧 ruben.elhore@gmail.com
                </a>
                <a href="https://github.com/rubenelhore" class="social-btn" target="_blank">
                    🐙 GitHub
                </a>
                <a href="https://www.linkedin.com/in/rubenelhore" class="social-btn" target="_blank">
                    💼 LinkedIn
                </a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about section">
        <div class="container">
            <h2 class="section-title fade-in">About Me</h2>
            <div class="about-content">
                <div class="fade-in">
                    <div class="code-block" data-lang="JavaScript">
<span class="keyword">const</span> <span class="variable">developer</span> = {
  <span class="string">name</span>: <span class="string">"Rubén Martínez Elhore"</span>,
  <span class="string">role</span>: <span class="string">"Full Stack Developer & CEO"</span>,
  <span class="string">company</span>: <span class="string">"Simonkey"</span>,
  <span class="string">mission</span>: <span class="string">"Revolutionizing education through technology"</span>,
  <span class="string">experience</span>: <span class="string">"6+ years"</span>,
  <span class="string">passion</span>: [<span class="string">"AI/ML"</span>, <span class="string">"EdTech"</span>, <span class="string">"Fintech"</span>],
  
  <span class="function">getCurrentFocus</span>() {
    <span class="keyword">return</span> [
      <span class="string">"Building AI-powered educational platforms"</span>,
      <span class="string">"Developing scalable fintech solutions"</span>,
      <span class="string">"Leading technical teams"</span>
    ];
  }
};

<span class="comment">// Currently transforming education in Mexico</span>
<span class="variable">developer</span>.<span class="function">startup</span>.<span class="function">launch</span>();
                    </div>
                </div>
                <div class="fade-in">
                    <p>Soy un <strong>Full Stack Developer</strong> y <strong>Tech Entrepreneur</strong> con más de 6 años de experiencia construyendo soluciones tecnológicas innovadoras.</p>
                    <br>
                    <p>Como <strong>Co-Fundador y CEO de Simonkey</strong>, lidero el desarrollo de plataformas educativas que utilizan AI y ML para personalizar el aprendizaje.</p>
                    <br>
                    <p>Mi expertise abarca desde <strong>desarrollo frontend/backend</strong> hasta <strong>ciencia de datos</strong> y <strong>arquitectura de sistemas</strong>, con un enfoque especial en crear productos que generen impacto real.</p>
                    <br>
                    <p><em>"Code is poetry, and every commit tells a story."</em></p>
                </div>
            </div>
        </div>
    </section>

    <!-- Tech Stack Section -->
    <section class="tech-stack section">
        <div class="container">
            <h2 class="section-title fade-in">Tech Stack & Expertise</h2>
            <div class="tech-categories">
                <div class="tech-category fade-in">
                    <h3 class="category-title">Frontend Development</h3>
                    <div class="tech-grid">
                        <div class="tech-item">
                            <span class="tech-icon">⚛️</span>
                            <span class="tech-name">React</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🏗️</span>
                            <span class="tech-name">Vite</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🔷</span>
                            <span class="tech-name">TypeScript</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🎨</span>
                            <span class="tech-name">Tailwind CSS</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🌐</span>
                            <span class="tech-name">HTML5</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🎭</span>
                            <span class="tech-name">CSS3</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🎬</span>
                            <span class="tech-name">Framer Motion</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🔍</span>
                            <span class="tech-name">Lucide React</span>
                        </div>
                    </div>
                </div>

                <div class="tech-category fade-in">
                    <h3 class="category-title">Backend & Database</h3>
                    <div class="tech-grid">
                        <div class="tech-item">
                            <span class="tech-icon">🟢</span>
                            <span class="tech-name">Node.js</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🔥</span>
                            <span class="tech-name">Firebase</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🗄️</span>
                            <span class="tech-name">Firestore</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🐍</span>
                            <span class="tech-name">Python</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🗃️</span>
                            <span class="tech-name">PostgreSQL</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🍃</span>
                            <span class="tech-name">MongoDB</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🚀</span>
                            <span class="tech-name">Express.js</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📊</span>
                            <span class="tech-name">Prisma</span>
                        </div>
                    </div>
                </div>

                <div class="tech-category fade-in">
                    <h3 class="category-title">AI/ML & Data Science</h3>
                    <div class="tech-grid">
                        <div class="tech-item">
                            <span class="tech-icon">🤖</span>
                            <span class="tech-name">Google AI</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🌲</span>
                            <span class="tech-name">Pinecone</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🧠</span>
                            <span class="tech-name">TensorFlow</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🐼</span>
                            <span class="tech-name">Pandas</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📈</span>
                            <span class="tech-name">NumPy</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🔬</span>
                            <span class="tech-name">Scikit-learn</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📊</span>
                            <span class="tech-name">Matplotlib</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📋</span>
                            <span class="tech-name">Jupyter</span>
                        </div>
                    </div>
                </div>

                <div class="tech-category fade-in">
                    <h3 class="category-title">Tools & DevOps</h3>
                    <div class="tech-grid">
                        <div class="tech-item">
                            <span class="tech-icon">🐙</span>
                            <span class="tech-name">Git</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🐳</span>
                            <span class="tech-name">Docker</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">☁️</span>
                            <span class="tech-name">AWS</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">⚡</span>
                            <span class="tech-name">Vercel</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🧪</span>
                            <span class="tech-name">Jest</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🎯</span>
                            <span class="tech-name">ESLint</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">💅</span>
                            <span class="tech-name">Prettier</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📦</span>
                            <span class="tech-name">NPM</span>
                        </div>
                    </div>
                </div>

                <div class="tech-category fade-in">
                    <h3 class="category-title">Libraries & Frameworks</h3>
                    <div class="tech-grid">
                        <div class="tech-item">
                            <span class="tech-icon">🔄</span>
                            <span class="tech-name">React Query</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🐻</span>
                            <span class="tech-name">Zustand</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📁</span>
                            <span class="tech-name">React Dropzone</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📝</span>
                            <span class="tech-name">React Markdown</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📄</span>
                            <span class="tech-name">PDF-Parse</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">📃</span>
                            <span class="tech-name">Mammoth</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🎨</span>
                            <span class="tech-name">Styled Components</span>
                        </div>
                        <div class="tech-item">
                            <span class="tech-icon">🔌</span>
                            <span class="tech-name">Socket.io</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="projects section">
        <div class="container">
            <h2 class="section-title fade-in">Featured Projects</h2>
            <div class="projects-grid">
                <div class="project-card fade-in">
                    <h3 class="project-title">Simonkey EdTech Platform</h3>
                    <p class="project-description">
                        AI-powered educational platform with personalized learning paths, real-time analytics, and adaptive content delivery. Built with modern tech stack for scalability.
                    </p>
                    <div class="project-tech">
                        <span class="tech-tag">React</span>
                        <span class="tech-tag">TypeScript</span>
                        <span class="tech-tag">Firebase</span>
                        <span class="tech-tag">Google AI</span>
                        <span class="tech-tag">Tailwind</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">🚀 Live Demo</a>
                        <a href="#" class="project-link">📂 GitHub</a>
                    </div>
                </div>

                <div class="project-card fade-in">
                    <h3 class="project-title">AI Document Analyzer</h3>
                    <p class="project-description">
                        Advanced document processing system with vector embeddings, semantic search, and intelligent Q&A capabilities. Supports PDF, Word, and text formats.
                    </p>
                    <div class="project-tech">
                        <span class="tech-tag">React</span>
                        <span class="tech-tag">Pinecone</span>
                        <span class="tech-tag">OpenAI</span>
                        <span class="tech-tag">PDF-Parse</span>
                        <span class="tech-tag">Node.js</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">🚀 Live Demo</a>
                        <a href="#" class="project-link">📂 GitHub</a>
                    </div>
                </div>

                <div class="project-card fade-in">
                    <h3 class="project-title">Fintech Risk Assessment API</h3>
                    <p class="project-description">
                        Machine learning-powered risk assessment system for financial products. Includes predictive models, real-time scoring, and comprehensive analytics dashboard.
                    </p>
                    <div class="project-tech">
                        <span class="tech-tag">Python</span>
                        <span class="tech-tag">FastAPI</span>
                        <span class="tech-tag">Scikit-learn</span>
                        <span class="tech-tag">PostgreSQL</span>
                        <span class="tech-tag">Docker</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">📊 Analytics</a>
                        <a href="#" class="project-link">📂 GitHub</a>
                    </div>
                </div>

                <div class="project-card fade-in">
                    <h3 class="project-title">Real-time Chat Application</h3>
                    <p class="project-description">
                        Scalable chat application with end-to-end encryption, file sharing, video calls, and AI-powered moderation. Built for high concurrency and reliability.
                    </p>
                    <div class="project-tech">
                        <span class="tech-tag">React</span>
                        <span class="tech-tag">Socket.io</span>
                        <span class="tech-tag">Express</span>
                        <span class="tech-tag">MongoDB</span>
                        <span class="tech-tag">WebRTC</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">💬 Demo</a>
                        <a href="#" class="project-link">📂 GitHub</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats section">
        <div class="container">
            <h2 class="section-title fade-in">Code Stats</h2>
            <div class="stats-grid">
                <div class="stat-item fade-in">
                    <div class="stat-number">50+</div>
                    <div class="stat-label">Projects Shipped</div>
                </div>
                <div class="stat-item fade-in">
                    <div class="stat-number">6+</div>
                    <div class="stat-label">Years Coding</div>
                </div>
                <div class="stat-item fade-in">
                    <div class="stat-number">20+</div>
                    <div class="stat-label">Technologies</div>
                </div>
                <div class="stat-item fade-in">
                    <div class="stat-number">100K+</div>
                    <div class="stat-label">Lines of Code</div>
                </div>
                <div class="stat-item fade-in">
                    <div class="stat-number">∞</div>
                    <div class="stat-label">Coffee Cups</div>
                </div>
                <div class="stat-item fade-in">
                    <div class="stat-number">24/7</div>
                    <div class="stat-label">Learning Mode</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact section">
        <div class="container">
            <h2 class="section-title fade-in">Let's Build Something Amazing</h2>
            <div class="contact-info fade-in">
                <div class="code-block" data-lang="Contact">
<span class="comment">// Ready to collaborate on your next big idea?</span>
<span class="keyword">const</span> <span class="variable">contact</span> = {
  <span class="string">email</span>: <span class="string">"ruben.elhore@gmail.com"</span>,
  <span class="string">linkedin</span>: <span class="string">"linkedin.com/in/rubenelhore"</span>,
  <span class="string">github</span>: <span class="string">"github.com/rubenelhore"</span>,
  <span class="string">location</span>: <span class="string">"Mexico City, Mexico"</span>,
  <span class="string">timezone</span>: <span class="string">"GMT-6"</span>,
  <span class="string">availability</span>: <span class="string">"Open for new opportunities"</span>
};

<span class="comment">// Let's create the future together!</span>
                </div>
                <br>
                <p>📧 <a href="mailto:ruben.elhore@gmail.com" class="email-link">ruben.elhore@gmail.com</a></p>
                <p>💼 <a href="https://www.linkedin.com/in/rubenelhore" class="email-link" target="_blank">LinkedIn Profile</a></p>
            </div>
        </div>
    </section>

    <script>
        // Matrix rain effect
        const canvas = document.querySelector('.matrix');
        const ctx = canvas.getContext('2d');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const matrix = "ABCDEFGHIJKLMNOPQRSTUVWXYZ123456789@#$%^&*()*&^%+-/~{[|`]}";
        const matrixArray = matrix.split("");

        const fontSize = 10;
        const columns = canvas.width / fontSize;

        const drops = [];
        for(let x = 0; x < columns; x++) {
            drops[x] = 1;
        }

        function draw() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.04)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#00ff88';
            ctx.font = fontSize + 'px monospace';

            for(let i = 0; i < drops.length; i++) {
                const text = matrixArray[Math.floor(Math.random() * matrixArray.length)];
                ctx.fillText(text, i * fontSize, drops[i] * fontSize);

                if(drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                    drops[i] = 0;
                }
                drops[i]++;
            }
        }

        setInterval(draw, 35);

        // Resize canvas
        window.addEventListener('resize', function() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        });

        // Intersection Observer for animations
        document.addEventListener('DOMContentLoaded', function() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.animationPlayState = 'running';
                    }
                });
            });

            document.querySelectorAll('.fade-in').forEach(el => {
                observer.observe(el);
            });
        });
    </script>
</body>
</html>
