<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EquiGenix Performance Pro | Equine Genetic Testing & Performance Analysis</title>
    <meta name="description" content="Elite equine genetic testing, performance analysis, pre-purchase evaluations, and breeding optimization. Unlock your horse's genetic potential with EquiGenix.">
    <style>
        :root {
            --primary: #1a0033;
            --secondary: #4a148c;
            --accent: #9c27b0;
            --accent-light: #ce93d8;
            --success: #00c853;
            --gold: #ffd700;
            --text: #2c3e50;
            --light: #f8f9fa;
            --dark-bg: #0a0015;
            --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient-2: linear-gradient(135deg, #9c27b0 0%, #673ab7 100%);
            --gradient-3: linear-gradient(135deg, #e91e63 0%, #9c27b0 100%);
            --gradient-4: linear-gradient(135deg, #00c853 0%, #64dd17 100%);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: var(--text);
            overflow-x: hidden;
        }
        
        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(26, 0, 51, 0.98);
            backdrop-filter: blur(10px);
            z-index: 1000;
            box-shadow: 0 2px 30px rgba(156, 39, 176, 0.3);
            transition: all 0.3s;
        }
        
        nav.scrolled {
            background: rgba(26, 0, 51, 1);
            box-shadow: 0 2px 20px rgba(156, 39, 176, 0.4);
        }
        
        nav .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 28px;
            font-weight: 900;
            color: white;
            text-decoration: none;
            letter-spacing: -0.5px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .logo-icon {
            width: 45px;
            height: 45px;
            background: var(--gradient-2);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            box-shadow: 0 4px 15px rgba(156, 39, 176, 0.4);
        }
        
        .logo span {
            background: linear-gradient(135deg, #ce93d8, #9c27b0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 35px;
            align-items: center;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            font-size: 15px;
        }
        
        nav a:hover {
            color: var(--accent-light);
        }
        
        .cta-nav {
            background: var(--gradient-2);
            padding: 12px 30px;
            border-radius: 30px;
            color: white !important;
            font-weight: 700;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(156, 39, 176, 0.4);
        }
        
        .cta-nav:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(156, 39, 176, 0.5);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #1a0033 0%, #4a148c 50%, #6a1b9a 100%);
            color: white;
            padding: 200px 40px 120px;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(156, 39, 176, 0.2) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(206, 147, 216, 0.15) 0%, transparent 50%);
        }
        
        .hero::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                repeating-linear-gradient(0deg, rgba(255,255,255,0.03) 0px, transparent 1px, transparent 40px),
                repeating-linear-gradient(90deg, rgba(255,255,255,0.03) 0px, transparent 1px, transparent 40px);
            background-size: 40px 40px;
            opacity: 0.5;
        }
        
        .hero .container {
            max-width: 1400px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
        }
        
        .hero-badge {
            display: inline-block;
            background: rgba(206, 147, 216, 0.2);
            border: 2px solid var(--accent-light);
            padding: 8px 20px;
            border-radius: 30px;
            color: var(--accent-light);
            font-size: 14px;
            font-weight: 700;
            margin-bottom: 25px;
            animation: fadeInUp 1s ease-out;
            letter-spacing: 0.5px;
        }
        
        .hero-content h1 {
            font-size: 64px;
            font-weight: 900;
            margin-bottom: 25px;
            line-height: 1.1;
            letter-spacing: -2px;
            animation: fadeInUp 1s ease-out 0.2s both;
        }
        
        .hero-content h1 span {
            background: linear-gradient(135deg, #ffd700, #ffeb3b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero-content .subtitle {
            font-size: 28px;
            margin-bottom: 20px;
            opacity: 0.95;
            font-weight: 300;
            animation: fadeInUp 1s ease-out 0.4s both;
            color: var(--accent-light);
        }
        
        .hero-content .description {
            font-size: 20px;
            opacity: 0.85;
            margin-bottom: 40px;
            line-height: 1.8;
            animation: fadeInUp 1s ease-out 0.6s both;
        }
        
        .hero-buttons {
            display: flex;
            gap: 20px;
            margin-bottom: 60px;
            animation: fadeInUp 1s ease-out 0.8s both;
        }
        
        .btn-primary {
            background: var(--gradient-2);
            color: white;
            padding: 18px 40px;
            border-radius: 35px;
            text-decoration: none;
            font-weight: 700;
            font-size: 18px;
            transition: all 0.3s;
            display: inline-block;
            box-shadow: 0 6px 25px rgba(156, 39, 176, 0.4);
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 35px rgba(156, 39, 176, 0.5);
        }
        
        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
            padding: 18px 40px;
            border-radius: 35px;
            text-decoration: none;
            font-weight: 700;
            font-size: 18px;
            transition: all 0.3s;
            display: inline-block;
        }
        
        .btn-secondary:hover {
            background: white;
            color: var(--primary);
            transform: translateY(-3px);
        }
        
        .hero-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            animation: fadeInUp 1s ease-out 1s both;
        }
        
        .stat-item {
            text-align: center;
            padding: 25px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
        }
        
        .stat-item:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 10px 30px rgba(156, 39, 176, 0.3);
        }
        
        .stat-number {
            font-size: 42px;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 10px;
        }
        
        .stat-label {
            font-size: 15px;
            opacity: 0.9;
        }
        
        .hero-visual {
            position: relative;
            animation: fadeInRight 1s ease-out 0.6s both;
        }
        
        .dna-visual {
            width: 100%;
            height: 500px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 120px;
            border: 2px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
        }
        
        .dna-visual::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            animation: shimmer 3s infinite;
        }
        
        @keyframes shimmer {
            0% { left: -100%; }
            100% { left: 200%; }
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
        
        @keyframes fadeInRight {
            from {
                opacity: 0;
                transform: translateX(50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        
        /* Section Styles */
        .section {
            padding: 120px 40px;
        }
        
        .section-light {
            background: var(--light);
        }
        
        .section-white {
            background: white;
        }
        
        .section-dark {
            background: var(--dark-bg);
            color: white;
        }
        
        .section-gradient {
            background: linear-gradient(135deg, #1a0033 0%, #4a148c 100%);
            color: white;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 80px;
        }
        
        .section-badge {
            display: inline-block;
            background: var(--gradient-2);
            color: white;
            padding: 8px 20px;
            border-radius: 25px;
            font-size: 14px;
            font-weight: 700;
            margin-bottom: 20px;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }
        
        .section-header h2 {
            font-size: 56px;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 25px;
            letter-spacing: -2px;
        }
        
        .section-dark .section-header h2,
        .section-gradient .section-header h2 {
            color: white;
        }
        
        .section-header p {
            font-size: 22px;
            color: #64748b;
            max-width: 800px;
            margin: 0 auto;
            line-height: 1.8;
        }
        
        .section-dark .section-header p,
        .section-gradient .section-header p {
            color: rgba(255, 255, 255, 0.85);
        }
        
        /* Services Grid */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 40px;
            margin-top: 60px;
        }
        
        .service-card {
            background: white;
            padding: 50px;
            border-radius: 30px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.08);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 3px solid transparent;
            position: relative;
            overflow: hidden;
        }
        
        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 6px;
            background: var(--gradient-2);
            transform: scaleX(0);
            transition: transform 0.4s;
        }
        
        .service-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 30px 70px rgba(156, 39, 176, 0.2);
            border-color: var(--accent);
        }
        
        .service-card:hover::before {
            transform: scaleX(1);
        }
        
        .service-icon {
            width: 90px;
            height: 90px;
            background: var(--gradient-2);
            border-radius: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 45px;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(156, 39, 176, 0.3);
        }
        
        .service-card h3 {
            font-size: 28px;
            margin-bottom: 15px;
            color: var(--primary);
            font-weight: 800;
        }
        
        .service-tagline {
            font-size: 16px;
            color: var(--accent);
            margin-bottom: 20px;
            font-weight: 600;
        }
        
        .service-card p {
            color: #64748b;
            line-height: 1.9;
            font-size: 17px;
            margin-bottom: 25px;
        }
        
        .service-features {
            list-style: none;
            margin-top: 25px;
        }
        
        .service-features li {
            padding: 12px 0;
            padding-left: 35px;
            position: relative;
            color: #64748b;
            font-size: 16px;
        }
        
        .service-features li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
            font-size: 20px;
        }
        
        .service-price {
            margin-top: 30px;
            padding-top: 25px;
            border-top: 2px solid #f0f0f0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .price-tag {
            font-size: 32px;
            font-weight: 900;
            color: var(--accent);
        }
        
        .price-tag span {
            font-size: 16px;
            font-weight: 500;
            color: #64748b;
        }
        
        /* DNA Panels Grid */
        .panels-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
            margin-top: 60px;
        }
        
        .panel-card {
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.1);
            padding: 40px;
            border-radius: 25px;
            transition: all 0.3s;
        }
        
        .panel-card:hover {
            background: rgba(255, 255, 255, 0.08);
            border-color: var(--accent-light);
            transform: translateY(-10px);
        }
        
        .panel-icon {
            font-size: 48px;
            margin-bottom: 20px;
        }
        
        .panel-card h4 {
            font-size: 22px;
            margin-bottom: 15px;
            color: white;
            font-weight: 700;
        }
        
        .panel-card p {
            font-size: 15px;
            opacity: 0.85;
            line-height: 1.7;
            margin-bottom: 20px;
        }
        
        .panel-tests {
            font-size: 14px;
            color: var(--accent-light);
            font-weight: 600;
        }
        
        /* Process Steps */
        .process-steps {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 40px;
            margin-top: 60px;
            position: relative;
        }
        
        .process-steps::before {
            content: '';
            position: absolute;
            top: 50px;
            left: 10%;
            right: 10%;
            height: 3px;
            background: linear-gradient(90deg, var(--accent), var(--accent-light));
            z-index: 0;
        }
        
        .step-card {
            background: white;
            padding: 40px 30px;
            border-radius: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            text-align: center;
            position: relative;
            z-index: 1;
            transition: all 0.3s;
        }
        
        .step-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(156, 39, 176, 0.15);
        }
        
        .step-number {
            width: 70px;
            height: 70px;
            background: var(--gradient-2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            font-weight: 900;
            color: white;
            margin: 0 auto 25px;
            box-shadow: 0 8px 25px rgba(156, 39, 176, 0.3);
        }
        
        .step-card h4 {
            font-size: 20px;
            margin-bottom: 15px;
            color: var(--primary);
            font-weight: 700;
        }
        
        .step-card p {
            font-size: 15px;
            color: #64748b;
            line-height: 1.7;
        }
        
        /* Pricing Cards */
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
            margin-top: 60px;
        }
        
        .pricing-card {
            background: white;
            border-radius: 30px;
            padding: 50px 40px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.08);
            transition: all 0.4s;
            border: 3px solid transparent;
            position: relative;
        }
        
        .pricing-card.featured {
            border-color: var(--accent);
            transform: scale(1.05);
            box-shadow: 0 25px 70px rgba(156, 39, 176, 0.2);
        }
        
        .pricing-card.featured::before {
            content: 'MOST POPULAR';
            position: absolute;
            top: 25px;
            right: -35px;
            background: var(--accent);
            color: white;
            padding: 6px 45px;
            font-size: 11px;
            font-weight: 700;
            transform: rotate(45deg);
            letter-spacing: 0.5px;
        }
        
        .pricing-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 70px rgba(0,0,0,0.15);
        }
        
        .pricing-header {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .pricing-name {
            font-size: 24px;
            font-weight: 800;
            color: var(--primary);
            margin-bottom: 15px;
        }
        
        .pricing-price {
            font-size: 52px;
            font-weight: 900;
            color: var(--accent);
        }
        
        .pricing-price span {
            font-size: 18px;
            font-weight: 500;
            color: #64748b;
        }
        
        .pricing-features {
            list-style: none;
            margin: 30px 0;
        }
        
        .pricing-features li {
            padding: 15px 0;
            padding-left: 35px;
            position: relative;
            font-size: 16px;
            color: #64748b;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .pricing-features li:last-child {
            border-bottom: none;
        }
        
        .pricing-features li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
            font-size: 20px;
        }
        
        .pricing-cta {
            width: 100%;
            padding: 18px;
            border-radius: 35px;
            border: none;
            background: var(--gradient-2);
            color: white;
            font-weight: 700;
            font-size: 17px;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 30px;
        }
        
        .pricing-cta:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(156, 39, 176, 0.4);
        }
        
        /* Testimonial Section */
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
            margin-top: 60px;
        }
        
        .testimonial-card {
            background: white;
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            transition: all 0.3s;
        }
        
        .testimonial-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.12);
        }
        
        .testimonial-quote {
            font-size: 18px;
            line-height: 1.8;
            color: #2c3e50;
            margin-bottom: 25px;
            font-style: italic;
        }
        
        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .author-avatar {
            width: 60px;
            height: 60px;
            background: var(--gradient-2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            color: white;
        }
        
        .author-info h5 {
            font-size: 18px;
            color: var(--primary);
            margin-bottom: 5px;
        }
        
        .author-info p {
            font-size: 14px;
            color: #64748b;
        }
        
        /* Stats Section */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 40px;
            margin-top: 60px;
        }
        
        .stat-card {
            text-align: center;
            padding: 45px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 25px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s;
        }
        
        .stat-card:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(156, 39, 176, 0.2);
        }
        
        .stat-card-number {
            font-size: 56px;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 15px;
        }
        
        .stat-card-label {
            font-size: 18px;
            opacity: 0.95;
        }
        
        /* CTA Section */
        .cta-section {
            background: linear-gradient(135deg, #9c27b0 0%, #673ab7 100%);
            color: white;
            padding: 100px 40px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .cta-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: pulse 20s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1) rotate(0deg); }
            50% { transform: scale(1.2) rotate(180deg); }
        }
        
        .cta-content {
            position: relative;
            z-index: 1;
        }
        
        .cta-section h2 {
            font-size: 56px;
            margin-bottom: 25px;
            font-weight: 900;
        }
        
        .cta-section p {
            font-size: 24px;
            opacity: 0.95;
            margin-bottom: 50px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .cta-buttons {
            display: flex;
            gap: 25px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        .btn-large {
            padding: 22px 50px;
            font-size: 20px;
            border-radius: 40px;
        }
        
        .btn-white {
            background: white;
            color: var(--primary);
        }
        
        .btn-white:hover {
            background: var(--light);
            transform: translateY(-3px);
        }
        
        /* Footer */
        footer {
            background: #0f0820;
            color: white;
            padding: 80px 40px 40px;
        }
        
        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 60px;
            margin-bottom: 50px;
        }
        
        .footer-section h3 {
            color: var(--accent-light);
            margin-bottom: 25px;
            font-size: 20px;
        }
        
        .footer-section p {
            opacity: 0.85;
            line-height: 1.9;
            font-size: 15px;
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section li {
            margin-bottom: 15px;
        }
        
        .footer-section a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            transition: color 0.3s;
            font-size: 15px;
        }
        
        .footer-section a:hover {
            color: var(--accent-light);
        }
        
        .footer-bottom {
            text-align: center;
            padding-top: 40px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.7;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 25px;
        }
        
        .social-links a {
            width: 45px;
            height: 45px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }
        
        /* Responsive */
        @media (max-width: 1200px) {
            .hero .container {
                grid-template-columns: 1fr;
                gap: 60px;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
            
            .panels-grid,
            .pricing-grid,
            .testimonials-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .process-steps,
            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .process-steps::before {
                display: none;
            }
        }
        
        @media (max-width: 768px) {
            .hero {
                padding: 150px 30px 80px;
            }
            
            .hero-content h1 {
                font-size: 42px;
            }
            
            .hero-content .subtitle {
                font-size: 22px;
            }
            
            nav ul {
                display: none;
            }
            
            .panels-grid,
            .pricing-grid,
            .testimonials-grid,
            .process-steps,
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .section-header h2 {
                font-size: 38px;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
            }
        }
        
        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s;
        }
        
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav id="nav">
        <div class="container">
            <a href="#" class="logo">
                <div class="logo-icon">🧬</div>
                <span>Equi<strong>Genix</strong></span>
            </a>
            <ul>
                <li><a href="#services">Services</a></li>
                <li><a href="#panels">DNA Panels</a></li>
                <li><a href="#process">How It Works</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#science">Science</a></li>
            </ul>
            <a href="#contact" class="cta-nav">Order Test</a>
        </div>
    </nav>
    
    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-badge">🏆 Elite Equine Genetic Testing</div>
                <h1>Unlock Your Horse's <span>Genetic Potential</span></h1>
                <p class="subtitle">Performance Analysis • Pre-Purchase Screening • Breeding Optimization</p>
                <p class="description">
                    Advanced DNA testing and performance consulting for elite horses. Make data-driven decisions about training, breeding, nutrition, and purchases with our comprehensive genetic analysis.
                </p>
                
                <div class="hero-buttons">
                    <a href="#contact" class="btn-primary">Order Genetic Test</a>
                    <a href="#services" class="btn-secondary">Explore Services</a>
                </div>
                
                <div class="hero-stats">
                    <div class="stat-item">
                        <div class="stat-number">60+</div>
                        <div class="stat-label">Genetic Markers</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">18K+</div>
                        <div class="stat-label">Horses Tested</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">5-7</div>
                        <div class="stat-label">Day Turnaround</div>
                    </div>
                </div>
            </div>
            
            <div class="hero-visual">
                <div class="dna-visual">
                    🧬
                </div>
            </div>
        </div>
    </section>
    
    <!-- Services -->
    <section id="services" class="section section-light">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">OUR SERVICES</div>
                <h2>Comprehensive Genetic Solutions</h2>
                <p>From basic DNA testing to advanced performance analysis, we offer the most comprehensive equine genetic services in the industry</p>
            </div>
            
            <div class="services-grid fade-in">
                <div class="service-card">
                    <div class="service-icon">🧬</div>
                    <h3>Genetic Testing Coordination</h3>
                    <p class="service-tagline">Complete DNA analysis with expert interpretation</p>
                    <p>We coordinate comprehensive genetic testing through our in-house laboratory, analyzing 60+ markers for diseases, performance traits, color genetics, and nutritional optimization.</p>
                    <ul class="service-features">
                        <li>Parentage verification and registration</li>
                        <li>Disease risk screening (40+ conditions)</li>
                        <li>Performance trait analysis</li>
                        <li>Color and pattern genetics</li>
                        <li>Metabolic and nutrition markers</li>
                        <li>5-7 day turnaround time</li>
                    </ul>
                    <div class="service-price">
                        <span class="price-tag">$299<span>-$499</span></span>
                        <span style="color: #64748b; font-size: 14px;">Depends on panel</span>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">📊</div>
                    <h3>Performance Analysis</h3>
                    <p class="service-tagline">AI-powered performance potential predictions</p>
                    <p>Deep dive analysis combining genetic data, pedigree, conformation, and performance history to predict future success in specific disciplines.</p>
                    <ul class="service-features">
                        <li>Discipline-specific aptitude scoring</li>
                        <li>Training optimization recommendations</li>
                        <li>Injury risk assessment</li>
                        <li>Career longevity predictions</li>
                        <li>Competition readiness evaluation</li>
                        <li>Comprehensive written report</li>
                    </ul>
                    <div class="service-price">
                        <span class="price-tag">$2K<span>-$10K</span></span>
                        <span style="color: #64748b; font-size: 14px;">Custom analysis</span>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🔍</div>
                    <h3>Pre-Purchase Evaluations</h3>
                    <p class="service-tagline">Make confident buying decisions with genetic insights</p>
                    <p>Before you invest tens or hundreds of thousands in a horse, get a complete genetic evaluation to identify hidden risks and confirm performance potential.</p>
                    <ul class="service-features">
                        <li>Complete genetic health screening</li>
                        <li>Performance trait verification</li>
                        <li>Breeding value assessment</li>
                        <li>Hidden disease carrier detection</li>
                        <li>Investment risk analysis</li>
                        <li>48-72 hour rush available</li>
                    </ul>
                    <div class="service-price">
                        <span class="price-tag">$500<span>-$1,500</span></span>
                        <span style="color: #64748b; font-size: 14px;">Per evaluation</span>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🐴</div>
                    <h3>Breeding Optimization</h3>
                    <p class="service-tagline">Maximize breeding program success rates</p>
                    <p>Advanced genetic matching for breeding pairs, carrier screening, and foal outcome predictions to improve your breeding program ROI.</p>
                    <ul class="service-features">
                        <li>Stallion/mare compatibility analysis</li>
                        <li>Disease carrier screening</li>
                        <li>Foal trait predictions</li>
                        <li>Inbreeding coefficient calculation</li>
                        <li>Breeding program strategy</li>
                        <li>Multi-generation planning</li>
                    </ul>
                    <div class="service-price">
                        <span class="price-tag">$1K<span>-$5K</span></span>
                        <span style="color: #64748b; font-size: 14px;">Per pairing</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- DNA Panels -->
    <section id="panels" class="section section-gradient">
        <div class="container">
            <div class="section-header">
                <div class="section-badge" style="background: var(--gold); color: var(--primary);">DNA PANELS</div>
                <h2>Comprehensive Genetic Testing Panels</h2>
                <p>Our proprietary panels test for 60+ genetic markers across diseases, performance, and traits</p>
            </div>
            
            <div class="panels-grid fade-in">
                <div class="panel-card">
                    <div class="panel-icon">🏥</div>
                    <h4>Disease Panel</h4>
                    <p>Screen for 40+ hereditary diseases and conditions including PSSM, HYPP, HERDA, GBED, MH, and more.</p>
                    <div class="panel-tests">40+ disease markers tested</div>
                </div>
                
                <div class="panel-card">
                    <div class="panel-icon">⚡</div>
                    <h4>Performance Panel</h4>
                    <p>Analyze genetic markers for speed, endurance, jumping ability, temperament, and trainability.</p>
                    <div class="panel-tests">12+ performance traits</div>
                </div>
                
                <div class="panel-card">
                    <div class="panel-icon">🎨</div>
                    <h4>Color & Pattern Panel</h4>
                    <p>Complete color genetics including base colors, dilutions, white patterns, and breeding predictions.</p>
                    <div class="panel-tests">15+ color markers</div>
                </div>
                
                <div class="panel-card">
                    <div class="panel-icon">🌾</div>
                    <h4>Metabolic Panel</h4>
                    <p>Test for metabolic disorders, feed efficiency, vitamin absorption, and nutritional sensitivities.</p>
                    <div class="panel-tests">8+ metabolic markers</div>
                </div>
                
                <div class="panel-card">
                    <div class="panel-icon">👨‍👩‍👧</div>
                    <h4>Parentage Panel</h4>
                    <p>Verify parentage for registration, resolve disputed pedigrees, and confirm bloodlines.</p>
                    <div class="panel-tests">17+ STR markers</div>
                </div>
                
                <div class="panel-card">
                    <div class="panel-icon">🧠</div>
                    <h4>Custom Panel</h4>
                    <p>Build your own panel with specific markers for your breeding program or research needs.</p>
                    <div class="panel-tests">Your choice of markers</div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Process -->
    <section id="process" class="section section-white">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">HOW IT WORKS</div>
                <h2>Simple 4-Step Process</h2>
                <p>From sample collection to actionable insights in just 5-7 days</p>
            </div>
            
            <div class="process-steps fade-in">
                <div class="step-card">
                    <div class="step-number">1</div>
                    <h4>Order Your Test</h4>
                    <p>Choose your panel and order online or by phone. We'll ship your collection kit within 24 hours.</p>
                </div>
                
                <div class="step-card">
                    <div class="step-number">2</div>
                    <h4>Collect Sample</h4>
                    <p>Simple hair root collection (no blood draw needed). Follow easy instructions and return via prepaid mailer.</p>
                </div>
                
                <div class="step-card">
                    <div class="step-number">3</div>
                    <h4>Lab Analysis</h4>
                    <p>Our CLIA-certified lab extracts DNA and runs comprehensive testing on 60+ genetic markers.</p>
                </div>
                
                <div class="step-card">
                    <div class="step-number">4</div>
                    <h4>Get Results</h4>
                    <p>Receive detailed report with genetic findings, risk assessments, and personalized recommendations.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Pricing -->
    <section id="pricing" class="section section-light">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">PRICING</div>
                <h2>Transparent, Value-Based Pricing</h2>
                <p>Choose the package that fits your needs. All tests include expert interpretation and consultation.</p>
            </div>
            
            <div class="pricing-grid fade-in">
                <div class="pricing-card">
                    <div class="pricing-header">
                        <div class="pricing-name">Essential Panel</div>
                        <div class="pricing-price">$299</div>
                    </div>
                    <ul class="pricing-features">
                        <li>Parentage verification (17 markers)</li>
                        <li>Basic disease screening (20 diseases)</li>
                        <li>Color genetics (base + dilutions)</li>
                        <li>5-7 day turnaround</li>
                        <li>Written report</li>
                        <li>Email support</li>
                    </ul>
                    <button class="pricing-cta">Order Now</button>
                </div>
                
                <div class="pricing-card featured">
                    <div class="pricing-header">
                        <div class="pricing-name">Performance Panel</div>
                        <div class="pricing-price">$499</div>
                    </div>
                    <ul class="pricing-features">
                        <li>Everything in Essential</li>
                        <li>Full disease screening (40+ diseases)</li>
                        <li>Performance trait analysis</li>
                        <li>Metabolic markers</li>
                        <li>Nutrition recommendations</li>
                        <li>30-minute consultation call</li>
                        <li>Priority 5-day turnaround</li>
                    </ul>
                    <button class="pricing-cta">Order Now</button>
                </div>
                
                <div class="pricing-card">
                    <div class="pricing-header">
                        <div class="pricing-name">Elite Package</div>
                        <div class="pricing-price">$799</div>
                    </div>
                    <ul class="pricing-features">
                        <li>Everything in Performance</li>
                        <li>Advanced performance analysis</li>
                        <li>Breeding value assessment</li>
                        <li>Custom panel options</li>
                        <li>60-minute expert consultation</li>
                        <li>Lifetime database access</li>
                        <li>Rush 3-day turnaround available</li>
                    </ul>
                    <button class="pricing-cta">Order Now</button>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 60px;">
                <p style="font-size: 18px; color: #64748b; margin-bottom: 20px;"><strong>Add-Ons:</strong> Pre-Purchase Evaluation ($500-$1,500) • Performance Analysis ($2K-$10K) • Breeding Consultation ($1K-$5K)</p>
                <p style="font-size: 16px; color: #64748b;"><strong>Volume Discounts:</strong> 10+ horses: 15% off | 25+ horses: 25% off | Custom enterprise pricing available</p>
            </div>
        </div>
    </section>
    
    <!-- Science -->
    <section id="science" class="section section-dark">
        <div class="container">
            <div class="section-header">
                <div class="section-badge" style="background: var(--gold); color: var(--primary);">THE SCIENCE</div>
                <h2>Backed by Research & Data</h2>
                <p>Our proprietary algorithms are trained on the industry's largest equine genetic database</p>
            </div>
            
            <div class="stats-grid fade-in">
                <div class="stat-card">
                    <div class="stat-card-number">18,000+</div>
                    <div class="stat-card-label">Horses in Database</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">60+</div>
                    <div class="stat-card-label">Genetic Markers</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">75%+</div>
                    <div class="stat-card-label">Prediction Accuracy</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">5-7</div>
                    <div class="stat-card-label">Day Turnaround</div>
                </div>
            </div>
            
            <div style="max-width: 900px; margin: 80px auto 0; text-align: center;">
                <h3 style="font-size: 32px; margin-bottom: 25px;">Industry-Leading Laboratory</h3>
                <p style="font-size: 18px; line-height: 1.9; opacity: 0.9;">
                    Our in-house CLIA-certified laboratory uses next-generation sequencing technology to analyze over 60 genetic markers. We've partnered with leading universities and veterinary researchers to develop proprietary performance prediction algorithms trained on 18,000+ horses. Our database grows daily, continuously improving prediction accuracy.
                </p>
                <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; margin-top: 50px;">
                    <div style="padding: 30px; background: rgba(255,255,255,0.05); border-radius: 20px;">
                        <div style="font-size: 48px; margin-bottom: 15px;">🔬</div>
                        <h4 style="font-size: 18px; margin-bottom: 10px;">CLIA Certified</h4>
                        <p style="font-size: 14px; opacity: 0.8;">Clinical Laboratory Improvement Amendments certified facility</p>
                    </div>
                    <div style="padding: 30px; background: rgba(255,255,255,0.05); border-radius: 20px;">
                        <div style="font-size: 48px; margin-bottom: 15px;">🎓</div>
                        <h4 style="font-size: 18px; margin-bottom: 10px;">University Partnerships</h4>
                        <p style="font-size: 14px; opacity: 0.8;">Collaborations with UC Davis, Cornell, University of Florida</p>
                    </div>
                    <div style="padding: 30px; background: rgba(255,255,255,0.05); border-radius: 20px;">
                        <div style="font-size: 48px; margin-bottom: 15px;">🤖</div>
                        <h4 style="font-size: 18px; margin-bottom: 10px;">AI-Powered</h4>
                        <p style="font-size: 14px; opacity: 0.8;">Machine learning models continuously improving with new data</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Testimonials -->
    <section class="section section-white">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">TESTIMONIALS</div>
                <h2>Trusted by Elite Owners & Breeders</h2>
                <p>See what our customers say about EquiGenix genetic testing</p>
            </div>
            
            <div class="testimonials-grid fade-in">
                <div class="testimonial-card">
                    <p class="testimonial-quote">"The pre-purchase evaluation saved me from buying a $150K horse with a hidden PSSM carrier status. Worth every penny."</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">JM</div>
                        <div class="author-info">
                            <h5>Jennifer Martinez</h5>
                            <p>Show Jumper, Wellington FL</p>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-quote">"EquiGenix's breeding optimization helped us produce three championship foals in a row. The genetic matching is incredible."</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">RB</div>
                        <div class="author-info">
                            <h5>Robert Blackwell</h5>
                            <p>Breeding Farm Owner, Ocala FL</p>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-quote">"The performance analysis predicted my mare's dressage potential before her first show. She's now competing at Grand Prix level."</p>
                    <div class="testimonial-author">
                        <div class="author-avatar">SK</div>
                        <div class="author-info">
                            <h5>Sarah Kim</h5>
                            <p>Dressage Trainer, Lexington KY</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- CTA -->
    <section id="contact" class="cta-section">
        <div class="cta-content">
            <h2>Ready to Unlock Your Horse's Potential?</h2>
            <p>Order your genetic test today and discover what your horse's DNA reveals</p>
            
            <div class="cta-buttons">
                <a href="mailto:info@equigenix.com" class="btn-primary btn-large">Order Test Now</a>
                <a href="tel:+1234567890" class="btn-secondary btn-large btn-white">Call Us: (123) 456-7890</a>
            </div>
            
            <div style="margin-top: 60px;">
                <p style="font-size: 18px; opacity: 0.95;">Part of Equine Technology Platform</p>
                <p style="font-size: 16px; opacity: 0.85; margin-top: 10px;">Integrated with Horse Capital Nutrition • Equine Telehealth • Sire & Shield Insurance</p>
            </div>
        </div>
    </section>
    
    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>EquiGenix Performance Pro</h3>
                <p>Elite equine genetic testing and performance analysis. Unlock your horse's genetic potential with the most comprehensive DNA testing available.</p>
                <div class="social-links">
                    <a href="#">📘</a>
                    <a href="#">🐦</a>
                    <a href="#">📷</a>
                    <a href="#">💼</a>
                </div>
            </div>
            
            <div class="footer-section">
                <h3>Services</h3>
                <ul>
                    <li><a href="#services">Genetic Testing</a></li>
                    <li><a href="#services">Performance Analysis</a></li>
                    <li><a href="#services">Pre-Purchase Screening</a></li>
                    <li><a href="#services">Breeding Optimization</a></li>
                    <li><a href="#">DNA Database</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>Company</h3>
                <ul>
                    <li><a href="#">About Us</a></li>
                    <li><a href="#">Our Laboratory</a></li>
                    <li><a href="#">Research Partners</a></li>
                    <li><a href="#">Careers</a></li>
                    <li><a href="#">Contact</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>Resources</h3>
                <ul>
                    <li><a href="#">Genetic Guide</a></li>
                    <li><a href="#">Sample Collection</a></li>
                    <li><a href="#">FAQs</a></li>
                    <li><a href="#">Privacy Policy</a></li>
                    <li><a href="#">Terms of Service</a></li>
                </ul>
            </div>
        </div>
        
        <div class="footer-bottom">
            <p>&copy; 2025 EquiGenix Performance Pro by Ocala Innovation Partners</p>
            <p style="margin-top: 10px; font-size: 13px;">Part of Equine Technology Platform | CLIA-Certified Laboratory | All Rights Reserved</p>
        </div>
    </footer>
    
    <script>
        // Scroll effects
        window.addEventListener('scroll', () => {
            const nav = document.getElementById('nav');
            if (window.scrollY > 50) {
                nav.classList.add('scrolled');
            } else {
                nav.classList.remove('scrolled');
            }
            
            // Fade in animations
            const fadeElements = document.querySelectorAll('.fade-in');
            fadeElements.forEach(el => {
                const rect = el.getBoundingClientRect();
                if (rect.top < window.innerHeight * 0.8) {
                    el.classList.add('visible');
                }
            });
        });
        
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
        
        // Trigger initial fade-in check
        window.dispatchEvent(new Event('scroll'));
    </script>
</body>
</html>
