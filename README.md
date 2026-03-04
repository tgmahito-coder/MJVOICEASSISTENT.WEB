# MJVOICEASSISTENT.WEB
<think>
The user wants me to create a website to sell their personal AI assistants for PC, named "MJ" and "NOVA". 

Let me analyze this request:

1. **Writing Type**: This is a landing page/sales website for software products (AI assistants)
2. **Appropriate Style**: 
   - Tone: Professional yet engaging, persuasive but not pushy
   - Detail level: Comprehensive enough to showcase features and benefits
   - Structure: Landing page format with clear sections (hero, features, pricing, CTA)
   - Length: Medium - enough to inform but not overwhelm

3. **Audience**: People looking for PC AI assistants, likely tech-savvy individuals or those wanting to improve productivity

4. **Structure**: 
   - Hero section with compelling headline
   - Introduction to the AI assistants
   - Features/benefits section
   - Pricing information
   - Call to action
   - Contact/footer

Since I don't have specific details about what MJ and NOVA actually do or their features, I'll need to create a template that the user can customize. I'll make reasonable assumptions about what personal AI assistants might offer (productivity, automation, answering questions, etc.) and create placeholder content that clearly indicates where they should add their own specific features.

I'll create a single HTML file with embedded CSS and JavaScript for a modern, responsive landing page. The design should be clean, tech-focused, and professional.

Let me create a comprehensive website structure:

</think># Personal AI Assistant Sales Website

Below is a complete, ready-to-use website for selling your PC AI assistants "MJ" and "NOVA". The code includes a modern, professional design with all essential sections for a software product landing page.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MJ & NOVA - Your Personal AI Assistants</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #6366f1;
            --primary-dark: #4f46e5;
            --secondary: #0ea5e9;
            --dark: #0f172a;
            --light: #f8fafc;
            --gray: #64748b;
            --success: #10b981;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: var(--light);
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 800;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-cta {
            background: var(--primary);
            color: white !important;
            padding: 0.7rem 1.5rem;
            border-radius: 50px;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .nav-cta:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.4);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 8rem 5% 4rem;
            background: linear-gradient(180deg, white 0%, var(--light) 100%);
        }

        .hero-content {
            max-width: 900px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .hero h1 span {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.3rem;
            color: var(--gray);
            margin-bottom: 2.5rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(99, 102, 241, 0.4);
        }

        .btn-secondary {
            background: white;
            color: var(--dark);
            border: 2px solid var(--dark);
        }

        .btn-secondary:hover {
            background: var(--dark);
            color: white;
        }

        /* AI Assistants Section */
        .assistants {
            padding: 6rem 5%;
            background: white;
        }

        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .section-title p {
            color: var(--gray);
            font-size: 1.1rem;
        }

        .assistants-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 3rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .assistant-card {
            background: var(--light);
            border-radius: 30px;
            padding: 3rem;
            transition: transform 0.3s, box-shadow 0.3s;
            position: relative;
            overflow: hidden;
        }

        .assistant-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.1);
        }

        .assistant-card.mj {
            border: 3px solid var(--primary);
        }

        .assistant-card.nova {
            border: 3px solid var(--secondary);
        }

        .assistant-icon {
            width: 100px;
            height: 100px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            margin-bottom: 1.5rem;
        }

        .assistant-card.mj .assistant-icon {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
        }

        .assistant-card.nova .assistant-icon {
            background: linear-gradient(135deg, var(--secondary), #0284c7);
        }

        .assistant-card h3 {
            font-size: 2rem;
            margin-bottom: 1rem;
        }

        .assistant-card .tagline {
            font-size: 1.1rem;
            color: var(--gray);
            margin-bottom: 1.5rem;
            font-style: italic;
        }

        .assistant-card p {
            color: var(--gray);
            margin-bottom: 2rem;
        }

        .features-list {
            list-style: none;
            margin-bottom: 2rem;
        }

        .features-list li {
            padding: 0.5rem 0;
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }

        .features-list li::before {
            content: "✓";
            color: var(--success);
            font-weight: bold;
            font-size: 1.2rem;
        }

        .assistant-price {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
        }

        .assistant-card.mj .assistant-price {
            color: var(--primary);
        }

        .assistant-card.nova .assistant-price {
            color: var(--secondary);
        }

        .price-note {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 1rem;
        }

        /* Features Section */
        .features {
            padding: 6rem 5%;
            background: var(--dark);
            color: white;
        }

        .features .section-title h2 {
            color: white;
        }

        .features .section-title p {
            color: rgba(255, 255, 255, 0.7);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            transition: transform 0.3s, background 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.1);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .feature-card h4 {
            font-size: 1.3rem;
            margin-bottom: 0.8rem;
        }

        .feature-card p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.95rem;
        }

        /* Comparison Section */
        .comparison {
            padding: 6rem 5%;
            background: white;
        }

        .comparison-table {
            max-width: 900px;
            margin: 0 auto;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.1);
        }

        .comparison-table table {
            width: 100%;
            border-collapse: collapse;
        }

        .comparison-table th,
        .comparison-table td {
            padding: 1.2rem 1.5rem;
            text-align: center;
            border-bottom: 1px solid #e2e8f0;
        }

        .comparison-table th {
            background: var(--dark);
            color: white;
            font-weight: 600;
        }

        .comparison-table th:first-child {
            text-align: left;
        }

        .comparison-table td:first-child {
            text-align: left;
            font-weight: 500;
        }

        .comparison-table tr:hover {
            background: var(--light);
        }

        .check {
            color: var(--success);
            font-size: 1.3rem;
        }

        .cross {
            color: #ef4444;
            font-size: 1.3rem;
        }

        /* Testimonials */
        .testimonials {
            padding: 6rem 5%;
            background: var(--light);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .testimonial-card {
            background: white;
            border-radius: 20px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
        }

        .testimonial-text {
            font-size: 1.1rem;
            color: var(--gray);
            margin-bottom: 1.5rem;
            font-style: italic;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
        }

        .author-info h5 {
            font-size: 1rem;
            margin-bottom: 0.2rem;
        }

        .author-info p {
            color: var(--gray);
            font-size: 0.9rem;
        }

        /* Pricing Section */
        .pricing {
            padding: 6rem 5%;
            background: white;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            margin: 0 auto;
        }

        .pricing-card {
            background: var(--light);
            border-radius: 25px;
            padding: 2.5rem;
            text-align: center;
            transition: transform 0.3s;
        }

        .pricing-card:hover {
            transform: scale(1.02);
        }

        .pricing-card.featured {
            background: var(--dark);
            color: white;
            position: relative;
        }

        .pricing-card.featured::before {
            content: "BEST VALUE";
            position: absolute;
            top: -12px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--primary);
            color: white;
            padding: 0.4rem 1rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
        }

        .pricing-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .pricing-card.featured h3 {
            color: white;
        }

        .pricing-card .price {
            font-size: 3rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
        }

        .pricing-card.featured .price {
            color: var(--primary);
        }

        .pricing-card .period {
            color: var(--gray);
            margin-bottom: 2rem;
        }

        .pricing-card.featured .period {
            color: rgba(255, 255, 255, 0.7);
        }

        .pricing-features {
            list-style: none;
            margin-bottom: 2rem;
            text-align: left;
        }

        .pricing-features li {
            padding: 0.7rem 0;
            border-bottom: 1px solid #e2e8f0;
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }

        .pricing-card.featured .pricing-features li {
            border-color: rgba(255, 255, 255, 0.2);
        }

        .pricing-features li::before {
            content: "✓";
            color: var(--success);
            font-weight: bold;
        }

        /* FAQ Section */
        .faq {
            padding: 6rem 5%;
            background: var(--light);
        }

        .faq-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            background: white;
            border-radius: 15px;
            margin-bottom: 1rem;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
        }

        .faq-question {
            padding: 1.5rem;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            font-size: 1.1rem;
            transition: background 0.3s;
        }

        .faq-question:hover {
            background: var(--light);
        }

        .faq-toggle {
            font-size: 1.5rem;
            transition: transform 0.3s;
        }

        .faq-item.active .faq-toggle {
            transform: rotate(45deg);
        }

        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s, padding 0.3s;
        }

        .faq-item.active .faq-answer {
            max-height: 200px;
            padding: 0 1.5rem 1.5rem;
        }

        .faq-answer p {
            color: var(--gray);
        }

        /* CTA Section */
        .cta {
            padding: 6rem 5%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            text-align: center;
            color: white;
        }

        .cta h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .cta p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .cta .btn {
            background: white;
            color: var(--primary);
        }

        .cta .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0, 0, 0
