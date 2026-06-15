# my-first-website1<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>โปรไฟล์แนะนำตัวเอง</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;700&display=swap" rel="stylesheet">
    
    <style>
        /* --- ตั้งค่าพื้นฐาน (Reset & Variables) --- */
        :root {
            --primary-color: #2196F3;
            --secondary-color: #1976D2;
            --bg-light: #E3F2FD;
            --bg-white: #FFFFFF;
            --text-dark: #333333;
            --text-light: #666666;
            --transition-speed: 0.3s;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth; /* เลื่อนหน้าจอแบบนุ่มนวล */
            font-family: 'Sarabun', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: var(--text-dark);
            background-color: #f5f9fc;
        }

        section {
            padding: 80px 20px;
            max-width: 1000px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 80vh;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 30px;
            position: relative;
            color: var(--secondary-color);
        }

        h2::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 4px;
            background-color: var(--primary-color);
            border-radius: 2px;
        }

        /* --- แถบนำทาง (Sticky Navbar) --- */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.95);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            z-index: 1000;
            display: flex;
            justify-content: center;
            padding: 15px 0;
        }

        .navbar a {
            color: var(--text-dark);
            text-decoration: none;
            margin: 0 15px;
            font-weight: 500;
            transition: color var(--transition-speed);
        }

        .navbar a:hover {
            color: var(--primary-color);
        }

        /* --- ส่วนหัว (Hero Section) --- */
        #hero {
            background: linear-gradient(135deg, var(--bg-light) 0%, #ffffff 100%);
            width: 100%;
            max-width: 100%;
            min-height: 100vh;
            text-align: center;
            padding-top: 100px;
        }

        .profile-img {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            border: 5px solid var(--bg-white);
            box-shadow: 0 8px 24px rgba(33, 150, 243, 0.25);
            margin-bottom: 20px;
            object-fit: cover;
        }

        .hero-name {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--secondary-color);
            margin-bottom: 10px;
        }

        .hero-tagline {
            font-size: 1.25rem;
            color: var(--text-light);
            font-weight: 300;
        }

        /* --- ส่วนประวัติย่อ (About Me) --- */
        .about-card {
            background-color: var(--bg-white);
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            text-align: center;
            max-width: 700px;
            line-height: 1.8;
            font-size: 1.1rem;
        }

        /* --- ส่วนความสามารถพิเศษ (Skills) --- */
        .skills-container {
            width: 100%;
            max-width: 600px;
            background-color: var(--bg-white);
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
        }

        .skill-group {
            margin-bottom: 20px;
        }

        .skill-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .progress-bar {
            width: 100%;
            height: 12px;
            background-color: #e0e0e0;
            border-radius: 6px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            width: 0%; /* เริ่มต้นที่ 0% เพื่อทำแอนิเมชันด้วย JS */
            background-color: var(--primary-color);
            border-radius: 6px;
            transition: width 1.5s ease-out; /* แอนิเมชันตอนโหลด */
        }

        /* --- ส่วนช่องทางติดต่อ (Contact) --- */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            gap: 30px;
            justify-content: center;
            margin-top: 20px;
        }

        .contact-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            color: var(--text-dark);
            text-decoration: none;
            font-size: 0.9rem;
            transition: transform var(--transition-speed), color var(--transition-speed);
        }

        .contact-item:hover {
            transform: translateY(-5px);
            color: var(--primary-color);
        }

        .icon-box {
            width: 60px;
            height: 60px;
            background-color: var(--bg-white);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            margin-bottom: 10px;
            font-size: 1.8rem;
            transition: background-color var(--transition-speed);
        }

        .contact-item:hover .icon-box {
            background-color: var(--bg-light);
        }

        .contact-info-text {
            text-align: center;
            margin-top: 30px;
            color: var(--text-light);
        }

        /* --- Responsive Design (Mobile Breakpoint: 768px) --- */
        @media (max-width: 768px) {
            .navbar a {
                margin: 0 8px;
                font-size: 0.9rem;
            }
            .hero-name {
                font-size: 2rem;
            }
            .hero-tagline {
                font-size: 1.1rem;
            }
            section {
                padding: 60px 15px;
            }
            .contact-grid {
                grid-template-columns: 1fr; /* ปรับ layout จากแนวนอนเป็นแนวตั้งบนมือถือ */
                gap: 20px;
            }
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <a href="#hero">หน้าแรก</a>
        <a href="#about">ประวัติย่อ</a>
        <a href="#skills">ทักษะ</a>
        <a href="#contact">ติดต่อ</a>
    </nav>

    <section id="hero">
        <img src="https://placehold.co/200x200/2196F3/ffffff?text=My+Profile" alt="รูปโปรไฟล์" class="profile-img">
        <h1 class="hero-name">สมชาย ดีใจ</h1>
        <p class="hero-tagline">Full-Stack Developer & Tech Enthusiast</p>
    </section>

    <section id="about">
        <h2>ประวัติย่อ</h2>
        <div class="about-card">
            <p>สวัสดีครับ! ผมเป็นนักพัฒนาเว็บไซต์ที่หลงใหลในการสร้างสรรค์เทคโนโลยีและ UI/UX ที่ใช้งานง่าย ปัจจุบันมุ่งมั่นศึกษาการเขียนโค้ดเพื่อแก้ไขปัญหาในชีวิตประจำวันและเพิ่มประสิทธิภาพให้กับธุรกิจ เป้าหมายของผมคือการก้าวเป็น Software Engineer มืออาชีพที่พร้อมเรียนรู้สิ่งใหม่ๆ และร่วมสร้างสรรค์นวัตกรรมเปลี่ยนโลกไปด้วยกันครับ</p>
        </div>
    </section>

    <section id="skills">
        <h2>ความสามารถพิเศษ</h2>
        <div class="skills-container">
            <div class="skill-group">
                <div class="skill-info">
                    <span>HTML / CSS</span>
                    <span>90%</span>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" data-progress="90%"></div>
                </div>
            </div>
            <div class="skill-group">
                <div class="skill-info">
                    <span>JavaScript</span>
                    <span>80%</span>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" data-progress="80%"></div>
                </div>
            </div>
            <div class="skill-group">
                <div class="skill-info">
                    <span>UX/UI Design</span>
                    <span>75%</span>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" data-progress="75%"></div>
                </div>
            </div>
            <div class="skill-group">
                <div class="skill-info">
                    <span>React.js</span>
                    <span>70%</span>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" data-progress="70%"></div>
                </div>
            </div>
            <div class="skill-group">
                <div class="skill-info">
                    <span>SQL / Databases</span>
                    <span>65%</span>
                </div>
                <div class="progress-bar">
                    <div class="progress-fill" data-progress="65%"></div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>ช่องทางติดต่อ</h2>
        <div class="contact-grid">
            <a href="mailto:somchai.d@email.com" class="contact-item">
                <div class="icon-box">✉️</div>
                <span>Email</span>
            </a>
            <a href="tel:0991234567" class="contact-item">
                <div class="icon-box">📞</div>
                <span>Call</span>
            </a>
            <a href="https://linkedin.com" target="_blank" class="contact-item">
                <div class="icon-box">🔗</div>
                <span>LinkedIn</span>
            </a>
        </div>
        <div class="contact-info-text">
            <p>Email: somchai.d@email.com | โทร: 099-123-4567</p>
        </div>
    </section>

    <script>
        document.addEventListener("DOMContentLoaded", () => {
            // เรียกแถบ Progress Fill ทั้งหมด
            const progressFills = document.querySelectorAll('.progress-fill');
            
            // ใช้ setTimeout เล็กน้อยเพื่อให้เบราว์เซอร์พร้อมโหลดแอนิเมชันหลังจาก Render หน้าเว็บเสร็จ
            setTimeout(() => {
                progressFills.forEach(bar => {
                    // ดึงค่าเปอร์เซ็นต์จาก attribute 'data-progress' มาสั่งขยายความกว้าง
                    const targetProgress = bar.getAttribute('data-progress');
                    bar.style.width = targetProgress;
                });
            }, 200);
        });
    </script>
</body>
</html>
