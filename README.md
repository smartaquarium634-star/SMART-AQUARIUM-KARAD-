<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Aqua Cart | Premium Aquarium Online Store</title>
    <meta name="description" content="Premium quality live fishes, filters, premium food, and high-end accessories.">
    
    <meta property="og:title" content="Smart Aqua Cart | Premium Aquarium Store">
    <meta property="og:description" content="Premium quality fishes and accessories in Karad, Maharashtra.">
    <meta property="og:type" content="website">
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --bg-base: #070c14;
            --bg-surface: rgba(15, 23, 42, 0.6);
            --bg-card: rgba(30, 41, 59, 0.4);
            --border-glass: rgba(255, 255, 255, 0.08);
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --text-muted: #64748b;
            --accent: #00f0ff;
            --accent-gradient: linear-gradient(135deg, #00f0ff 0%, #0072ff 100%);
            --emerald: #10b981;
            --rose: #f43f5e;
            --blur: 16px;
            --radius-sm: 8px;
            --radius-md: 14px;
            --radius-lg: 24px;
            --font: 'Plus Jakarta Sans', sans-serif;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* Alternate Theme Scopes */
        [data-theme="light"] {
            --bg-base: #f8fafc;
            --bg-surface: rgba(255, 255, 255, 0.7);
            --bg-card: rgba(241, 245, 249, 0.8);
            --border-glass: rgba(15, 23, 42, 0.08);
            --text-primary: #0f172a;
            --text-secondary: #475569;
            --text-muted: #94a3b8;
            --accent: #0072ff;
            --accent-gradient: linear-gradient(135deg, #0072ff 0%, #00d4ff 100%);
        }

        [data-theme="emerald"] {
            --bg-base: #040d0a;
            --bg-surface: rgba(11, 37, 26, 0.6);
            --bg-card: rgba(16, 49, 36, 0.4);
            --border-glass: rgba(16, 185, 129, 0.15);
            --text-primary: #f0fdf4;
            --text-secondary: #a7f3d0;
            --accent: #10b981;
            --accent-gradient: linear-gradient(135deg, #10b981 0%, #059669 100%);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: var(--font);
            scroll-behavior: smooth;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-base);
            color: var(--text-primary);
            overflow-x: hidden;
            transition: background-color 0.4s ease, color 0.4s ease;
        }

        /* Glassmorphism Global Layer Utilities */
        .glass-panel {
            background: var(--bg-surface);
            backdrop-filter: blur(var(--blur));
            -webkit-backdrop-filter: blur(var(--blur));
            border: 1px solid var(--border-glass);
        }

        /* Layout Framework */
        header {
            position: sticky;
            top: 0;
            z-index: 100;
            width: 100%;
            height: 75px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 5%;
            transition: var(--transition);
        }

        header.scrolled {
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            background: rgba(7, 12, 20, 0.85);
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            user-select: none;
        }

        .logo-icon {
            font-size: 1.8rem;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: pulse-glow 2s infinite ease-in-out;
        }

        .logo-text h1 {
            font-size: 1.3rem;
            font-weight: 700;
            letter-spacing: -0.5px;
        }

        .logo-text span {
            font-size: 0.7rem;
            color: var(--text-secondary);
            display: block;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .nav-btn {
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.2rem;
            cursor: pointer;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
            position: relative;
        }

        .nav-btn:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateY(-2px);
        }

        .badge {
            position: absolute;
            top: 2px;
            right: 2px;
            background: var(--accent-gradient);
            color: #000;
            font-size: 0.65rem;
            font-weight: 700;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Hero Structural Layout */
        .hero {
            padding: 120px 5% 60px 5%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            min-height: 75vh;
            position: relative;
            gap: 40px;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -10%;
            right: -10%;
            width: 50vw;
            height: 50vw;
            background: radial-gradient(circle, rgba(0, 240, 255, 0.1) 0%, transparent 70%);
            z-index: -1;
            pointer-events: none;
        }

        .hero-content {
            max-width: 600px;
        }

        .hero-badge {
            background: rgba(0, 240, 255, 0.1);
            border: 1px solid rgba(0, 240, 255, 0.2);
            color: var(--accent);
            padding: 6px 16px;
            border-radius: 30px;
            font-size: 0.85rem;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 20px;
        }

        .hero-content h2 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 20px;
            letter-spacing: -1px;
        }

        .hero-content h2 span {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-content p {
            color: var(--text-secondary);
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 35px;
        }

        .hero-buttons {
            display: flex;
            gap: 15px;
        }

        .btn {
            padding: 14px 28px;
            border-radius: var(--radius-md);
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: none;
            text-decoration: none;
        }

        .btn-primary {
            background: var(--accent-gradient);
            color: #070c14;
            box-shadow: 0 4px 20px rgba(0, 240, 255, 0.25);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 30px rgba(0, 240, 255, 0.4);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-primary);
            border: 1px solid var(--border-glass);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateY(-3px);
        }

        .hero-banner-container {
            width: 45%;
            height: 400px;
            border-radius: var(--radius-lg);
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
            border: 1px solid var(--border-glass);
        }

        .hero-banner-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        /* Controls Section */
        .store-controls {
            padding: 40px 5% 20px 5%;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .search-bar-wrap {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin: 0 auto;
        }

        .search-bar-wrap i {
            position: absolute;
            left: 18px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
        }

        .search-input {
            width: 100%;
            padding: 14px 14px 14px 50px;
            border-radius: var(--radius-md);
            border: 1px solid var(--border-glass);
            background: rgba(255,255,255,0.03);
            color: var(--text-primary);
            font-size: 0.95rem;
            outline: none;
            transition: var(--transition);
        }

        .search-input:focus {
            border-color: var(--accent);
            background: rgba(255,255,255,0.06);
            box-shadow: 0 0 15px rgba(0,240,255,0.1);
        }

        .categories-scroller {
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding: 5px 0 15px 0;
            justify-content: center;
        }

        .categories-scroller::-webkit-scrollbar {
            height: 4px;
        }

        .categories-scroller::-webkit-scrollbar-thumb {
            background: var(--border-glass);
            border-radius: 2px;
        }

        .category-pill {
            padding: 8px 18px;
            border-radius: 30px;
            background: rgba(255,255,255,0.03);
            border: 1px solid var(--border-glass);
            color: var(--text-secondary);
            font-size: 0.85rem;
            font-weight: 500;
            cursor: pointer;
            white-space: nowrap;
            transition: var(--transition);
        }

        .category-pill:hover, .category-pill.active {
            background: var(--accent-gradient);
            color: #070c14;
            border-color: transparent;
            font-weight: 600;
            transform: translateY(-1px);
        }

        /* Products Grid UI Modules */
        .catalog-section {
            padding: 20px 5% 60px 5%;
        }

        .section-title {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 25px;
        }

        .product-card {
            border-radius: var(--radius-md);
            overflow: hidden;
            transition: var(--transition);
            position: relative;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.4);
            border-color: rgba(0,240,255,0.2);
        }

        .product-image-wrap {
            position: relative;
            width: 100%;
            padding-top: 100%; /* 1:1 Aspect Ratio */
            background: rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .product-image-wrap img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .product-card:hover .product-image-wrap img {
            transform: scale(1.06);
        }

        .product-badges {
            position: absolute;
            top: 12px;
            left: 12px;
            display: flex;
            flex-direction: column;
            gap: 6px;
            z-index: 2;
        }

        .card-badge {
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.7rem;
            font-weight: 700;
            text-transform: uppercase;
        }

        .badge-best { background: var(--accent-gradient); color: #000; }
        .badge-discount { background: var(--rose); color: #fff; }
        .badge-oos { background: var(--text-muted); color: #fff; }

        .wishlist-toggle {
            position: absolute;
            top: 12px;
            right: 12px;
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: rgba(7, 12, 20, 0.6);
            backdrop-filter: blur(4px);
            border: 1px solid var(--border-glass);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 2;
            transition: var(--transition);
        }

        .wishlist-toggle.active i {
            color: var(--rose);
            font-weight: 900;
        }

        .product-info {
            padding: 18px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-cat {
            font-size: 0.75rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 6px;
        }

        .product-name {
            font-size: 1rem;
            font-weight: 600;
            line-height: 1.4;
            margin-bottom: 10px;
            color: var(--text-primary);
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            height: 2.8rem;
        }

        .price-row {
            display: flex;
            align-items: baseline;
            gap: 8px;
            margin-top: auto;
            margin-bottom: 15px;
        }

        .current-price {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--text-primary);
        }

        .old-price {
            font-size: 0.9rem;
            color: var(--text-muted);
            text-decoration: line-through;
        }

        .card-actions {
            display: flex;
            gap: 8px;
        }

        .btn-cart-add {
            flex-grow: 1;
            padding: 10px;
            border-radius: var(--radius-sm);
            background: rgba(255,255,255,0.05);
            border: 1px solid var(--border-glass);
            color: var(--text-primary);
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }

        .btn-cart-add:hover:not(:disabled) {
            background: var(--accent-gradient);
            color: #070c14;
            border-color: transparent;
        }

        .btn-cart-add:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .btn-quick-view {
            width: 38px;
            border-radius: var(--radius-sm);
            background: rgba(255,255,255,0.03);
            border: 1px solid var(--border-glass);
            color: var(--text-secondary);
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-quick-view:hover {
            background: rgba(255,255,255,0.1);
            color: var(--text-primary);
        }

        /* Side Sliding Drawer Modules (Cart & Wishlist) */
        .drawer {
            position: fixed;
            top: 0;
            right: -450px;
            width: 100%;
            max-width: 420px;
            height: 100%;
            z-index: 1000;
            box-shadow: -10px 0 40px rgba(0,0,0,0.6);
            display: flex;
            flex-direction: column;
            transition: cubic-bezier(0.4, 0, 0.2, 1) 0.4s;
        }

        .drawer.open {
            right: 0;
        }

        .drawer-header {
            padding: 20px;
            border-bottom: 1px solid var(--border-glass);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .drawer-header h3 {
            font-size: 1.2rem;
            font-weight: 700;
        }

        .drawer-close {
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.2rem;
            cursor: pointer;
        }

        .drawer-content {
            flex-grow: 1;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .drawer-item {
            display: flex;
            gap: 12px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255,255,255,0.04);
            align-items: center;
        }

        .drawer-item img {
            width: 70px;
            height: 70px;
            object-fit: cover;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border-glass);
        }

        .drawer-item-details {
            flex-grow: 1;
        }

        .drawer-item-name {
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 4px;
            line-height: 1.3;
        }

        .drawer-item-price {
            font-size: 0.95rem;
            color: var(--accent);
            font-weight: 700;
        }

        .qty-control {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 8px;
        }

        .qty-btn {
            width: 24px;
            height: 24px;
            border-radius: 4px;
            border: 1px solid var(--border-glass);
            background: rgba(255,255,255,0.05);
            color: var(--text-primary);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
        }

        .qty-val {
            font-size: 0.85rem;
            font-weight: 600;
            min-width: 20px;
            text-align: center;
        }

        .drawer-item-remove {
            background: none;
            border: none;
            color: var(--text-muted);
            cursor: pointer;
            padding: 5px;
            transition: var(--transition);
        }

        .drawer-item-remove:hover {
            color: var(--rose);
        }

        .drawer-footer {
            padding: 20px;
            border-top: 1px solid var(--border-glass);
            background: rgba(7, 12, 20, 0.4);
        }

        .total-row {
            display: flex;
            justify-content: space-between;
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 15px;
        }

        /* Checkout Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(4, 7, 12, 0.8);
            backdrop-filter: blur(8px);
            z-index: 2000;
            opacity: 0;
            pointer-events: none;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal-overlay.open {
            opacity: 1;
            pointer-events: auto;
        }

        .modal-window {
            width: 100%;
            max-width: 550px;
            max-height: 90vh;
            border-radius: var(--radius-lg);
            overflow-y: auto;
            position: relative;
            transform: scale(0.95);
            transition: var(--transition);
        }

        .modal-overlay.open .modal-window {
            transform: scale(1);
        }

        .modal-body {
            padding: 30px;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 18px;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 6px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            background: rgba(255,255,255,0.03);
            border: 1px solid var(--border-glass);
            border-radius: var(--radius-sm);
            color: var(--text-primary);
            outline: none;
            font-size: 0.95rem;
        }

        .form-control:focus {
            border-color: var(--accent);
        }

        /* Owner Panel Architectural Implementations */
        .admin-panel {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: #090d16;
            z-index: 5000;
            display: none;
            grid-template-columns: 260px 1fr;
        }

        .admin-sidebar {
            border-right: 1px solid var(--border-glass);
            padding: 25px 20px;
            display: flex;
            flex-direction: column;
            gap: 30px;
            background: rgba(255,255,255,0.01);
        }

        .admin-nav-item {
            padding: 12px 16px;
            border-radius: var(--radius-sm);
            color: var(--text-secondary);
            cursor: pointer;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: var(--transition);
        }

        .admin-nav-item:hover, .admin-nav-item.active {
            background: rgba(0, 240, 255, 0.1);
            color: var(--accent);
        }

        .admin-main {
            padding: 40px;
            overflow-y: auto;
        }

        .admin-view {
            display: none;
        }

        .admin-view.active {
            display: block;
        }

        .admin-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        .admin-table th, .admin-table td {
            padding: 12px 16px;
            text-align: left;
            border-bottom: 1px solid var(--border-glass);
        }

        .admin-table th {
            color: var(--text-secondary);
            font-weight: 600;
        }

        .admin-action-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            padding: 5px;
            margin-right: 8px;
            font-size: 1rem;
        }

        .admin-action-btn:hover {
            color: var(--accent);
        }

        /* Widgets & Auxiliary Visual Elements */
        .floating-actions {
            position: fixed;
            bottom: 30px;
            left: 30px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            z-index: 500;
        }

        .float-btn {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.4rem;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
        }

        .float-btn:hover {
            transform: scale(1.1) translateY(-4px);
        }

        .float-wa { background-color: #25d366; }
        .float-call { background-color: #0072ff; }

        .totop-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: rgba(255,255,255,0.05);
            border: 1px solid var(--border-glass);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            opacity: 0;
            pointer-events: none;
            transition: var(--transition);
            backdrop-filter: blur(4px);
            z-index: 500;
        }

        .totop-btn.visible {
            opacity: 1;
            pointer-events: auto;
        }

        /* Toast Notifications Engine */
        .toast-container {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10000;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .toast {
            padding: 12px 24px;
            border-radius: var(--radius-sm);
            background: rgba(15, 23, 42, 0.9);
            border: 1px solid var(--accent);
            color: white;
            font-size: 0.9rem;
            font-weight: 500;
            backdrop-filter: blur(8px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.4);
            animation: slide-in-top 0.3s forwards;
        }

        /* Informational Components Layout */
        .info-grid-section {
            padding: 60px 5%;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .info-card {
            padding: 30px;
            border-radius: var(--radius-md);
            text-align: center;
        }

        .info-card i {
            font-size: 2.5rem;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 20px;
        }

        .info-card h4 {
            font-size: 1.2rem;
            margin-bottom: 12px;
            font-weight: 600;
        }

        .info-card p {
            color: var(--text-secondary);
            font-size: 0.9rem;
            line-height: 1.5;
        }

        footer {
            padding: 60px 5% 30px 5%;
            border-top: 1px solid var(--border-glass);
            background: rgba(4,7,12,0.8);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr repeat(2, 1fr);
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand h4 {
            font-size: 1.4rem;
            margin-bottom: 15px;
            font-weight: 700;
        }

        .footer-brand p {
            color: var(--text-secondary);
            font-size: 0.9rem;
            max-width: 320px;
            line-height: 1.6;
        }

        .footer-links h5 {
            font-size: 1rem;
            margin-bottom: 18px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .footer-links p {
            color: var(--text-secondary);
            font-size: 0.9rem;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .footer-bottom {
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.04);
            text-align: center;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* Micro-animations Definition Keyframes */
        @keyframes pulse-glow {
            0%, 100% { filter: drop-shadow(0 0 2px rgba(0,240,255,0.4)); }
            50% { filter: drop-shadow(0 0 12px rgba(0,240,255,0.8)); }
        }

        @keyframes slide-in-top {
            from { transform: translateY(-20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        /* Mobile Responsive Viewport System Configuration */
        @media (max-width: 992px) {
            .hero {
                flex-direction: column;
                padding-top: 100px;
                text-align: center;
            }
            .hero-content { max-width: 100%; }
            .hero-buttons { justify-content: center; }
            .hero-banner-container { width: 100%; height: 300px; }
            .products-grid { grid-template-columns: repeat(2, 1fr); gap: 15px; }
            .info-grid-section { grid-template-columns: 1fr; }
            .footer-grid { grid-template-columns: 1fr; gap: 30px; }
        }

        @media (max-width: 576px) {
            .hero-content h2 { font-size: 2.3rem; }
            .products-grid { grid-template-columns: repeat(2, 1fr); gap: 12px; }
            .product-info { padding: 10px; }
            .product-name { font-size: 0.85rem; height: 2.4rem; }
            .current-price { font-size: 1.05rem; }
            .card-actions { flex-direction: column; }
            .btn-quick-view { width: 100%; padding: 8px; margin-top: 4px; }
        }
    </style>
</head>
<body>

    <div id="toastContainer" class="toast-container"></div>

    <header class="glass-panel" id="mainHeader">
        <div class="logo-area" id="shopLogoBtn">
            <div class="logo-icon"><i class="fa-solid fa-fish-fins"></i></div>
            <div class="logo-text">
                <h1 id="dynStoreName">SMART AQUA CART</h1>
                <span id="dynStoreTagline">PREMIUM QUALITY FISHES AND THEIR ACCESSORIES</span>
            </div>
        </div>
        <div class="nav-actions">
            <button class="nav-btn" id="toggleThemeBtn" title="Change Theme Layout"><i class="fa-solid fa-moon"></i></button>
            <button class="nav-btn" id="openWishlistBtn" title="Wishlist Stack"><i class="fa-solid fa-heart"></i><span class="badge" id="wishlistBadgeCount">0</span></button>
            <button class="nav-btn" id="openCartBtn" title="Shopping Cart Base"><i class="fa-solid fa-bag-shopping"></i><span class="badge" id="cartBadgeCount">0</span></button>
            <button class="nav-btn" id="openAdminTrigger" title="Administrative Access System"><i class="fa-solid fa-gear"></i></button>
        </div>
    </header>

    <section class="hero">
        <div class="hero-content">
            <div class="hero-badge" id="heroBadgeLabel">Premium Aquatics Destination</div>
            <h2 id="heroHeading">Elevate Your Living Spaces with <span>Exotic Life</span></h2>
            <p id="heroParagraph">Discover premium structural ecosystems, healthy aquatic variants, high performance computational grade filtration, and optimization supplements designed to scale perfectly.</p>
            <div class="hero-buttons">
                <a href="#catalogAnchor" class="btn btn-primary">Explore Products <i class="fa-solid fa-arrow-right"></i></a>
                <a href="https://wa.me/917350039389" target="_blank" class="btn btn-secondary">Direct Consulting</a>
            </div>
        </div>
        <div class="hero-banner-container">
            <img id="dynHeroBannerImg" src="https://i.ibb.co/4ZxR9JpS/1782745859148.webp" alt="Smart Aqua Cart Ecosystem Display" loading="lazy">
        </div>
    </section>

    <div class="store-controls" id="catalogAnchor">
        <div class="search-bar-wrap">
            <i class="fa-solid fa-magnifying-glass"></i>
            <input type="text" id="storeSearchInput" class="search-input" placeholder="Search catalog elements by keywords...">
        </div>
        <div class="categories-scroller" id="categoriesPillBox">
            </div>
    </div>

    <section class="catalog-section">
        <h3 class="section-title"><i class="fa-solid fa-sparkles" style="color: var(--accent)"></i> Premium Catalog</h3>
        <div class="products-grid" id="mainProductsGrid">
            </div>
    </section>

    <section class="info-grid-section">
        <div class="info-card glass-panel">
            <i class="fa-solid fa-shield-halved"></i>
            <h4>Premium Selection</h4>
            <p>Every living variant and hardware item undergoes strict quality parameter validation profiles.</p>
        </div>
        <div class="info-card glass-panel">
            <i class="fa-solid fa-truck-ramp-box"></i>
            <h4>Local Delivery Architecture</h4>
            <p>Optimized safe-handling local routing paradigms deployed across Karad and adjacent hubs instantly.</p>
        </div>
        <div class="info-card glass-panel">
            <i class="fa-solid fa-headset"></i>
            <h4>Expert Support Profiles</h4>
            <p>Direct system configuration consultation available on real-time messaging communication protocols.</p>
        </div>
    </section>

    <div class="drawer glass-panel" id="cartDrawer">
        <div class="drawer-header">
            <h3><i class="fa-solid fa-bag-shopping"></i> Your System Cart</h3>
            <button class="drawer-close" id="closeCartBtn"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="drawer-content" id="cartDrawerItemsContainer">
            </div>
        <div class="drawer-footer">
            <div class="total-row">
                <span>Aggregate Subtotal:</span>
                <span id="cartGrandTotalVal">₹0</span>
            </div>
            <button class="btn btn-primary" id="triggerCheckoutBtn" style="width: 100%; justify-content: center;">Initialize Order Routing Workflow</button>
        </div>
    </div>

    <div class="drawer glass-panel" id="wishlistDrawer">
        <div class="drawer-header">
            <h3><i class="fa-solid fa-heart" style="color: var(--rose)"></i> Wishlist Inventory</h3>
            <button class="drawer-close" id="closeWishlistBtn"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <div class="drawer-content" id="wishlistDrawerItemsContainer">
            </div>
    </div>

    <div class="modal-overlay" id="quickViewModal">
        <div class="modal-window glass-panel">
            <div class="modal-body">
                <div class="modal-header">
                    <h3 id="qvTitle">Product Specifications View</h3>
                    <button class="drawer-close" id="closeQuickViewBtn"><i class="fa-solid fa-xmark"></i></button>
                </div>
                <div id="qvContentContainer">
                    </div>
            </div>
        </div>
    </div>

    <div class="modal-overlay" id="checkoutModal">
        <div class="modal-window glass-panel">
            <div class="modal-body">
                <div class="modal-header">
                    <h3>Customer Order Specification Profile</h3>
                    <button class="drawer-close" id="closeCheckoutBtn"><i class="fa-solid fa-xmark"></i></button>
                </div>
                <form id="checkoutFormProfile" action="https://formspree.io/f/xnqeazbg" method="POST">
                    <div class="form-group">
                        <label for="custNameField">Full Legal Identity / Name *</label>
                        <input type="text" id="custNameField" name="Customer Name" class="form-control" required placeholder="John Doe">
                    </div>
                    <div class="form-group">
                        <label for="custPhoneField">Active Communications Vector / Phone Number *</label>
                        <input type="tel" id="custPhoneField" name="Customer Phone" class="form-control" required placeholder="+91 XXXXX XXXXX">
                    </div>
                    <div class="form-group">
                        <label for="custAddressField">Physical Distribution Location / Delivery Address *</label>
                        <textarea id="custAddressField" name="Delivery Address" class="form-control" rows="3" required placeholder="Building, Street Name, Karad, Satara, MH"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="custNotesField">Ecosystem Configuration Constraints / Instructions</label>
                        <textarea id="custNotesField" name="Special Instructions" class="form-control" rows="2" placeholder="Specific routing drop time slots or custom notes..."></textarea>
                    </div>

                    <input type="hidden" id="serializedCartContentField" name="Compiled Order Specifications Summary">
                    <input type="hidden" id="serializedTotalCostField" name="Aggregate Valuation Metric">

                    <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center; margin-top: 15px;">Transmit Formal Order Pipeline</button>
                </form>
            </div>
        </div>
    </div>

    <div class="admin-panel" id="adminControlCenterPanel">
        <div class="admin-sidebar">
            <div class="logo-area">
                <div class="logo-icon"><i class="fa-solid fa-screwdriver-wrench"></i></div>
                <div class="logo-text">
                    <h1>Core Backend</h1>
                    <span>Operational Control Panel</span>
                </div>
            </div>
            <nav style="display: flex; flex-direction: column; gap: 8px;">
                <div class="admin-nav-item active" data-target="adminViewProducts"><i class="fa-solid fa-box"></i> Inventory Matrix</div>
                <div class="admin-nav-item" data-target="adminViewCategories"><i class="fa-solid fa-tags"></i> Category Logic</div>
                <div class="admin-nav-item" data-target="adminViewSettings"><i class="fa-solid fa-sliders"></i> Store Parameters</div>
                <div class="admin-nav-item" data-target="adminViewSystemIO"><i class="fa-solid fa-database"></i> Database Engine IO</div>
            </nav>
            <button class="btn btn-secondary" id="exitAdminPanelBtn" style="margin-top: auto; width: 100%;"><i class="fa-solid fa-right-from-bracket"></i> Terminate Admin Session</button>
        </div>
        <main class="admin-main">
            <div class="admin-view active" id="adminViewProducts">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px;">
                    <h2>Structural System Inventory Records Management Matrix</h2>
                    <button class="btn btn-primary" id="adminAddNewProductTrigger"><i class="fa-solid fa-plus"></i> Append Inventory Node</button>
                </div>
                <div style="overflow-x: auto;">
                    <table class="admin-table">
                        <thead>
                            <tr>
                                <th>Catalog ID Reference</th>
                                <th>Item Descriptor Context</th>
                                <th>Categorization Scope</th>
                                <th>Valuation Index</th>
                                <th>State Attributes</th>
                                <th>Operational Matrix Controls</th>
                            </tr>
                        </thead>
                        <tbody id="adminProductsTableInflowNode">
                            </tbody>
                    </table>
                </div>
            </div>

            <div class="admin-view" id="adminViewCategories">
                <h2>Dynamic System Category Configuration Matrix</h2>
                <div style="margin: 25px 0; display: flex; gap: 15px; max-width: 500px;">
                    <input type="text" id="adminNewCategoryInputField" class="form-control" placeholder="Define new categorization keyword scope...">
                    <button class="btn btn-primary" id="adminAddCategoryActionBtn">Append Context</button>
                </div>
                <div style="max-width: 600px;">
                    <table class="admin-table">
                        <thead>
                            <tr>
                                <th>Defined Category Name</th>
                                <th>Operational Deletion Execution Context</th>
                            </tr>
                        </thead>
                        <tbody id="adminCategoryTableInflowNode"></tbody>
                    </table>
                </div>
            </div>

            <div class="admin-view" id="adminViewSettings">
                <h2>Operational Store Parameter Constants Database</h2>
                <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; margin-top: 30px;" id="adminStoreSettingsFormPipelineContainer">
                    </div>
                <button class="btn btn-primary" id="adminSaveGlobalConfigParametersActionBtn" style="margin-top: 25px;">Commit Structural System Inversion Updates</button>
            </div>

            <div class="admin-view" id="adminViewSystemIO">
                <h2>Low Level LocalStorage Engine Diagnostics and Processing Pipeline</h2>
                <p style="color: var(--text-secondary); margin: 15px 0 30px 0; font-size: 0.95rem;">Execute safe backups or upload system catalog configuration states via formalized JSON strings.</p>
                <div style="display: flex; gap: 15px;">
                    <button class="btn btn-secondary" id="systemActionExportDatabaseJsonBtn"><i class="fa-solid fa-download"></i> Extract Structured System JSON Dump</button>
                    <label class="btn btn-secondary" style="position: relative; cursor: pointer;">
                        <i class="fa-solid fa-upload"></i> Inject Structured Database Context
                        <input type="file" id="systemActionImportDatabaseFileInput" style="position: absolute; top:0; left:0; width:100%; height:100%; opacity:0; cursor:pointer;">
                    </label>
                    <button class="btn btn-secondary" id="systemActionClearResetFactoryStateBtn" style="border-color: var(--rose); color: var(--rose);"><i class="fa-solid fa-trash-can"></i> Purge Operations Configuration Database</button>
                </div>
            </div>
        </main>
    </div>

    <div class="modal-overlay" id="productFormOverlayModalContainer">
        <div class="modal-window glass-panel" style="max-width: 650px;">
            <div class="modal-body">
                <div class="modal-header">
                    <h3 id="pFormModalTitleTextContext">Append/Modify Product Node Metadata Parameters</h3>
                    <button class="drawer-close" id="closeProductFormModalBtn"><i class="fa-solid fa-xmark"></i></button>
                </div>
                <form id="productInventoryMutationProcessingPipelineForm">
                    <input type="hidden" id="pFormTargetProductUniqueHashId">
                    <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 15px;">
                        <div class="form-group" style="grid-column: span 2;">
                            <label>Product Name/Title Specification *</label>
                            <input type="text" id="pFormName" class="form-control" required placeholder="e.g. Premium High Flow Filter Element Subsystem">
                        </div>
                        <div class="form-group">
                            <label>Base Price Metric (₹) *</label>
                            <input type="number" id="pFormBasePrice" class="form-control" required placeholder="350">
                        </div>
                        <div class="form-group">
                            <label>Special Promotional Offer Price Target Metric (Optional, Leave blank to skip)</label>
                            <input type="number" id="pFormPromoOfferPrice" class="form-control" placeholder="280">
                        </div>
                        <div class="form-group">
                            <label>System Processing Category Mapping Assignment Selector *</label>
                            <select id="pFormCategoryAssignmentSelector" class="form-control" required></select>
                        </div>
                        <div class="form-group">
                            <label>External Direct Network CDN Hosted Image Asset URI/URL Address Reference *</label>
                            <input type="url" id="pFormImgUrlAddress" class="form-control" required placeholder="https://i.ibb.co/...">
                        </div>
                    </div>
                    <div class="form-group" style="margin-top: 10px;">
                        <label>Extended Description Data Node Attributes</label>
                        <textarea id="pFormExtendedDescription" class="form-control" rows="3" placeholder="Enter specifications, operational limitations..."></textarea>
                    </div>
                    <div style="display: flex; gap: 15px; margin-top: 10px;">
                        <label style="display: flex; align-items: center; gap: 8px; font-size: 0.9rem; cursor: pointer;">
                            <input type="checkbox" id="pFormIsBestSellerToggle"> Mark as Best Seller Flag Element
                        </label>
                        <label style="display: flex; align-items: center; gap: 8px; font-size: 0.9rem; cursor: pointer;">
                            <input type="checkbox" id="pFormIsFeaturedToggle"> Mark as Featured Homepage Element
                        </label>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center; margin-top: 25px;">Commit Records Matrix Processing Ingestion Sequence</button>
                </form>
            </div>
        </div>
    </div>

    <div class="floating-actions">
        <a href="https://wa.me/917350039389" target="_blank" class="float-btn float-wa" title="Establish WhatsApp Communication Vector Channel Pipeline"><i class="fa-brands fa-whatsapp"></i></a>
        <a href="tel:+917350039389" class="float-btn float-call" title="Establish Realtime Telephony Communication Hook"><i class="fa-solid fa-phone"></i></a>
    </div>

    <button class="totop-btn" id="scrollToTopTriggerButtonElement" title="Ascend Viewport Coordinate Hierarchy Grid Top Matrix"><i class="fa-solid fa-arrow-up"></i></button>

    <footer>
        <div class="footer-grid">
            <div class="footer-brand">
                <h4 id="footerBrandNameText">SMART AQUA CART</h4>
                <p id="footerBrandTaglineText">Premium architectural aquarium infrastructure provisioning systems, direct local specialized distribution nodes.</p>
            </div>
            <div class="footer-links">
                <h5>Distribution Hub Parameters</h5>
                <p id="footerTargetAddressContextNode"><i class="fa-solid fa-location-dot"></i> Karad, Satara, Maharashtra, IN</p>
                <p id="footerTargetPhoneContextNode"><i class="fa-solid fa-phone"></i> +91 7350039389</p>
                <p id="footerTargetEmailContextNode"><i class="fa-solid fa-envelope"></i> smartaquariumkarad634@gmail.com</p>
            </div>
            <div class="footer-links">
                <h5>Core Operational Directives</h5>
                <p><i class="fa-solid fa-circle-nodes"></i> Local Ordering Interface</p>
                <p><i class="fa-solid fa-circle-nodes"></i> Safe Transport Pipelines</p>
                <p><i class="fa-solid fa-circle-nodes"></i> Systems Layout Consultancy</p>
            </div>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Smart Aqua Cart Local Processing Systems Configuration Subsystem Core Core Platform Framework.
        </div>
    </footer>

    <script>
        // Core System Local Emulator Database Blueprint Fallbacks Config
        const INITIAL_MAPPED_PRODUCTS = [
            { id: "p1", name: "Bluepet Aquarium Powerfilter 6000F", price: 320, offerPrice: null, category: "Filters", img: "https://i.ibb.co/4ZxR9JpS/1782745859148.webp", desc: "High performance sub-surface high capacity active internal processing dynamic filter loop module.", status: "In Stock", isBestSeller: true, isFeatured: true, priorityOrder: 1 },
            { id: "p2", name: "Bluepet Aquarium Powerfilter 1000F", price: 350, offerPrice: null, category: "Filters", img: "https://i.ibb.co/Z6D6DWRM/product-jpeg.jpg", desc: "Robust localized distribution dynamic system internal multi stage filter engine.", status: "In Stock", isBestSeller: false, isFeatured: true, priorityOrder: 2 },
            { id: "p3", name: "Premium sponge filter XF-380", price: 250, offerPrice: null, category: "Filters", img: "https://i.ibb.co/Jjdm4N7b/g-Iz-Ozi-HU.webp", desc: "Biological specialized ecosystem stabilizer structural filter element block matrix.", status: "In Stock", isBestSeller: true, isFeatured: false, priorityOrder: 3 },
            { id: "p4", name: "Premium Sponge Filter XF-280", price: 200, offerPrice: null, category: "Filters", img: "https://i.ibb.co/dJHDzpLN/71p4-Sso-Vvj-L.jpg", desc: "Highly optimized low restriction mechanical and biological processing optimization element.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 4 },
            { id: "p5", name: "Aquarium Airpump For fishes", price: 200, offerPrice: null, category: "Filters", img: "https://i.ibb.co/rRgyjSwj/portable-aquarium-air-pump.jpg", desc: "High pressure continuous execution active pneumatic fluid oxygenation micro compressor component.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 5 },
            { id: "p6", name: "6 in 1 Biological Sponge", price: 280, offerPrice: null, category: "Filters", img: "https://i.ibb.co/tPM0vQdL/1683465900149-SKU-0046-0.webp", desc: "Advanced multi matrix composite configuration biochemical parameter management substrate array.", status: "In Stock", isBestSeller: true, isFeatured: true, priorityOrder: 6 },
            { id: "p7", name: "Best Quality Siphon Pipe", price: 180, offerPrice: null, category: "Filters", img: "https://i.ibb.co/DHPpFDLN/51j0-X8-B5-KQL.jpg", desc: "Manual hydrodynamic head structural pressure water vector maintenance processing element tool.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 7 },
            { id: "p8", name: "Premium Colour Enhancing Royal arowana Food (100gm)", price: 250, offerPrice: 220, category: "Fish Food", img: "https://i.ibb.co/HTmSKwCB/71c-OFRBmi-PL.jpg", desc: "Highly bioavailable macro structural carotenoid enhanced metabolic acceleration nutrition matrix.", status: "In Stock", isBestSeller: true, isFeatured: true, priorityOrder: 8 },
            { id: "p9", name: "Taiyo Turtle Food 250gm", price: 250, offerPrice: null, category: "Turtle Food", img: "https://i.ibb.co/ccnMLzTW/51yv-UMAh-P6-L-AC-UF1000-1000-QL80.jpg", desc: "Calcium reinforced skeletal optimization nutrition compound pellets.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 9 },
            { id: "p10", name: "Tokyo Gold turtle food 500gm", price: 350, offerPrice: null, category: "Turtle Food", img: "https://i.ibb.co/5Xc9t7DZ/7183b1-K6ah-L.jpg", desc: "Bulk profile specialized macro nutrient complex formula optimized for advanced herpetological species.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 10 },
            { id: "p11", name: "Taiyo Pink Fish Food 1kg", price: 550, offerPrice: 499, category: "Fish Food", img: "https://i.ibb.co/gbCY2zb9/61-Sf-T-xt-Uo-L.jpg", desc: "Industrial scale general community aquarium nutrition distribution pellet pack.", status: "In Stock", isBestSeller: true, isFeatured: false, priorityOrder: 11 },
            { id: "p12", name: "Taiyo Pink Fish Food 500gm", price: 350, offerPrice: null, category: "Fish Food", img: "https://i.ibb.co/ymJx94d5/Taiyo-Pink.png", desc: "Standard configuration everyday stabilization nutritional product array.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 12 },
            { id: "p13", name: "Opalfin Premium Quality Ultrafine Fish food (100gm)", price: 120, offerPrice: null, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg", desc: "Micro scale slow descent particulate optimized for juvenile development and nano species profiles.", status: "In Stock", isBestSeller: false, isFeatured: true, priorityOrder: 13 },
            { id: "p14", name: "Opalfin Nutrimax Fish Food", price: 100, offerPrice: null, category: "Fish Food", img: "https://i.ibb.co/6Rbdg0JV/IMG-20260629-202101.jpg", desc: "Vitamin trace mineral supplemented immunological enhancement nutritional formulation matrix.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 14 },
            { id: "p15", name: "Opalfin Xtrabite Fish Food Pellets 100gm (Container)", price: 120, offerPrice: null, category: "Fish Food", img: "https://i.ibb.co/M53dPDy9/IMG-20260629-214330.jpg", desc: "High density floating precision extrusion variant optimized for midwater foraging species.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 15 },
            { id: "p16", name: "Opalfin Guppy Plus", price: 150, offerPrice: 130, category: "Fish Food", img: "https://i.ibb.co/LDTmp86h/IMG-20260629-202123.jpg", desc: "Specialized small scale soft micro granules configured explicitly for poeciliid metabolic pathways.", status: "In Stock", isBestSeller: true, isFeatured: true, priorityOrder: 16 },
            { id: "p17", name: "Optimum Premium Fish Food 100gm", price: 80, offerPrice: null, category: "Fish Food", img: "https://i.ibb.co/HDtWZtK8/Untitleddesign-64-fb49fadc-f93d-47f9-ae9c-ccdd929f4e3c.png", desc: "Highly structural general purpose daily balancing formulation processing nutrient catalog profile.", status: "In Stock", isBestSeller: false, isFeatured: false, priorityOrder: 17 }
        ];

        const DEFAULT_CATEGORIES = ["All", "Live Fishes", "Fish Food", "Filters", "Air Pumps", "Sponge Filters", "Aquarium Accessories", "Turtle Food", "Aquascaping"];

        const DEFAULT_STORE_SETTINGS = {
            name: "SMART AQUA CART",
            tagline: "PREMIUM QUALITY FISHES AND THEIR ACCESSORIES",
            location: "KARAD, DIST- SATARA, MAHARASHTRA",
            phone: "7350039389",
            email: "smartaquariumkarad634@gmail.com",
            bannerImg: "https://i.ibb.co/4ZxR9JpS/1782745859148.webp",
            theme: "dark"
        };

        // Core Unified Application State Engine Variables Container Object Definition
        let sysState = {
            products: [],
            categories: [],
            settings: {},
            cart: [],
            wishlist: [],
            activeFilterCategory: "All",
            searchQuery: ""
        };

        // Initialize Local Storage Database Verification Pipelines
        function bootstrapDatabaseEngine() {
            if (!localStorage.getItem("SAC_PRODUCTS")) {
                localStorage.setItem("SAC_PRODUCTS", JSON.stringify(INITIAL_MAPPED_PRODUCTS));
            }
            if (!localStorage.getItem("SAC_CATEGORIES")) {
                localStorage.setItem("SAC_CATEGORIES", JSON.stringify(DEFAULT_CATEGORIES));
            }
            if (!localStorage.getItem("SAC_SETTINGS")) {
                localStorage.setItem("SAC_SETTINGS", JSON.stringify(DEFAULT_STORE_SETTINGS));
            }
            if (!localStorage.getItem("SAC_CART")) {
                localStorage.setItem("SAC_CART", JSON.stringify([]));
            }
            if (!localStorage.getItem("SAC_WISHLIST")) {
                localStorage.setItem("SAC_WISHLIST", JSON.stringify([]));
            }

            // Sync structural program memory structures from memory engine references
            sysState.products = JSON.parse(localStorage.getItem("SAC_PRODUCTS"));
            sysState.categories = JSON.parse(localStorage.getItem("SAC_CATEGORIES"));
            sysState.settings = JSON.parse(localStorage.getItem("SAC_SETTINGS"));
            sysState.cart = JSON.parse(localStorage.getItem("SAC_CART"));
            sysState.wishlist = JSON.parse(localStorage.getItem("SAC_WISHLIST"));
        }

        function persistStateDataToStorageBlock(keySuffix, dataMemoryRef) {
            localStorage.setItem(`SAC_${keySuffix.toUpperCase()}`, JSON.stringify(dataMemoryRef));
        }

        // System Utility Toast Notification Spawner Function Node
        function spawnToastNotification(messageContextString) {
            const container = document.getElementById("toastContainer");
            const element = document.createElement("div");
            element.className = "toast";
            element.innerText = messageContextString;
            container.appendChild(element);
            setTimeout(() => {
                element.style.animation = "slide-in-top 0.3s reverse forwards";
                setTimeout(() => element.remove(), 300);
            }, 2500);
        }

        // Global Dynamic Interface View Rendering Engine Coordinates
        function updateGlobalInterfaceLayout() {
            // Re-render UI parameters bound directly to general context state values
            document.getElementById("dynStoreName").innerText = sysState.settings.name;
            document.getElementById("dynStoreTagline").innerText = sysState.settings.tagline;
            document.getElementById("footerBrandNameText").innerText = sysState.settings.name;
            document.getElementById("footerBrandTaglineText").innerText = sysState.settings.tagline;
            document.getElementById("footerTargetAddressContextNode").innerHTML = `<i class="fa-solid fa-location-dot"></i> ${sysState.settings.location}`;
            document.getElementById("footerTargetPhoneContextNode").innerHTML = `<i class="fa-solid fa-phone"></i> +91 ${sysState.settings.phone}`;
            document.getElementById("footerTargetEmailContextNode").innerHTML = `<i class="fa-solid fa-envelope"></i> ${sysState.settings.email}`;
            document.getElementById("dynHeroBannerImg").src = sysState.settings.bannerImg;
            
            document.documentElement.setAttribute("data-theme", sysState.settings.theme || "dark");

            renderCategorySelectionPills();
            renderCatalogProductCardsGrid();
            renderSystemFunctionalDrawers();
        }

        function renderCategorySelectionPills() {
            const container = document.getElementById("categoriesPillBox");
            container.innerHTML = "";
            sysState.categories.forEach(catName => {
                const node = document.createElement("div");
                node.className = `category-pill ${sysState.activeFilterCategory === catName ? 'active' : ''}`;
                node.innerText = catName;
                node.onclick = () => {
                    sysState.activeFilterCategory = catName;
                    renderCategorySelectionPills();
                    renderCatalogProductCardsGrid();
                };
                container.appendChild(node);
            });
        }

        function renderCatalogProductCardsGrid() {
            const container = document.getElementById("mainProductsGrid");
            container.innerHTML = "";

            // Filter logic implementation sequentially executed over current data set arrays
            let sortedProducts = [...sysState.products].sort((a, b) => (a.priorityOrder || 99) - (b.priorityOrder || 99));
            
            let filteredNodes = sortedProducts.filter(p => {
                const queryMatch = p.name.toLowerCase().includes(sysState.searchQuery.toLowerCase()) || 
                                   p.category.toLowerCase().includes(sysState.searchQuery.toLowerCase());
                const categoryMatch = sysState.activeFilterCategory === "All" || p.category === sysState.activeFilterCategory;
                return queryMatch && categoryMatch;
            });

            if(filteredNodes.length === 0) {
                container.innerHTML = `<div style="grid-column: span 4; text-align:center; padding: 40px; color: var(--text-secondary)">No catalog matching elements detected.</div>`;
                return;
            }

            filteredNodes.forEach(product => {
                const isOos = product.status === "Out of Stock";
                const activePrice = product.offerPrice ? product.offerPrice : product.price;
                const isWishlisted = sysState.wishlist.includes(product.id);

                const cardNode = document.createElement("div");
                cardNode.className = "product-card glass-panel";
                cardNode.innerHTML = `
                    <div class="product-image-wrap">
                        <img src="${product.img}" alt="${product.name}" loading="lazy">
                        <div class="product-badges">
                            ${product.isBestSeller ? '<span class="card-badge badge-best">Best Seller</span>' : ''}
                            ${product.offerPrice ? `<span class="card-badge badge-discount">-${Math.round(((product.price - product.offerPrice)/product.price)*100)}% Off</span>` : ''}
                            ${isOos ? '<span class="card-badge badge-oos">Sold Out</span>' : ''}
                        </div>
                        <button class="wishlist-toggle ${isWishlisted ? 'active' : ''}" onclick="event.stopPropagation(); toggleWishlistElement('${product.id}')">
                            <i class="fa-solid fa-heart"></i>
                        </button>
                    </div>
                    <div class="product-info">
                        <span class="product-cat">${product.category}</span>
                        <h4 class="product-name">${product.name}</h4>
                        <div class="price-row">
                            <span class="current-price">₹${activePrice}</span>
                            ${product.offerPrice ? `<span class="old-price">₹${product.price}</span>` : ''}
                        </div>
                        <div class="card-actions">
                            <button class="btn-cart-add" ${isOos ? 'disabled' : ''} onclick="event.stopPropagation(); addItemToSystemCart('${product.id}')">
                                <i class="fa-solid fa-basket-shopping"></i> ${isOos ? 'Out of Stock' : 'Add to Cart'}
                            </button>
                            <button class="btn-quick-view" title="Quick Specs Verification" onclick="event.stopPropagation(); triggerQuickViewPortal('${product.id}')">
                                <i class="fa-solid fa-eye"></i>
                            </button>
                        </div>
                    </div>
                `;
                container.appendChild(cardNode);
            });
        }

        function renderSystemFunctionalDrawers() {
            // Synchronize operational metrics counter components globally across nodes
            document.getElementById("cartBadgeCount").innerText = sysState.cart.reduce((acc, current) => acc + current.qty, 0);
            document.getElementById("wishlistBadgeCount").innerText = sysState.wishlist.length;

            // Compute and rebuild layout contents for Cart Frame Array Stack Elements
            const cartItemsContainer = document.getElementById("cartDrawerItemsContainer");
            cartItemsContainer.innerHTML = "";
            let aggregateSubtotalVal = 0;

            sysState.cart.forEach(cartItem => {
                const targetProdRef = sysState.products.find(p => p.id === cartItem.id);
                if (!targetProdRef) return;
                
                const derivedCostFactor = targetProdRef.offerPrice ? targetProdRef.offerPrice : targetProdRef.price;
                const nodeCumulativeValue = derivedCostFactor * cartItem.qty;
                aggregateSubtotalVal += nodeCumulativeValue;

                const itemNode = document.createElement("div");
                itemNode.className = "drawer-item";
                itemNode.innerHTML = `
                    <img src="${targetProdRef.img}" alt="${targetProdRef.name}">
                    <div class="drawer-item-details">
                        <h4 class="drawer-item-name">${targetProdRef.name}</h4>
                        <div class="drawer-item-price">₹${derivedCostFactor}</div>
                        <div class="qty-control">
                            <button class="qty-btn" onclick="alterCartNodeQuantity('${cartItem.id}', -1)">-</button>
                            <span class="qty-val">${cartItem.qty}</span>
                            <button class="qty-btn" onclick="alterCartNodeQuantity('${cartItem.id}', 1)">+</button>
                        </div>
                    </div>
                    <button class="drawer-item-remove" onclick="purgeCartElementRecordNode('${cartItem.id}')"><i class="fa-solid fa-trash-can"></i></button>
                `;
                cartItemsContainer.appendChild(itemNode);
            });

            document.getElementById("cartGrandTotalVal").innerText = `₹${aggregateSubtotalVal}`;

            // Compute and rebuild layout contents for Wishlist Drawer Frame Node Ingestion
            const wishlistItemsContainer = document.getElementById("wishlistDrawerItemsContainer");
            wishlistItemsContainer.innerHTML = "";

            sysState.wishlist.forEach(wId => {
                const targetProdRef = sysState.products.find(p => p.id === wId);
                if (!targetProdRef) return;

                const priceFactor = targetProdRef.offerPrice ? targetProdRef.offerPrice : targetProdRef.price;
                const itemNode = document.createElement("div");
                itemNode.className = "drawer-item";
                itemNode.innerHTML = `
                    <img src="${targetProdRef.img}" alt="${targetProdRef.name}">
                    <div class="drawer-item-details">
                        <h4 class="drawer-item-name">${targetProdRef.name}</h4>
                        <div class="drawer-item-price">₹${priceFactor}</div>
                    </div>
                    <button class="btn-cart-add" style="padding: 6px 10px; font-size: 0.75rem;" ${targetProdRef.status === "Out of Stock" ? 'disabled' : ''} onclick="addItemToSystemCart('${targetProdRef.id}')">Add</button>
                    <button class="drawer-item-remove" onclick="toggleWishlistElement('${targetProdRef.id}')"><i class="fa-solid fa-xmark"></i></button>
                `;
                wishlistItemsContainer.appendChild(itemNode);
            });
        }

        // Functional Context Operational Directives Pipeline Methods
        function addItemToSystemCart(idStr) {
            const entryIndex = sysState.cart.findIndex(item => item.id === idStr);
            if(entryIndex > -1) {
                sysState.cart[entryIndex].qty += 1;
            } else {
                sysState.cart.push({ id: idStr, qty: 1 });
            }
            persistStateDataToStorageBlock("cart", sysState.cart);
            renderSystemFunctionalDrawers();
            spawnToastNotification("Inventory tracking index incremented in system cart.");
        }

        function alterCartNodeQuantity(idStr, varianceDeltaDelta) {
            const targetIdx = sysState.cart.findIndex(item => item.id === idStr);
            if(targetIdx === -1) return;

            sysState.cart[targetIdx].qty += varianceDeltaDelta;
            if(sysState.cart[targetIdx].qty <= 0) {
                sysState.cart.splice(targetIdx, 1);
            }
            persistStateDataToStorageBlock("cart", sysState.cart);
            renderSystemFunctionalDrawers();
        }

        function purgeCartElementRecordNode(idStr) {
            sysState.cart = sysState.cart.filter(item => item.id !== idStr);
            persistStateDataToStorageBlock("cart", sysState.cart);
            renderSystemFunctionalDrawers();
            spawnToastNotification("Item array allocation matrix dropped from system cart.");
        }

        function toggleWishlistElement(idStr) {
            const hasIndex = sysState.wishlist.indexOf(idStr);
            if(hasIndex > -1) {
                sysState.wishlist.splice(hasIndex, 1);
                spawnToastNotification("Node disconnected from core user wishlist frame.");
            } else {
                sysState.wishlist.push(idStr);
                spawnToastNotification("Node associated with core user wishlist frame.");
            }
            persistStateDataToStorageBlock("wishlist", sysState.wishlist);
            renderCatalogProductCardsGrid();
            renderSystemFunctionalDrawers();
        }

        function triggerQuickViewPortal(idStr) {
            const targetProd = sysState.products.find(p => p.id === idStr);
            if(!targetProd) return;

            const container = document.getElementById("qvContentContainer");
            const priceMetric = targetProd.offerPrice ? targetProd.offerPrice : targetProd.price;
            
            container.innerHTML = `
                <div style="display:flex; flex-direction:column; gap:20px; align-items:center;">
                    <div style="width:100%; max-height:260px; overflow:hidden; border-radius:var(--radius-md)">
                        <img src="${targetProd.img}" style="width:100%; height:100%; object-fit:cover;" id="zoomableTargetInspectorSpec">
                    </div>
                    <div style="width:100%">
                        <span style="color:var(--text-muted); font-size:0.8rem; text-transform:uppercase;">${targetProd.category}</span>
                        <h2 style="font-size:1.4rem; margin:5px 0 12px 0;">${targetProd.name}</h2>
                        <p style="color:var(--text-secondary); font-size:0.9rem; line-height:1.5; margin-bottom:15px;">${targetProd.desc || 'No extended structural description metadata available for this catalog record profile segment currently.'}</p>
                        <div style="font-size:1.5rem; font-weight:700; color:var(--accent); margin-bottom:20px;">₹${priceMetric}</div>
                        <button class="btn btn-primary" style="width:100%; justify-content:center;" ${targetProd.status === "Out of Stock" ? 'disabled' : ''} onclick="addItemToSystemCart('${targetProd.id}')">Incorporate to Cart Matrix</button>
                    </div>
                </div>
            `;
            document.getElementById("quickViewModal").classList.add("open");
        }

        // Administrative Access System Validation Protocol Controller Architecture
        let logoTimerSequenceReference = null;
        const logoButtonTriggerElement = document.getElementById("shopLogoBtn");

        logoButtonTriggerElement.addEventListener("mousedown", startAdminValidationChronoTrigger);
        logoButtonTriggerElement.addEventListener("touchstart", startAdminValidationChronoTrigger);
        logoButtonTriggerElement.addEventListener("mouseup", clearAdminValidationChronoTrigger);
        logoButtonTriggerElement.addEventListener("touchend", clearAdminValidationChronoTrigger);

        document.getElementById("openAdminTrigger").onclick = () => challengeAdminPasswordAuthenticationPipeline();

        function startAdminValidationChronoTrigger() {
            logoTimerSequenceReference = setTimeout(() => {
                challengeAdminPasswordAuthenticationPipeline();
            }, 3000); // 3 Second Continuous Selection Execution Threshold Met
        }

        function clearAdminValidationChronoTrigger() {
            if(logoTimerSequenceReference) clearTimeout(logoTimerSequenceReference);
        }

        function challengeAdminPasswordAuthenticationPipeline() {
            const inputChallenge = prompt("System Core Master Administrative Authentication Key Required:");
            if(inputChallenge === "smartaquarium123") {
                spawnToastNotification("Authentication verified. Launching Admin environment panel.");
                initializeAdminManagementConsoleView();
            } else if (inputChallenge !== null) {
                alert("Security Error: Invalid Administrative Credential Mapping Matrix Rejected.");
            }
        }

        // Administrative Core View Rendering Logic Engines
        function initializeAdminManagementConsoleView() {
            document.getElementById("adminControlCenterPanel").style.display = "grid";
            renderAdminInventoryMatrixDataRows();
            renderAdminCategoryManagementRows();
            renderAdminStoreConfigurationForms();
        }

        function renderAdminInventoryMatrixDataRows() {
            const inflowTarget = document.getElementById("adminProductsTableInflowNode");
            inflowTarget.innerHTML = "";

            let sorted = [...sysState.products].sort((a,b) => (a.priorityOrder || 0) - (b.priorityOrder || 0));

            sorted.forEach((p, idx) => {
                const tr = document.createElement("tr");
                tr.innerHTML = `
                    <td style="font-size:0.8rem; color:var(--text-muted)">${p.id}</td>
                    <td>
                        <div style="display:flex; align-items:center; gap:10px;">
                            <img src="${p.img}" style="width:36px; height:36px; object-fit:cover; border-radius:4px;">
                            <div style="font-weight:600; font-size:0.9rem;">${p.name}</div>
                        </div>
                    </td>
                    <td><span class="category-pill" style="padding:4px 10px; font-size:0.75rem;">${p.category}</span></td>
                    <td>
                        <div style="font-size:0.85rem; font-weight:700;">₹${p.offerPrice ? p.offerPrice : p.price}</div>
                        ${p.offerPrice ? `<span style="font-size:0.75rem; text-decoration:line-through; color:var(--text-muted)">₹${p.price}</span>` : ''}
                    </td>
                    <td>
                        <button class="category-pill" style="background:${p.status === 'In Stock' ? 'rgba(16,185,129,0.1)' : 'rgba(244,63,94,0.1)'}; color:${p.status === 'In Stock' ? 'var(--emerald)' : 'var(--rose)'}; border:none; padding:4px 8px; font-size:0.75rem;" onclick="toggleAdminProductStockStatus('${p.id}')">
                            ${p.status}
                        </button>
                    </td>
                    <td>
                        <button class="admin-action-btn" onclick="shiftAdminProductOrderingIndexPosition('${p.id}', -1)" title="Shift Up Index"><i class="fa-solid fa-arrow-up"></i></button>
                        <button class="admin-action-btn" onclick="shiftAdminProductOrderingIndexPosition('${p.id}', 1)" title="Shift Down Index"><i class="fa-solid fa-arrow-down"></i></button>
                        <button class="admin-action-btn" onclick="openProductMutationFormModalPortal('${p.id}')" title="Modify Record Metadata"><i class="fa-solid fa-pen-to-square"></i></button>
                        <button class="admin-action-btn" style="color:var(--rose)" onclick="deleteAdminProductDataNodeRecord('${p.id}')" title="Purge Record"><i class="fa-solid fa-trash-can"></i></button>
                    </td>
                `;
                inflowTarget.appendChild(tr);
            });
        }

        function toggleAdminProductStockStatus(idStr) {
            const idx = sysState.products.findIndex(p => p.id === idStr);
            if(idx === -1) return;
            sysState.products[idx].status = sysState.products[idx].status === "In Stock" ? "Out of Stock" : "In Stock";
            persistStateDataToStorageBlock("products", sysState.products);
            renderAdminInventoryMatrixDataRows();
            updateGlobalInterfaceLayout();
        }

        function shiftAdminProductOrderingIndexPosition(idStr, directionDeltaScalar) {
            const idx = sysState.products.findIndex(p => p.id === idStr);
            if(idx === -1) return;
            
            // Assign absolute sequences if parameters are undefined
            sysState.products.forEach((p, i) => { if(!p.priorityOrder) p.priorityOrder = i + 1; });
            
            const targetSwapIndex = idx + directionDeltaScalar;
            if(targetSwapIndex < 0 || targetSwapIndex >= sysState.products.length) return;

            // Invert ordering priorities values directly
            let currentPriority = sysState.products[idx].priorityOrder;
            sysState.products[idx].priorityOrder = sysState.products[targetSwapIndex].priorityOrder;
            sysState.products[targetSwapIndex].priorityOrder = currentPriority;

            persistStateDataToStorageBlock("products", sysState.products);
            renderAdminInventoryMatrixDataRows();
            updateGlobalInterfaceLayout();
        }

        function deleteAdminProductDataNodeRecord(idStr) {
            if(!confirm("Are you sure you want to delete this product?")) return;
            sysState.products = sysState.products.filter(p => p.id !== idStr);
            persistStateDataToStorageBlock("products", sysState.products);
            renderAdminInventoryMatrixDataRows();
            updateGlobalInterfaceLayout();
            spawnToastNotification("Product tracking matrix index successfully removed from storage node data records.");
        }

        function openProductMutationFormModalPortal(idStr = null) {
            const selectorNode = document.getElementById("pFormCategoryAssignmentSelector");
            selectorNode.innerHTML = "";
            sysState.categories.filter(c => c !== "All").forEach(cat => {
                const opt = document.createElement("option");
                opt.value = cat;
                opt.innerText = cat;
                selectorNode.appendChild(opt);
            });

            if(idStr) {
                const p = sysState.products.find(item => item.id === idStr);
                document.getElementById("pFormModalTitleTextContext").innerText = "Modify Existing Product Properties Context Matrix";
                document.getElementById("pFormTargetProductUniqueHashId").value = p.id;
                document.getElementById("pFormName").value = p.name;
                document.getElementById("pFormBasePrice").value = p.price;
                document.getElementById("pFormPromoOfferPrice").value = p.offerPrice || "";
                document.getElementById("pFormCategoryAssignmentSelector").value = p.category;
                document.getElementById("pFormImgUrlAddress").value = p.img;
                document.getElementById("pFormExtendedDescription").value = p.desc || "";
                document.getElementById("pFormIsBestSellerToggle").checked = !!p.isBestSeller;
                document.getElementById("pFormIsFeaturedToggle").checked = !!p.isFeatured;
            } else {
                document.getElementById("pFormModalTitleTextContext").innerText = "Append New Product Storage Context Node Entity";
                document.getElementById("productInventoryMutationProcessingPipelineForm").reset();
                document.getElementById("pFormTargetProductUniqueHashId").value = "";
            }
            document.getElementById("productFormOverlayModalContainer").classList.add("open");
        }

        document.getElementById("productInventoryMutationProcessingPipelineForm").onsubmit = (event) => {
            event.preventDefault();
            const targetId = document.getElementById("pFormTargetProductUniqueHashId").value;
            
            const payload = {
                name: document.getElementById("pFormName").value,
                price: parseFloat(document.getElementById("pFormBasePrice").value),
                offerPrice: parseFloat(document.getElementById("pFormPromoOfferPrice").value) || null,
                category: document.getElementById("pFormCategoryAssignmentSelector").value,
                img: document.getElementById("pFormImgUrlAddress").value,
                desc: document.getElementById("pFormExtendedDescription").value,
                isBestSeller: document.getElementById("pFormIsBestSellerToggle").checked,
                isFeatured: document.getElementById("pFormIsFeaturedToggle").checked,
            };

            if(targetId) {
                // Update mutation lifecycle configuration sequence routing pathway execution
                const matchingIdx = sysState.products.findIndex(p => p.id === targetId);
                sysState.products[matchingIdx] = { ...sysState.products[matchingIdx], ...payload };
                spawnToastNotification("Catalog item record mapping modified inside operational parameters.");
            } else {
                // Instantiation tracking setup initialization routing array structure append
                const generatedNewEntityNode = {
                    id: "p_" + Date.now(),
                    status: "In Stock",
                    priorityOrder: sysState.products.length + 1,
                    ...payload
                };
                sysState.products.push(generatedNewEntityNode);
                spawnToastNotification("New product element securely appended into system inventory array records.");
            }

            persistStateDataToStorageBlock("products", sysState.products);
            document.getElementById("productFormOverlayModalContainer").classList.remove("open");
            renderAdminInventoryMatrixDataRows();
            updateGlobalInterfaceLayout();
        };

        function renderAdminCategoryManagementRows() {
            const box = document.getElementById("adminCategoryTableInflowNode");
            box.innerHTML = "";
            sysState.categories.filter(c => c !== "All").forEach(cat => {
                const tr = document.createElement("tr");
                tr.innerHTML = `
                    <td><strong>${cat}</strong></td>
                    <td><button class="admin-action-btn" style="color:var(--rose)" onclick="deleteAdminCategoryLogicString('${cat}')"><i class="fa-solid fa-trash-can"></i> Retract Segment</button></td>
                `;
                box.appendChild(tr);
            });
        }

        document.getElementById("adminAddCategoryActionBtn").onclick = () => {
            const val = document.getElementById("adminNewCategoryInputField").value.trim();
            if(!val || sysState.categories.includes(val)) return;
            sysState.categories.push(val);
            persistStateDataToStorageBlock("categories", sysState.categories);
            document.getElementById("adminNewCategoryInputField").value = "";
            renderAdminCategoryManagementRows();
            updateGlobalInterfaceLayout();
        };

        function deleteAdminCategoryLogicString(catStr) {
            if(!confirm(`Purge logic classification "${catStr}"? Warning: Operational mappings will persist structural variables.`)) return;
            sysState.categories = sysState.categories.filter(c => c !== catStr);
            persistStateDataToStorageBlock("categories", sysState.categories);
            renderAdminCategoryManagementRows();
            updateGlobalInterfaceLayout();
        }

        function renderAdminStoreConfigurationForms() {
            const elementBox = document.getElementById("adminStoreSettingsFormPipelineContainer");
            elementBox.innerHTML = "";

            const labelsRefMapping = {
                name: "Company Legal Name Entity Title Descriptor",
                tagline: "Corporate Strategy Tagline Subtext Operational String",
                location: "Geographic Distribution Depot Postal Address Coordinates",
                phone: "System Operational Hotline / WhatsApp Routing Prefix",
                email: "System Automated Processing Transmission Vector Inbox Email",
                bannerImg: "Hero Layout Primary Image Context Graphic URL Address CDN Target",
                theme: "Default Structural Visual Styling Paradigm Theme Matrix Layout Scope Selector"
            };

            Object.keys(sysState.settings).forEach(settingKey => {
                const wrapNode = document.createElement("div");
                wrapNode.className = "form-group";
                if(settingKey === "theme") {
                    wrapNode.innerHTML = `
                        <label>${labelsRefMapping[settingKey]}</label>
                        <select id="configParamField_${settingKey}" class="form-control">
                            <option value="dark" ${sysState.settings[settingKey] === 'dark' ? 'selected' : ''}>Dark Aqua Premium Paradigm Profile</option>
                            <option value="light" ${sysState.settings[settingKey] === 'light' ? 'selected' : ''}>Light Minimalist Apple Style Core</option>
                            <option value="emerald" ${sysState.settings[settingKey] === 'emerald' ? 'selected' : ''}>Emerald Luxury Organic Matrix Theme</option>
                        </select>
                    `;
                } else {
                    wrapNode.innerHTML = `
                        <label>${labelsRefMapping[settingKey]}</label>
                        <input type="text" id="configParamField_${settingKey}" class="form-control" value="${sysState.settings[settingKey]}">
                    `;
                }
                elementBox.appendChild(wrapNode);
            });
        }

        document.getElementById("adminSaveGlobalConfigParametersActionBtn").onclick = () => {
            Object.keys(sysState.settings).forEach(settingKey => {
                const elementInputRef = document.getElementById(`configParamField_${settingKey}`);
                if(elementInputRef) sysState.settings[settingKey] = elementInputRef.value;
            });
            persistStateDataToStorageBlock("settings", sysState.settings);
            updateGlobalInterfaceLayout();
            spawnToastNotification("Global system operational configurations updated successfully.");
        };

        // IO Import Export Database Low Level Core Code Routines Execution Elements
        document.getElementById("systemActionExportDatabaseJsonBtn").onclick = () => {
            const dataToExtractObj = {
                products: sysState.products,
                categories: sysState.categories,
                settings: sysState.settings
            };
            const bString = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(dataToExtractObj));
            const downloadAnchorNode = document.createElement("a");
            downloadAnchorNode.setAttribute("href", bString);
            downloadAnchorNode.setAttribute("download", `SMART_AQUA_CART_DB_BACKUP_${Date.now()}.json`);
            document.body.appendChild(downloadAnchorNode);
            downloadAnchorNode.click();
            downloadAnchorNode.remove();
        };

        document.getElementById("systemActionImportDatabaseFileInput").onchange = (event) => {
            const fileReaderObj = new FileReader();
            fileReaderObj.onload = (e) => {
                try {
                    const parsedData = JSON.parse(e.target.result);
                    if(parsedData.products && parsedData.categories && parsedData.settings) {
                        sysState.products = parsedData.products;
                        sysState.categories = parsedData.categories;
                        sysState.settings = parsedData.settings;
                        
                        persistStateDataToStorageBlock("products", sysState.products);
                        persistStateDataToStorageBlock("categories", sysState.categories);
                        persistStateDataToStorageBlock("settings", sysState.settings);

                        alert("Structured processing metrics successfully imported and synchronized.");
                        window.location.reload();
                    } else {
                        alert("Structural Integration Failure: Provided data format mapping variables invalid.");
                    }
                } catch (err) {
                    alert("System Exception: Execution halted processing corrupted incoming file data streams.");
                }
            };
            fileReaderObj.readAsText(event.target.files[0]);
        };

        document.getElementById("systemActionClearResetFactoryStateBtn").onclick = () => {
            if(confirm("CRITICAL PROTOCOL TRIGGERED: Fully execute destructive system database wipe sequence back to default initialization profiles?")) {
                localStorage.clear();
                window.location.reload();
            }
        };

        // Client User Interface Control Triggers Mapping & Layout Wireframe Binding Updates
        document.getElementById("openCartBtn").onclick = () => document.getElementById("cartDrawer").classList.add("open");
        document.getElementById("closeCartBtn").onclick = () => document.getElementById("cartDrawer").classList.remove("open");
        document.getElementById("openWishlistBtn").onclick = () => document.getElementById("wishlistDrawer").classList.add("open");
        document.getElementById("closeWishlistBtn").onclick = () => document.getElementById("wishlistDrawer").classList.remove("open");
        document.getElementById("closeQuickViewBtn").onclick = () => document.getElementById("quickViewModal").classList.remove("open");
        document.getElementById("closeCheckoutBtn").onclick = () => document.getElementById("checkoutModal").classList.remove("open");
        document.getElementById("closeProductFormModalBtn").onclick = () => document.getElementById("productFormOverlayModalContainer").classList.remove("open");
        document.getElementById("adminAddNewProductTrigger").onclick = () => openProductMutationFormModalPortal();
        document.getElementById("exitAdminPanelBtn").onclick = () => document.getElementById("adminControlCenterPanel").style.display = "none";

        document.getElementById("storeSearchInput").oninput = (e) => {
            sysState.searchQuery = e.target.value;
            renderCatalogProductCardsGrid();
        };

        document.getElementById("triggerCheckoutBtn").onclick = () => {
            if(sysState.cart.length === 0) {
                alert("Cart processing queue is currently unpopulated.");
                return;
            }
            document.getElementById("cartDrawer").classList.remove("open");
            document.getElementById("checkoutModal").classList.add("open");

            // Compile human legible format records array summaries cleanly down into the pipeline inputs
            let textSummaryString = "";
            let runningPriceTotal = 0;

            sysState.cart.forEach((item, index) => {
                const p = sysState.products.find(prod => prod.id === item.id);
                if(!p) return;
                const cost = p.offerPrice ? p.offerPrice : p.price;
                const net = cost * item.qty;
                runningPriceTotal += net;
                textSummaryString += `[${index + 1}] ITEM REFERENCE: ${p.name} | REQUESTED QUANTITY: ${item.qty} units | BASE VALUE FACTOR: ₹${cost} | CUMULATIVE: ₹${net}\n`;
            });

            document.getElementById("serializedCartContentField").value = textSummaryString;
            document.getElementById("serializedTotalCostField").value = `₹${runningPriceTotal}/- INR Total Value Metric Evaluation Summary`;
        };

        // Formspree Post Transmission Redirect Cleanup Framework Engine Pipeline Logic Hook
        document.getElementById("checkoutFormProfile").onsubmit = function() {
            spawnToastNotification("Transmitting compiled legal logistics information metrics down routing vectors...");
            
            // Build high availability direct programmatic fallback access trigger matrix URL to WhatsApp client application
            setTimeout(() => {
                let customerName = document.getElementById("custNameField").value;
                let whatsappRedirectMessageTargetAddress = `https://wa.me/91${sysState.settings.phone}?text=${encodeURIComponent(
                    `Hello ${sysState.settings.name}, I have successfully transmitted an order validation form map sequence through the online portal system registry.\n\nIdentity Profile Context: ${customerName}\n\nPlease confirm availability and log processing vectors for dispatch execution.`
                )}`;
                
                // Flush local cart cache states safely post transmission workflow tracking termination metrics
                sysState.cart = [];
                persistStateDataToStorageBlock("cart", sysState.cart);
                updateGlobalInterfaceLayout();
                
                document.getElementById("checkoutModal").classList.remove("open");
                alert("Order Routing Processing Executed successfully. Relocating context path to confirmation service channel channel pipelines.");
                window.location.href = whatsappRedirectMessageTargetAddress;
            }, 800);
        };

        // Dynamic Interface Adaptive Component Binding Elements Logic
        window.onscroll = () => {
            const h = document.getElementById("mainHeader");
            const topBtn = document.getElementById("scrollToTopTriggerButtonElement");
            
            if(window.scrollY > 50) {
                h.classList.add("scrolled");
            } else {
                h.classList.remove("scrolled");
            }

            if(window.scrollY > 400) {
                topBtn.classList.add("visible");
            } else {
                topBtn.classList.remove("visible");
            }
        };

        document.getElementById("scrollToTopTriggerButtonElement").onclick = () => window.scrollTo({top: 0, behavior: 'smooth'});

        document.getElementById("toggleThemeBtn").onclick = () => {
            sysState.settings.theme = sysState.settings.theme === "dark" ? "light" : "dark";
            persistStateDataToStorageBlock("settings", sysState.settings);
            updateGlobalInterfaceLayout();
        };

        // Tab Navigation Selection Controllers Layer inside Operations Control Dash
        document.querySelectorAll(".admin-nav-item").forEach(navNode => {
            navNode.onclick = () => {
                document.querySelectorAll(".admin-nav-item").forEach(n => n.classList.remove("active"));
                document.querySelectorAll(".admin-view").forEach(v => v.classList.remove("active"));
                
                navNode.classList.add("active");
                document.getElementById(navNode.getAttribute("data-target")).classList.add("active");
            };
        });

        // Initialize Core Engine Bootstrap System Loading Processing Matrices Segments execution
        window.onload = () => {
            bootstrapDatabaseEngine();
            updateGlobalInterfaceLayout();
        };
    </script>
</body>
</html> SMART-AQUARIUM-KARAD-
