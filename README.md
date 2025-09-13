<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sk Arshad Mohammad - Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 200vh;
        }

        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
            z-index: 1000;
            padding: 0;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
        }

        .navbar.scrolled {
            background: rgba(30, 41, 59, 0.95);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
            border-bottom: 1px solid rgba(59, 130, 246, 0.3);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
            transition: height 0.3s ease;
        }

        .navbar.scrolled .nav-container {
            height: 70px;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #1e293b;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .navbar.scrolled .logo {
            color: #ffffff;
            font-size: 1.6rem;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            margin: 0;
            padding: 0;
            gap: 1rem;
        }

        .nav-item {
            position: relative;
        }

        .nav-link {
            display: block;
            color: #475569;
            text-decoration: none;
            font-weight: 500;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .navbar.scrolled .nav-link {
            color: #e2e8f0;
        }

        .nav-link:hover {
            color: #3b82f6;
            background: rgba(59, 130, 246, 0.1);
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(59, 130, 246, 0.2);
        }

        .navbar.scrolled .nav-link:hover {
            color: #60a5fa;
            background: rgba(96, 165, 250, 0.2);
        }

        .nav-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6);
            transition: all 0.3s ease;
            transform: translateX(-50%);
        }

        .nav-link:hover::after,
        .nav-link.active::after {
            width: 70%;
        }

        .mobile-toggle {
            display: none;
            flex-direction: column;
            cursor: pointer;
            padding: 0.5rem;
        }

        .mobile-toggle span {
            width: 25px;
            height: 3px;
            background: #1e293b;
            margin: 3px 0;
            transition: all 0.3s ease;
            border-radius: 2px;
        }

        .navbar.scrolled .mobile-toggle span {
            background: #ffffff;
        }

        .nav-link {
            background: linear-gradient(90deg, transparent 50%, rgba(59, 130, 246, 0.1) 50%);
            background-size: 200% 100%;
            background-position: right;
        }

        .nav-link:hover {
            background-position: left;
        }

        .content {
            padding-top: 120px;
            max-width: 1200px;
            margin: 0 auto;
            padding-left: 2rem;
            padding-right: 2rem;
        }

        .hero-section {
            text-align: center;
            color: white;
            padding: 4rem 0;
        }

        .hero-section h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .hero-section p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .section {
            background: rgba(255, 255, 255, 0.1);
            margin: 2rem 0;
            padding: 2rem;
            border-radius: 15px;
            backdrop-filter: blur(10px);
            color: white;
        }

        @media (max-width: 768px) {
            .mobile-toggle {
                display: flex;
            }

            .nav-menu {
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: rgba(255, 255, 255, 0.95);
                backdrop-filter: blur(10px);
                flex-direction: column;
                padding: 1rem 0;
                transform: translateY(-10px);
                opacity: 0;
                visibility: hidden;
                transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
                border-radius: 0 0 15px 15px;
                box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            }

            .navbar.scrolled .nav-menu {
                background: rgba(30, 41, 59, 0.95);
            }

            .nav-menu.active {
                transform: translateY(0);
                opacity: 1;
                visibility: visible;
            }

            .nav-item {
                margin: 0;
            }

            .nav-link {
                padding: 1rem 2rem;
                border-radius: 0;
                text-align: center;
            }

            .mobile-toggle.active span:nth-child(1) {
                transform: rotate(45deg) translate(5px, 5px);
            }

            .mobile-toggle.active span:nth-child(2) {
                opacity: 0;
            }

            .mobile-toggle.active span:nth-child(3) {
                transform: rotate(-45deg) translate(7px, -6px);
            }
        }

        .scroll-indicator {
            position: fixed;
            top: 0;
            left: 0;
            height: 3px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6, #ec4899);
            transition: width 0.3s ease;
            z-index: 1001;
        }
    </style>
</head>

<body>
    <div class="scroll-indicator" id="scrollIndicator"></div>

    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="logo">Arshad</a>

            <ul class="nav-menu" id="navMenu">
                <li class="nav-item"><a href="#home" class="nav-link active">Home</a></li>
                <li class="nav-item"><a href="#about" class="nav-link">About</a></li>
                <li class="nav-item"><a href="#skills" class="nav-link">Skills</a></li>
                <li class="nav-item"><a href="#portfolio" class="nav-link">Projects</a></li>
                <li class="nav-item"><a href="Certifications" class="nav-link">Certifications</a></li>
                <li class="nav-item"><a href="#contact" class="nav-link">Contact</a></li>
            </ul>

            <div class="mobile-toggle" id="mobileToggle">
                <span></span><span></span><span></span>
            </div>
        </div>
    </nav>

    <div class="content">
        <section class="hero-section" id="home">
            <h1>Hello, I'm <span style="color:#60a5fa;">Sk Arshad Mohammad</span><img
                    src="/interactive design/IMG20230107145204.jpg" alt="arshad"
                    style="width:170px; border-radius:50%; float:inline-end; margin:0 0 1rem 1rem;">
            </h1>
            <p>Aspiring Software Engineer | Web & Python Developer | Tech Enthusiast</p>
        </section>

        <section class="section" id="about">
            <h2>About Me</h2>
            <p>
                I am a B.Tech Computer Science student passionate about software development,
                web technologies, and problem solving. I enjoy working on real-world projects
                that combine creativity with technology.
            </p>
            <ul style="margin-top: 1rem; padding-left: 2rem;">
                <li>Strong foundation in Python, C, and Java</li>
                <li>Experience with Web Development (HTML, CSS, JavaScript)</li>
                <li>Good understanding of Networking & Algorithms</li>
                <li>Interested in AI, Machine Learning, and Cloud Computing</li>
            </ul>
        </section>

        <section class="section" id="Skills">
            <h2>Skills</h2>
            <p>Here are my key skills and areas of expertise:</p>
            <ul style="margin-top: 1rem; padding-left: 2rem;">
                <li>💻 Programming: Python, C, Java</li>
                <li>🌐 Web: HTML, CSS, JavaScript, Flask</li>
                <li>🛠 Tools: Git, Packet Tracer, VS Code</li>
                <li>📊 Concepts: Data Structures, Algorithms, Networking</li>
            </ul>
        </section>

        <section class="section" id="Certifications">
            <h2>Certifications</h2>
            <p>Some of the certifications I've earned:</p>
            <ul style="margin-top: 1rem; padding-left: 2rem;">
                <li>📜 Generative AI for All – Infosys (Aug 2025)</li>
                <li>📜 Artificial Intelligence for All – Infosys (Aug 2025)</li>
                <li>📜 AI Tools & ChatGPT Workshop – Be10x (Jun 2025)</li>
                <li>📜 Python Essentials 1 & 2 – Cisco (May 2025)</li>
                <li>📜 Switching, Routing & Wireless Essentials – Cisco (Sep 2023)</li>
                <li>📜 Introduction to Networks – Cisco (Jun 2023)</li>
                <li>📜 Introduction to Cybersecurity – Cisco (Dec 2022)</li>
                <li>📜 IT Essentials: PC Hardware & Software – Cisco (Jul 2022)</li>
            </ul>
        </section>

        <section class="section" id="projects">
            <h2>Projects</h2>
            <p>Some of my recent works:</p>
            <ul style="margin-top: 1rem; padding-left: 2rem;">
                <li>📌 Personal Expense Tracker (Python & Web App)</li>
                <li>📌 Quiz Platform with Tkinter GUI</li>
                <li>📌 Weather Forecast Desktop App</li>
                <li>📌Smart IoT Dustbin</li>
            </ul>
        </section>

        <section class="section" id="contact">
            <h2>Contact Me</h2>
            <p>If you'd like to connect, feel free to reach out:</p>
            <ul style="margin-top: 1rem; padding-left: 2rem;">
                <li>📧 Email: <a href="/arshadmohammadsam786@gmail.com"
                        style="color:#60a5fa;">arshadmohammadsam786@gmail.com</a></li>
                <li>🔗 LinkedIn: <a href="https://www.linkedin.com/in/sk-arshad-mohammad-2409562a4/"
                        style="color:#60a5fa;">linkedin.com/in/arshad</a></li>
                <li>🐙 GitHub: <a href="https://github.com/Arshadsam786" style="color:#60a5fa;">github.com/arshad</a>
                </li>
            </ul>
        </section>
    </div>

    <script>
        const navbar = document.getElementById('navbar');
        const navMenu = document.getElementById('navMenu');
        const mobileToggle = document.getElementById('mobileToggle');
        const scrollIndicator = document.getElementById('scrollIndicator');
        const navLinks = document.querySelectorAll('.nav-link');

        let ticking = false;

        function updateNavOnScroll() {
            const scrollTop = window.pageYOffset || document.documentElement.scrollTop;
            const scrollHeight = document.documentElement.scrollHeight - window.innerHeight;
            const scrollPercent = (scrollTop / scrollHeight) * 100;

            scrollIndicator.style.width = scrollPercent + '%';

            if (scrollTop > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }

            ticking = false;
        }

        function onScroll() {
            if (!ticking) {
                requestAnimationFrame(updateNavOnScroll);
                ticking = true;
            }
        }

        mobileToggle.addEventListener('click', () => {
            mobileToggle.classList.toggle('active');
            navMenu.classList.toggle('active');
        });

        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                mobileToggle.classList.remove('active');
                navMenu.classList.remove('active');

                navLinks.forEach(l => l.classList.remove('active'));
                link.classList.add('active');

                e.preventDefault();
                const targetId = link.getAttribute('href');
                const targetSection = document.querySelector(targetId);

                if (targetSection) {
                    const offsetTop = targetSection.offsetTop - 100;
                    window.scrollTo({
                        top: offsetTop,
                        behavior: 'smooth'
                    });
                }
            });

            link.addEventListener('mouseenter', () => {
                link.style.transform = 'translateY(-3px) scale(1.05)';
            });

            link.addEventListener('mouseleave', () => {
                link.style.transform = 'translateY(0) scale(1)';
            });
        });

        window.addEventListener('scroll', onScroll, { passive: true });

        updateNavOnScroll();

        const sections = document.querySelectorAll('section[id]');

        const observerOptions = {
            root: null,
            rootMargin: '-50% 0px -50% 0px',
            threshold: 0
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const sectionId = entry.target.id;
                    const correspondingLink = document.querySelector(`[href="#${sectionId}"]`);

                    navLinks.forEach(link => link.classList.remove('active'));

                    if (correspondingLink) {
                        correspondingLink.classList.add('active');
                    }
                }
            });
        }, observerOptions);

        sections.forEach(section => observer.observe(section));

        navLinks.forEach(link => {
            link.addEventListener('click', function (e) {
                const ripple = document.createElement('span');
                const rect = this.getBoundingClientRect();
                const size = Math.max(rect.width, rect.height);
                const x = e.clientX - rect.left - size / 2;
                const y = e.clientY - rect.top - size / 2;

                ripple.style.cssText = `
                    position: absolute;
                    width: ${size}px;
                    height: ${size}px;
                    left: ${x}px;
                    top: ${y}px;
                    background: radial-gradient(circle, rgba(59, 130, 246, 0.3) 0%, transparent 70%);
                    border-radius: 50%;
                    pointer-events: none;
                    animation: ripple 0.6s linear;
                `;

                this.appendChild(ripple);

                setTimeout(() => {
                    if (ripple.parentNode) {
                        ripple.parentNode.removeChild(ripple);
                    }
                }, 600);
            });
        });

        const style = document.createElement('style');
        style.textContent = `
            @keyframes ripple {
                0% {
                    transform: scale(0);
                    opacity: 1;
                }
                100% {
                    transform: scale(2);
                    opacity: 0;
                }
            }
        `;
        document.head.appendChild(style);

        window.addEventListener('load', () => {
            navbar.style.transform = 'translateY(-100%)';
            setTimeout(() => {
                navbar.style.transition = 'transform 0.5s cubic-bezier(0.4, 0, 0.2, 1)';
                navbar.style.transform = 'translateY(0)';
            }, 100);
        });
    </script>

</body>

</html># Portfolio
