<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mihireteab Niguse - Professional Portfolio</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* ==========================================================================
           MODERN & BEAUTIFUL DESIGN STYLES
           ========================================================================== */
        
        /* Smooth, modern font and soft premium background */
        body {
            margin: 0;
            padding: 40px 20px;
            background-color: #f4f6f9; 
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            color: #2d3748;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* Clean, elevated card layout */
        .portfolio-card {
            background-color: #ffffff;
            width: 100%;
            max-width: 480px;
            border-radius: 24px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(160, 174, 192, 0.2);
            transition: transform 0.3s ease;
        }

        .portfolio-card:hover {
            transform: translateY(-4px);
        }

        /* Header / Image Container */
        .profile-image-container {
            width: 100%;
            height: 400px;
            overflow: hidden;
            position: relative;
        }

        .profile-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center 20%;
        }

        /* Content Padding wrapper */
        .content-inner {
            padding: 35px 30px;
        }

        /* Typography upgrades */
        h1 {
            color: #1a202c;
            font-size: 2.1rem;
            font-weight: 700;
            line-height: 1.2;
            margin: 0 0 8px 0;
            letter-spacing: -0.5px;
        }

        .id-badge {
            display: inline-block;
            background-color: #edf2f7;
            color: #4a5568;
            font-size: 0.85rem;
            font-weight: 600;
            padding: 4px 12px;
            border-radius: 50px;
            margin-bottom: 12px;
        }

        .subtitle {
            color: #3182ce; /* Professional deep tech blue */
            font-size: 1.05rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin: 0 0 30px 0;
        }

        /* Sections and Elegant Dividers */
        section {
            margin-bottom: 28px;
        }

        h2 {
            color: #2d3748;
            font-size: 1.25rem;
            font-weight: 600;
            margin: 0 0 12px 0;
            position: relative;
            display: inline-block;
        }

        /* Modern subtle baseline accent instead of a harsh line */
        h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -4px;
            width: 30px;
            height: 3px;
            background-color: #3182ce;
            border-radius: 2px;
        }

        p {
            font-size: 0.98rem;
            color: #4a5568;
            line-height: 1.6;
            margin: 8px 0 0 0;
        }

        /* Beautiful interactive list styling */
        ul {
            margin: 12px 0 0 0;
            padding-left: 0;
            list-style: none;
        }

        li {
            font-size: 0.98rem;
            color: #4a5568;
            line-height: 1.6;
            margin-bottom: 10px;
            position: relative;
            padding-left: 20px;
        }

        /* Custom stylish bullet points */
        li::before {
            content: "•";
            color: #3182ce;
            font-weight: bold;
            font-size: 1.2rem;
            position: absolute;
            left: 0;
            top: -2px;
        }

        /* Pill tags for Skills section */
        .skills-container {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
        }

        .skill-tag {
            background-color: #ebf8ff;
            color: #2b6cb0;
            font-size: 0.88rem;
            font-weight: 500;
            padding: 6px 14px;
            border-radius: 8px;
            border: 1px solid #bee3f8;
        }
    </style>
</head>
<body>

    <div class="portfolio-card">
        
        <div class="profile-image-container">
            <img class="profile-image" src="Gemini_Generated_Image_rofk8profk8profk.png" alt="Mihireteab Niguse Profile Photo">
        </div>

        <div class="content-inner">
            <header>
                <span class="id-badge">ID: 8772-16</span>
                <h1>Mihireteab Niguse</h1>
                <p class="subtitle">Computer Science Student</p>
            </header>

            <section>
                <h2>About Me</h2>
                <p>Hello! I am a computer science student. I am learning how to write code, how software works, and how to build simple projects.</p>
            </section>

            <section>
                <h2>What I Study</h2>
                <ul>
                    <li>Programming basics (C++)</li>
                    <li>Basic web development (HTML and CSS)</li>
                    <li>How operating systems work</li>
                </ul>
            </section>

            <section style="margin-bottom: 0;">
                <h2>My Skills</h2>
                <div class="skills-container">
                    <span class="skill-tag">HTML</span>
                    <span class="skill-tag">CSS</span>
                    <span class="skill-tag">Coding Basics</span>
                    <span class="skill-tag">Problem Solving</span>
                </div>
            </section>
        </div>

    </div>

</body>
</html>
