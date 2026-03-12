<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Papaplumbing - Trusted Local Plumber in North York, Toronto</title>
    
    <!-- Meta Tags for SEO -->
    <meta name="description" content="Papaplumbing provides fast, reliable plumbing services in North York, Toronto, Scarborough, Markham & Richmond Hill. 24/7 emergency service. Call now!">
    <meta name="keywords" content="plumber North York, Toronto plumbing services, emergency plumber Toronto, drain cleaning North York, water heater repair, leak repairs">
    <meta name="author" content="Papaplumbing">
    <meta name="geo.region" content="CA-ON">
    <meta name="geo.placename" content="North York, Toronto">
    <meta name="geo.position" content="43.7615;-79.4111">
    
    <!-- Open Graph Tags -->
    <meta property="og:title" content="Papaplumbing - Trusted Local Plumbing in North York">
    <meta property="og:description" content="Fast, reliable plumbing services for homes and businesses. 24/7 emergency service available.">
    <meta property="og:type" content="website">
    <meta property="og:locale" content="en_CA">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        /* Reset & Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        :root {
            --primary-blue: #0066b3;
            --secondary-blue: #004b8f;
            --light-blue: #e6f3ff;
            --accent-blue: #2b8cff;
            --white: #ffffff;
            --off-white: #f8fafc;
            --gray-100: #f1f5f9;
            --gray-200: #e2e8f0;
            --gray-300: #cbd5e1;
            --gray-600: #475569;
            --gray-700: #334155;
            --gray-800: #1e293b;
            --gray-900: #0f172a;
            --shadow-sm: 0 2px 4px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
            --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
            --shadow-card: 0 4px 20px rgba(0,102,179,0.08);
            --border-radius: 16px;
            --border-radius-sm: 8px;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            color: var(--gray-800);
            line-height: 1.5;
            background-color: var(--white);
            overflow-x: hidden;
        }
        
        /* Typography */
        h1, h2, h3, h4 {
            font-weight: 700;
            line-height: 1.2;
            letter-spacing: -0.02em;
        }
        
        h1 {
            font-size: clamp(2.5rem, 8vw, 3.5rem);
            font-weight: 800;
            margin-bottom: 1rem;
            color: var(--gray-900);
        }
        
        h2 {
            font-size: clamp(2rem, 6vw, 2.5rem);
            margin-bottom: 1.5rem;
            color: var(--gray-900);
        }
        
        h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }
        
        p {
            color: var(--gray-600);
            font-size: 1.125rem;
            margin-bottom: 1.5rem;
        }
        
        /* Container */
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }
        
        /* Navigation */
        .navbar {
            background: var(--white);
            box-shadow: var(--shadow-sm);
            position: sticky;
            top: 0;
            z-index: 1000;
            padding: 0.75rem 0;
        }
        
        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
        }
        
        .logo {
            font-size: 1.75rem;
            font-weight: 800;
            color: var(--primary-blue);
            text-decoration: none;
            letter-spacing: -0.02em;
        }
        
        .logo span {
            color: var(--gray-900);
            font-weight: 400;
        }
        
        .nav-menu {
            display: flex;
            gap: 2rem;
            list-style: none;
        }
        
        .nav-menu a {
            text-decoration: none;
            color: var(--gray-700);
            font-weight: 600;
            font-size: 1rem;
            transition: color 0.2s;
        }
        
        .nav-menu a:hover,
        .nav-menu a.active {
            color: var(--primary-blue);
        }
        
        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            background: none;
            border: none;
            color: var(--primary-blue);
            cursor: pointer;
        }
        
        /* Buttons */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.125rem;
            text-decoration: none;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            line-height: 1;
        }
        
        .btn-primary {
            background: var(--primary-blue);
            color: var(--white);
            box-shadow: 0 4px 12px rgba(0,102,179,0.3);
        }
        
        .btn-primary:hover {
            background: var(--secondary-blue);
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(0,102,179,0.4);
        }
        
        .btn-outline {
            background: transparent;
            color: var(--primary-blue);
            border: 2px solid var(--primary-blue);
        }
        
        .btn-outline:hover {
            background: var(--light-blue);
            transform: translateY(-2px);
        }
        
        .btn-large {
            padding: 1.25rem 2.5rem;
            font-size: 1.25rem;
        }
        
        /* Phone Number Badge */
        .phone-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.75rem;
            background: var(--light-blue);
            padding: 0.75rem 1.5rem;
            border-radius: 50px;
            color: var(--primary-blue);
            font-weight: 700;
            font-size: 1.25rem;
            text-decoration: none;
            transition: all 0.2s;
        }
        
        .phone-badge i {
            font-size: 1.25rem;
        }
        
        .phone-badge:hover {
            background: var(--primary-blue);
            color: var(--white);
        }
        
        /* Hero Section */
        .hero {
            padding: 3rem 0 4rem;
            background: linear-gradient(135deg, var(--white) 0%, var(--light-blue) 100%);
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }
        
        .hero-phone {
            margin: 1.5rem 0;
        }
        
        .hero-phone a {
            font-size: 2rem;
            font-weight: 800;
            color: var(--gray-900);
            text-decoration: none;
        }
        
        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 2rem;
        }
        
        /* Cards */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }
        
        .card {
            background: var(--white);
            border-radius: var(--border-radius);
            padding: 2rem 1.5rem;
            box-shadow: var(--shadow-card);
            transition: transform 0.3s, box-shadow 0.3s;
            border: 1px solid var(--gray-200);
        }
        
        .card:hover {
            transform: translateY(-4px);
            box-shadow: var(--shadow-lg);
        }
        
        .card-icon {
            width: 64px;
            height: 64px;
            background: var(--light-blue);
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1.5rem;
        }
        
        .card-icon i {
            font-size: 2rem;
            color: var(--primary-blue);
        }
        
        .card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.75rem;
        }
        
        .card p {
            font-size: 1rem;
            margin-bottom: 1.25rem;
            color: var(--gray-600);
        }
        
        .card-link {
            color: var(--primary-blue);
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .card-link:hover {
            gap: 0.75rem;
        }
        
        /* Feature Items */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }
        
        .feature-item {
            text-align: center;
            padding: 1.5rem;
        }
        
        .feature-icon {
            width: 56px;
            height: 56px;
            background: var(--light-blue);
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
        }
        
        .feature-icon i {
            font-size: 1.75rem;
            color: var(--primary-blue);
        }
        
        .feature-item h4 {
            font-size: 1.125rem;
            margin-bottom: 0.5rem;
        }
        
        .feature-item p {
            font-size: 0.95rem;
            margin-bottom: 0;
        }
        
        /* Trust Badges */
        .trust-badges {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            justify-content: center;
            margin: 2rem 0;
        }
        
        .trust-badge {
            background: var(--white);
            padding: 0.75rem 1.5rem;
            border-radius: 50px;
            box-shadow: var(--shadow-sm);
            border: 1px solid var(--gray-200);
            display: flex;
            align-items: center;
            gap: 0.75rem;
            font-weight: 600;
        }
        
        .trust-badge i {
            color: var(--primary-blue);
        }
        
        /* Service Areas */
        .areas-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
            margin: 1.5rem 0;
        }
        
        .area-item {
            background: var(--light-blue);
            padding: 0.75rem 1rem;
            border-radius: 50px;
            text-align: center;
            font-weight: 600;
            color: var(--primary-blue);
        }
        
        /* Reviews */
        .reviews-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }
        
        .review-card {
            background: var(--white);
            border-radius: var(--border-radius);
            padding: 1.5rem;
            box-shadow: var(--shadow-card);
            border: 1px solid var(--gray-200);
        }
        
        .stars {
            color: #ffb800;
            margin-bottom: 1rem;
        }
        
        .review-text {
            font-size: 1rem;
            font-style: italic;
            margin-bottom: 1rem;
            color: var(--gray-700);
        }
        
        .reviewer {
            font-weight: 700;
            color: var(--gray-900);
        }
        
        /* CTA Banner */
        .cta-banner {
            background: linear-gradient(135deg, var(--primary-blue), var(--secondary-blue));
            border-radius: var(--border-radius);
            padding: 3rem 2rem;
            text-align: center;
            color: var(--white);
            margin: 3rem 0;
        }
        
        .cta-banner h2 {
            color: var(--white);
            margin-bottom: 1rem;
        }
        
        .cta-banner .phone-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--white);
            text-decoration: none;
            display: inline-block;
            margin: 1rem 0;
        }
        
        .cta-banner .btn {
            background: var(--white);
            color: var(--primary-blue);
        }
        
        .cta-banner .btn:hover {
            background: var(--light-blue);
        }
        
        /* Contact Form */
        .contact-form {
            background: var(--white);
            border-radius: var(--border-radius);
            padding: 2rem;
            box-shadow: var(--shadow-card);
            border: 1px solid var(--gray-200);
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--gray-700);
        }
        
        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid var(--gray-200);
            border-radius: var(--border-radius-sm);
            font-size: 1rem;
            font-family: inherit;
            transition: border-color 0.2s;
        }
        
        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-blue);
        }
        
        .form-group textarea {
            min-height: 120px;
            resize: vertical;
        }
        
        /* Map */
        .map-container {
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow-card);
            margin: 2rem 0;
        }
        
        .map-placeholder {
            background: var(--gray-200);
            height: 300px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gray-600);
        }
        
        /* Footer */
        .footer {
            background: var(--gray-900);
            color: var(--white);
            padding: 3rem 0 1.5rem;
            margin-top: 4rem;
        }
        
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer h4 {
            color: var(--white);
            margin-bottom: 1.5rem;
        }
        
        .footer p,
        .footer a {
            color: var(--gray-300);
            text-decoration: none;
            line-height: 2;
        }
        
        .footer a:hover {
            color: var(--white);
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }
        
        .social-links a {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.2s;
        }
        
        .social-links a:hover {
            background: var(--primary-blue);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: var(--gray-400);
            font-size: 0.95rem;
        }
        
        /* Mobile Responsive */
        @media (max-width: 768px) {
            .mobile-menu-btn {
                display: block;
            }
            
            .nav-menu {
                display: none;
                width: 100%;
                flex-direction: column;
                gap: 1rem;
                padding: 1rem 0;
            }
            
            .nav-menu.active {
                display: flex;
            }
            
            .hero-buttons {
                flex-direction: column;
            }
            
            .btn {
                width: 100%;
            }
            
            .phone-badge {
                width: 100%;
                justify-content: center;
            }
            
            h1 {
                font-size: 2.5rem;
            }
            
            .hero-phone a {
                font-size: 1.5rem;
            }
            
            .cta-banner .phone-number {
                font-size: 1.75rem;
            }
        }
        
        /* Emergency Banner */
        .emergency-banner {
            background: #dc2626;
            color: white;
            text-align: center;
            padding: 0.75rem;
            font-weight: 600;
            position: sticky;
            top: 0;
            z-index: 1001;
        }
        
        .emergency-banner a {
            color: white;
            text-decoration: underline;
            font-weight: 700;
        }
        
        /* Section Spacing */
        section {
            padding: 4rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }
        
        .section-title p {
            max-width: 600px;
            margin: 0 auto;
        }
        
        /* Breadcrumbs */
        .breadcrumbs {
            padding: 1rem 0;
            background: var(--off-white);
        }
        
        .breadcrumbs a {
            color: var(--primary-blue);
            text-decoration: none;
        }
        
        .breadcrumbs span {
            color: var(--gray-600);
        }
        
        /* Page Header */
        .page-header {
            background: var(--light-blue);
            padding: 3rem 0;
            text-align: center;
        }
    </style>
</head>
<body>
    <!-- Emergency Banner -->
    <div class="emergency-banner">
        <i class="fas fa-exclamation-triangle"></i> 
        24/7 Emergency Service Available - Call Now: <a href="tel:647-909-0009">647-909-0009</a>
    </div>

    <!-- Navigation -->
    <nav class="navbar">
        <div class="container nav-container">
            <a href="index.html" class="logo">Papa<span>plumbing</span></a>
            
            <button class="mobile-menu-btn" onclick="toggleMenu()">
                <i class="fas fa-bars"></i>
            </button>
            
            <ul class="nav-menu" id="navMenu">
                <li><a href="index.html" class="active">Home</a></li>
                <li><a href="about.html">About</a></li>
                <li><a href="services.html">Services</a></li>
                <li><a href="service-areas.html">Service Areas</a></li>
                <li><a href="reviews.html">Reviews</a></li>
                <li><a href="contact.html">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- HOME PAGE -->
    <main>
        <!-- Hero Section -->
        <section class="hero">
            <div class="container">
                <div class="hero-content">
                    <h1>Trusted Local Plumbing in North York</h1>
                    <p class="hero-subhead">Fast, reliable plumbing services for homes and businesses. Available 24/7 for emergencies.</p>
                    
                    <div class="hero-phone">
                        <a href="tel:647-909-0009" class="phone-badge">
                            <i class="fas fa-phone-alt"></i> 647-909-0009
                        </a>
                    </div>
                    
                    <div class="hero-buttons">
                        <a href="tel:647-909-0009" class="btn btn-primary">
                            <i class="fas fa-phone-alt"></i> Call Now
                        </a>
                        <a href="contact.html" class="btn btn-outline">
                            <i class="fas fa-calendar-check"></i> Request Service
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Trust Badges -->
        <section style="padding: 2rem 0;">
            <div class="container">
                <div class="trust-badges">
                    <span class="trust-badge"><i class="fas fa-check-circle"></i> Licensed & Insured</span>
                    <span class="trust-badge"><i class="fas fa-truck"></i> Fast Response</span>
                    <span class="trust-badge"><i class="fas fa-dollar-sign"></i> Fair Pricing</span>
                    <span class="trust-badge"><i class="fas fa-star"></i> 5-Star Service</span>
                </div>
            </div>
        </section>

        <!-- Why Choose Us -->
        <section>
            <div class="container">
                <div class="section-title">
                    <h2>Why Choose Papaplumbing?</h2>
                    <p>We're your trusted local plumbing experts in North York and surrounding areas.</p>
                </div>
                
                <div class="features-grid">
                    <div class="feature-item">
                        <div class="feature-icon">
                            <i class="fas fa-clock"></i>
                        </div>
                        <h4>Fast Response Times</h4>
                        <p>Quick arrival within 60 minutes for emergencies</p>
                    </div>
                    
                    <div class="feature-item">
                        <div class="feature-icon">
                            <i class="fas fa-wallet"></i>
                        </div>
                        <h4>Affordable Pricing</h4>
                        <p>Fair, transparent rates with no hidden fees</p>
                    </div>
                    
                    <div class="feature-item">
                        <div class="feature-icon">
                            <i class="fas fa-id-card"></i>
                        </div>
                        <h4>Licensed Professionals</h4>
                        <p>Fully certified and experienced plumbers</p>
                    </div>
                    
                    <div class="feature-item">
                        <div class="feature-icon">
                            <i class="fas fa-handshake"></i>
                        </div>
                        <h4>Reliable Service</h4>
                        <p>Guaranteed workmanship on every job</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Services Overview -->
        <section style="background: var(--off-white);">
            <div class="container">
                <div class="section-title">
                    <h2>Our Plumbing Services</h2>
                    <p>Professional solutions for all your plumbing needs</p>
                </div>
                
                <div class="cards-grid">
                    <!-- Emergency Plumbing -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-exclamation-circle"></i>
                        </div>
                        <h3>Emergency Plumbing</h3>
                        <p>24/7 emergency response for burst pipes, severe leaks, and urgent plumbing issues.</p>
                        <a href="services.html#emergency" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                    
                    <!-- Drain Cleaning -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-water"></i>
                        </div>
                        <h3>Drain Cleaning</h3>
                        <p>Professional drain clearing and cleaning to fix clogs and slow drains.</p>
                        <a href="services.html#drain" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                    
                    <!-- Leak Repairs -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-tint"></i>
                        </div>
                        <h3>Leak Repairs</h3>
                        <p>Fast detection and repair of water leaks in pipes, faucets, and fixtures.</p>
                        <a href="services.html#leak" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                    
                    <!-- Pipe Installation -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-wrench"></i>
                        </div>
                        <h3>Pipe Installation</h3>
                        <p>Quality pipe installation, repiping, and replacement services.</p>
                        <a href="services.html#pipe" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                    
                    <!-- Water Heater Repair -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-temperature-high"></i>
                        </div>
                        <h3>Water Heater Repair</h3>
                        <p>Repair and installation of all types of water heaters.</p>
                        <a href="services.html#water-heater" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                    
                    <!-- Bathroom & Kitchen -->
                    <div class="card">
                        <div class="card-icon">
                            <i class="fas fa-sink"></i>
                        </div>
                        <h3>Bathroom & Kitchen</h3>
                        <p>Complete plumbing for kitchens and bathrooms.</p>
                        <a href="services.html#kitchen-bath" class="card-link">Learn More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Service Areas -->
        <section>
            <div class="container">
                <div class="section-title">
                    <h2>We Serve These Areas</h2>
                    <p>Proudly serving homes and businesses across the GTA</p>
                </div>
                
                <div class="areas-grid">
                    <div class="area-item"><i class="fas fa-map-marker-alt"></i> North York</div>
                    <div class="area-item"><i class="fas fa-map-marker-alt"></i> Toronto</div>
                    <div class="area-item"><i class="fas fa-map-marker-alt"></i> Scarborough</div>
                    <div class="area-item"><i class="fas fa-map-marker-alt"></i> Markham</div>
                    <div class="area-item"><i class="fas fa-map-marker-alt"></i> Richmond Hill</div>
                </div>
                
                <p style="text-align: center; max-width: 700px; margin: 2rem auto 0;">
                    We provide fast, reliable plumbing services to homes and businesses throughout North York, Toronto, Scarborough, Markham, and Richmond Hill. No matter where you are in these areas, we'll get to you quickly.
                </p>
            </div>
        </section>

        <!-- Customer Reviews -->
        <section style="background: var(--off-white);">
            <div class="container">
                <div class="section-title">
                    <h2>What Our Customers Say</h2>
                    <p>Trusted by homeowners and businesses across Toronto</p>
                </div>
                
                <div class="reviews-grid">
                    <div class="review-card">
                        <div class="stars">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p class="review-text">"Fast and professional service. Fixed our leak the same day. Very happy with their work!"</p>
                        <p class="reviewer">- Michael Chen, North York</p>
                    </div>
                    
                    <div class="review-card">
                        <div class="stars">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p class="review-text">"Very honest pricing and great work. They fixed our drain quickly and explained everything."</p>
                        <p class="reviewer">- Sarah Thompson, Toronto</p>
                    </div>
                    
                    <div class="review-card">
                        <div class="stars">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p class="review-text">"Reliable plumber. Showed up on time and fixed our water heater. Highly recommend."</p>
                        <p class="reviewer">- David Miller, Scarborough</p>
                    </div>
                </div>
                
                <div style="text-align: center; margin-top: 2rem;">
                    <a href="reviews.html" class="btn btn-outline">Read More Reviews</a>
                </div>
            </div>
        </section>

        <!-- CTA Banner -->
        <section style="padding: 2rem 0;">
            <div class="container">
                <div class="cta-banner">
                    <h2>Need Plumbing Help?</h2>
                    <p>Available 24/7 for emergencies. Fast response to North York and surrounding areas.</p>
                    <a href="tel:647-909-0009" class="phone-number">
                        <i class="fas fa-phone-alt"></i> 647-909-0009
                    </a>
                    <div style="margin-top: 1.5rem;">
                        <a href="contact.html" class="btn btn-primary btn-large">
                            <i class="fas fa-calendar-check"></i> Request Service
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ABOUT PAGE (Hidden by default, shown when navigating) -->
    <div id="about-page" style="display: none;">
        <div class="page-header">
            <div class="container">
                <h1>About Papaplumbing</h1>
                <p>Your trusted local plumbing experts in North York</p>
            </div>
        </div>
        
        <section>
            <div class="container">
                <div class="cards-grid" style="grid-template-columns: 1fr 1fr;">
                    <div>
                        <h2>Our Story</h2>
                        <p>Papaplumbing is a family-owned and operated plumbing business serving North York and the Greater Toronto Area. Founded with a simple mission: to provide honest, reliable plumbing services at fair prices.</p>
                        <p>We understand that plumbing issues can be stressful and disruptive. That's why we focus on fast response times, clear communication, and quality workmanship on every job.</p>
                        
                        <div style="margin-top: 2rem;">
                            <div class="feature-item" style="text-align: left;">
                                <div class="feature-icon" style="margin: 0 0 1rem 0;">
                                    <i class="fas fa-medal"></i>
                                </div>
                                <h4>10+ Years Experience</h4>
                                <p>Licensed plumbers with decades of combined experience</p>
                            </div>
                        </div>
                    </div>
                    
                    <div>
                        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100%25' height='300' viewBox='0 0 800 600'%3E%3Crect width='800' height='600' fill='%23e6f3ff'/%3E%3Ctext x='50%25' y='50%25' font-family='Arial' font-size='24' fill='%230066b3' text-anchor='middle' dy='.3em'%3ETeam Photo Placeholder%3C/text%3E%3C/svg%3E" alt="Papaplumbing team" style="width: 100%; border-radius: 16px; box-shadow: var(--shadow-lg);">
                    </div>
                </div>
                
                <div style="margin-top: 3rem;">
                    <h3>Why North York Trusts Us</h3>
                    <div class="features-grid" style="grid-template-columns: repeat(3, 1fr);">
                        <div class="feature-item">
                            <i class="fas fa-check-circle" style="color: var(--primary-blue); font-size: 2rem; margin-bottom: 1rem;"></i>
                            <h4>Local Knowledge</h4>
                            <p>We know North York's plumbing systems and common issues</p>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-shield-alt" style="color: var(--primary-blue); font-size: 2rem; margin-bottom: 1rem;"></i>
                            <h4>Fully Licensed</h4>
                            <p>All plumbers are certified and background checked</p>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-heart" style="color: var(--primary-blue); font-size: 2rem; margin-bottom: 1rem;"></i>
                            <h4>Community Focused</h4>
                            <p>Proud to serve our local neighbors and businesses</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- CONTACT PAGE (Hidden by default) -->
    <div id="contact-page" style="display: none;">
        <div class="page-header">
            <div class="container">
                <h1>Contact Us</h1>
                <p>Get in touch for fast, reliable plumbing service</p>
            </div>
        </div>
        
        <section>
            <div class="container">
                <div class="cards-grid" style="grid-template-columns: 1fr 1fr;">
                    <div>
                        <h2>Contact Information</h2>
                        
                        <div style="margin: 2rem 0;">
                            <div style="display: flex; align-items: center; gap: 1rem; margin-bottom: 1.5rem;">
                                <div class="feature-icon" style="margin: 0;">
                                    <i class="fas fa-phone-alt"></i>
                                </div>
                                <div>
                                    <h4>Call Us</h4>
                                    <a href="tel:647-909-0009" style="color: var(--primary-blue); font-size: 1.25rem; font-weight: 700; text-decoration: none;">647-909-0009</a>
                                    <p>Available 24/7 for emergencies</p>
                                </div>
                            </div>
                            
                            <div style="display: flex; align-items: center; gap: 1rem; margin-bottom: 1.5rem;">
                                <div class="feature-icon" style="margin: 0;">
                                    <i class="fas fa-envelope"></i>
                                </div>
                                <div>
                                    <h4>Email</h4>
                                    <a href="mailto:info@papaplumbing.ca" style="color: var(--primary-blue); text-decoration: none;">info@papaplumbing.ca</a>
                                </div>
                            </div>
                            
                            <div style="display: flex; align-items: center; gap: 1rem; margin-bottom: 1.5rem;">
                                <div class="feature-icon" style="margin: 0;">
                                    <i class="fas fa-map-marker-alt"></i>
                                </div>
                                <div>
                                    <h4>Service Area</h4>
                                    <p>Serving North York, Toronto, Scarborough, Markham & Richmond Hill</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="map-container">
                            <div class="map-placeholder">
                                <i class="fas fa-map" style="font-size: 3rem; margin-right: 1rem;"></i>
                                Google Maps - North York, Toronto Area
                            </div>
                        </div>
                    </div>
                    
                    <div>
                        <h2>Request Service</h2>
                        <p>Fill out the form and we'll get back to you within 30 minutes.</p>
                        
                        <form class="contact-form">
                            <div class="form-group">
                                <label for="name">Full Name *</label>
                                <input type="text" id="name" name="name" required>
                            </div>
                            
                            <div class="form-group">
                                <label for="phone">Phone Number *</label>
                                <input type="tel" id="phone" name="phone" required>
                            </div>
                            
                            <div class="form-group">
                                <label for="email">Email</label>
                                <input type="email" id="email" name="email">
                            </div>
                            
                            <div class="form-group">
                                <label for="service">Service Needed *</label>
                                <select id="service" name="service" required>
                                    <option value="">Select a service</option>
                                    <option value="emergency">Emergency Plumbing</option>
                                    <option value="leak">Leak Repair</option>
                                    <option value="drain">Drain Cleaning</option>
                                    <option value="pipe">Pipe Installation</option>
                                    <option value="water-heater">Water Heater</option>
                                    <option value="other">Other</option>
                                </select>
                            </div>
                            
                            <div class="form-group">
                                <label for="message">Message *</label>
                                <textarea id="message" name="message" required></textarea>
                            </div>
                            
                            <button type="submit" class="btn btn-primary" style="width: 100%;">
                                <i class="fas fa-paper-plane"></i> Request Service
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-grid">
                <div>
                    <h4>Papaplumbing</h4>
                    <p>Trusted local plumbing serving North York and the GTA. Fast, reliable, and affordable.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
                
                <div>
                    <h4>Quick Links</h4>
                    <p><a href="index.html">Home</a></p>
                    <p><a href="about.html">About</a></p>
                    <p><a href="services.html">Services</a></p>
                    <p><a href="service-areas.html">Service Areas</a></p>
                </div>
                
                <div>
                    <h4>Services</h4>
                    <p><a href="services.html#emergency">Emergency Plumbing</a></p>
                    <p><a href="services.html#drain">Drain Cleaning</a></p>
                    <p><a href="services.html#leak">Leak Repairs</a></p>
                    <p><a href="services.html#pipe">Pipe Installation</a></p>
                    <p><a href="services.html#water-heater">Water Heater Repair</a></p>
                </div>
                
                <div>
                    <h4>Contact</h4>
                    <p><i class="fas fa-phone"></i> <a href="tel:647-909-0009">647-909-0009</a></p>
                    <p><i class="fas fa-envelope"></i> <a href="mailto:info@papaplumbing.ca">info@papaplumbing.ca</a></p>
                    <p><i class="fas fa-map-marker-alt"></i> North York, Toronto, ON</p>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2024 Papaplumbing. All rights reserved. Licensed and insured plumber in North York, Toronto.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        function toggleMenu() {
            const menu = document.getElementById('navMenu');
            menu.classList.toggle('active');
        }
        
        // Simple navigation simulation (for demo purposes)
        document.querySelectorAll('.nav-menu a').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Remove active class from all links
                document.querySelectorAll('.nav-menu a').forEach(l => l.classList.remove('active'));
                
                // Add active class to clicked link
                this.classList.add('active');
                
                // Hide all pages
                document.querySelector('main').style.display = 'none';
                document.getElementById('about-page').style.display = 'none';
                document.getElementById('contact-page').style.display = 'none';
                
                // Show appropriate page
                const href = this.getAttribute('href');
                if (href === 'about.html') {
                    document.getElementById('about-page').style.display = 'block';
                } else if (href === 'contact.html') {
                    document.getElementById('contact-page').style.display = 'block';
                } else {
                    document.querySelector('main').style.display = 'block';
                }
                
                // Close mobile menu
                document.getElementById('navMenu').classList.remove('active');
                
                // Scroll to top
                window.scrollTo(0, 0);
            });
        });
        
        // Close menu when clicking outside (for mobile)
        document.addEventListener('click', function(e) {
            const menu = document.getElementById('navMenu');
            const btn = document.querySelector('.mobile-menu-btn');
            
            if (!menu.contains(e.target) && !btn.contains(e.target) && menu.classList.contains('active')) {
                menu.classList.remove('active');
            }
        });
    </script>
</body>
</html>
