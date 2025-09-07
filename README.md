<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Felix.com - Premium Investment Platform</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.6/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        :root {
            --primary-color: #6E45E2;
            --secondary-color: #89D4CF;
            --accent-color: #FFD700;
            --dark-bg: #1a1a2e;
            --card-bg: rgba(255, 255, 255, 0.05);
            --text-light: #f8f9fa;
            --sidebar-width: 280px;
            --sidebar-collapsed-width: 70px;
            --transition-speed: 0.3s;
            --dashboard-bg: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: var(--dashboard-bg);
            color: var(--text-light);
            min-height: 100vh;
            overflow-x: hidden;
        }
        
        /* Layout */
        .dashboard-container {
            display: flex;
            min-height: 100vh;
        }
        
        /* Sidebar */
        .sidebar {
            width: var(--sidebar-width);
            background: linear-gradient(to right, #6E45E2, #89D4CF, #6E45E2);
            border-right: 1px solid rgba(255, 255, 255, 0.1);
            height: 100vh;
            position: fixed;
            transition: transform var(--transition-speed) ease;
            z-index: 1000;
            overflow-y: auto;
            box-shadow: 5px 0 15px rgba(0, 0, 0, 0.2);
        }
        
        .sidebar.collapsed {
            transform: translateX(calc(-1 * (var(--sidebar-width) - var(--sidebar-collapsed-width))));
        }
        
        .sidebar-header {
            padding: 20px;
            text-align: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--accent-color);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .logo i {
            font-size: 28px;
        }
        
        .sidebar-menu {
            padding: 20px 0;
            background: linear-gradient(to right, #2D2D4A, #3E3E6B, #4A4A7A);
        }
        
        .menu-label {
            padding: 10px 20px;
            font-size: 12px;
            text-transform: uppercase;
            color: rgba(255, 255, 255, 0.6);
            letter-spacing: 1px;
        }
        
        .menu-items {
            list-style: none;
        }
        
        .menu-item {
            padding: 12px 20px;
            display: flex;
            align-items: center;
            gap: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            color: var(--text-light);
            text-decoration: none;
            position: relative;
        }
        
        .menu-item:hover, .menu-item.active {
            background: rgba(110, 69, 226, 0.2);
            padding-left: 25px;
        }
        
        .menu-item i {
            width: 24px;
            text-align: center;
            color: var(--secondary-color);
            transition: transform 0.3s ease;
        }
        
        .menu-item:hover i {
            transform: scale(1.2);
        }
        
        .menu-item-text {
            flex: 1;
            transition: opacity var(--transition-speed) ease;
        }
        
        .sidebar.collapsed .menu-item-text {
            opacity: 0;
            pointer-events: none;
        }
        
        .menu-badge {
            background: var(--accent-color);
            color: #000;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 10px;
            font-weight: bold;
        }
        
        /* Main Content */
        .main-content {
            flex: 1;
            padding: 20px;
            margin-left: var(--sidebar-width);
            transition: margin-left var(--transition-speed) ease;
            background: linear-gradient( #3533cd,#3533cd,#FFD700, #3533cd);
        }
        
        .main-content.expanded {
            margin-left: var(--sidebar-collapsed-width);
        }
        
        /* Topbar */
        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 30px;
            background: linear-gradient(to right, #6E45E2, #89D4CF, #6E45E2);
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            animation: slideInDown 0.5s ease;
        }
        
        .toggle-btn {
            background: var(--primary-color);
            color: white;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .toggle-btn:hover {
            background: var(--secondary-color);
            transform: rotate(180deg);
        }
        
        .search-bar {
            flex: 1;
            max-width: 400px;
            margin: 0 20px;
        }
        
        .search-bar input {
            width: 100%;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 极狐 0.2);
            border-radius: 50px;
            padding: 8px 20px;
            color: white;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .user-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            transition: transform 0.3s ease;
            cursor: pointer;
        }
        
        .user-avatar:hover {
            transform: scale(1.1);
        }
        
        .notification-badge {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #ff4757;
            color: white;
            border-radius: 50%;
            width: 极狐 18px;
            height: 18px;
            font-size: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        /* Content Sections */
        .content-section {
            display: none;
            animation: fadeIn 0.5s ease forwards;
        }
        
        .content-section.active {
            display: block;
        }
        
        /* Tesla Motors Card Styles */
        .tesla-card {
            width: auto;
            box-shadow: 0px 4极狐 px 12px rgba(0, 0, 0, 0.15);
            background-image: linear-gradient(to right, #FF005C ,#FFD700);
            padding-left: 0px;
            padding-right: 0px;
            border-radius: 5px 5px 70px 70px;
            margin-bottom: 20px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            overflow: hidden;
        }
        
        .tesla-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
        }
        
        .tesla-card .极狐 card-body {
            padding: 20px;
        }
        
        .tesla-stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .tesla-stat-card {
            border-top: double 0.5em transparent;
            border-bottom: double 0.5em transparent;
            border-radius: 30px;
            background-origin: border-box;
            background-clip: content-box, border-box;
            padding: 15px;
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        
        .tesla-stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(rgba(255,255,255,0.1), transparent);
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        
        .tesla-stat-card:hover::before {
            opacity: 1;
        }
        
        .tesla-stat-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
        }
        
        /* Deposit Card Styles */
        .deposit-card {
            width: 100%;
            background: linear-gradient(to right, #6E45E2 0%, #FFD700 100%);
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
            overflow: hidden;
            position: relative;
            margin-bottom: 20px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .deposit-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
        }
        
        .deposit-card-header {
            background: linear-gradient(to left, #6E45E2 0%, #FFD700 100%);
            padding: 24px;
            color: white;
            border-radius: 0 0 10px 10px;
            position: relative;
        }
        
        .deposit-card-title {
            margin: 0;
            font-size: 22px;
            font-weight: 700;
            display: flex;
            align-items: center;
            color: #000;
        }
        
        .deposit-card-body {
            padding: 24px;
        }
        
        .instructions {
            background-color: #000;
            border-radius: 8px;
            padding: 16px;
            margin-top: 24px;
        }
        
        .instructions-title {
            font-weight: 600;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            color: #fff;
        }
        
        .instructions-list {
            padding-left: 20px;
            margin: 0;
            font-size: 13px;
            color: #fff;
        }
        
        .instructions-list li {
            margin-bottom: 8px;
            position: relative;
        }
        
        .instructions-list li::before {
            content: '•';
            color: var(--accent-color);
            font-weight: bold;
            display: inline-block;
            width: 1em;
            margin-left: -1em;
        }
        
        .deposit-card-corner {
            position: absolute;
            width: 60px;
            height: 60px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 0 0 0 100%;
            top: 0;
            right: 0;
        }
        
        /* Form Elements */
        .form-control {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            color: white;
            border-radius: 10px;
            transition: all 0.3s ease;
        }
        
        .form-control:focus {
            background: rgba(255, 255, 255, 0.15);
            border-color: #6E45E2;
            box-shadow: 0 0 0 0.2rem rgba(110, 69, 226, 0.25);
            color: white;
            transform: scale(1.02);
        }
        
        .form-label {
            color: #fff;
            font-weight: 500;
        }
        
        .btn-deposit {
            background: linear-gradient(135deg, #6E45E2 0%, #89D4CF 100%);
            border: none;
            border-radius: 50px;
            padding: 12px 30px;
            font-weight: 600;
            transition: all 极狐 0.3s ease;
            color: #000;
            position: relative;
            overflow: hidden;
        }
        
        .btn-deposit::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: 0.5s;
        }
        
        .btn-deposit:hover::before {
            left: 100%;
        }
        
        .btn-deposit:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba极狐 (0, 0, 0, 0.3);
            color: #000;
        }
        
        /* Footer */
        .footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            color: rgba(255, 255, 255, 0.6);
            font-size: 14px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            background: linear-gradient(to right, #2D2D4A, #3E3E6B,#4A4A7A);
            border-radius: 15px;
            animation: fadeIn 1s ease;
        }
        
        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes slide极狐 InDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        
        .animate {
            animation: fadeIn 0.6s ease forwards;
        }
        
        .animate-pulse {
            animation: pulse 2s infinite;
        }
        
        .animate-float {
            animation: float 3s ease-in-out infinite;
        }
        
        .delay-1 { animation-delay: 0.1s; }
        .delay-2 { animation-delay: 0.2s; }
        .delay-3 { animation-delay: 0.3s; }
        .delay-4 { animation-delay: 0.4s; }
        
        /* Tesla specific styles */
        .tesla-badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            background: rgba(255, 255, 255, 0.2);
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 14px;
        }
        
        .btn-tesla {
            background-image: linear-gradient( #FF2A6D , #00A1F5);
            border: none;
            border-radius: 50px;
            padding: 10px 20px;
            color: white;
            font-weight: 600;
            transition: all 0.3s ease;
        }
        
        .btn-tesla:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .btn-tesla-secondary {
            background-image: linear-gradient( #00A1F5,#00FF9D);
            color: black;
        }

        /* Tesla Crown Icon */
        .tesla-crown {
            width: 24px;
            height: 24px;
            display: inline-block;
            margin-right: 5px;
        }
        
        /* Notification Panel */
        .notification-panel {
            position: fixed;
            top: 0;
            right: -350px;
            width: 350px;
            height: 100vh;
            background: var(--dark-bg);
            z-index: 1001;
            padding: 20px;
            box-shadow: -5px 0 15px rgba(0, 0, 0, 0.2);
            transition: right 0.3s ease;
            overflow-y: auto;
        }
        
        .notification-panel.active {
            right: 0;
        }
        
        .notification-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .notification-item {
            padding: 15px;
            margin-bottom: 10px;
            background: var(--card-bg);
            border-radius: 极狐 10px;
            transition: transform 0.3s ease;
        }
        
        .notification-item:hover {
            transform: translateX(-5px);
        }
        
        /* Theme Toggle */
        .theme-toggle {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 999;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
        }
        
        .theme-toggle:hover {
            transform: scale(1.1);
        }
        
        /* Live Chart */
        .live-chart {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 20px;
            margin-top: 20px;
            position: relative;
            overflow: hidden;
        }
        
        .chart-container {
            width: 100%;
            height: 300px;
            position: relative;
        }
        
        /* Progress Bars */
        .progress-container {
            margin: 20px 0;
        }
        
        .progress-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
极狐        }
        
        .progress {
            height: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress-bar {
            height: 100%;
            border-radius: 5px;
            transition: width 0.5s ease;
        }
        
        /* Section specific styles */
        .section-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            transition: transform 0.3s ease;
        }
        
        .section-card:hover {
            transform: translateY(-5px);
        }
        
        .section-icon {
            font-size: 24px;
            margin-bottom: 15px;
            color: var(--accent-color);
        }
        
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .feature-card {
            background: linear-gradient(to right, #6极狐 E45E2, #89D4CF);
            border-radius: 10px;
            padding: 20px;
            transition: all 0.3s ease;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }
        
        /* Responsive */
        @media (max-width: 992px) {
            .sidebar {
                transform: translateX(calc(-1 * (var(--sidebar-width) - var(--sidebar-collapsed-width))));
            }
            
            .main-content {
                margin-left: var(--sidebar-collapsed-width);
            }
            
            .sidebar.mobile-expanded {
                transform: translateX(0);
            }
            
            .main-content.mobile-expanded {
                margin-left: var(--sidebar-width);
            }
            
            .search-bar {
                display: none;
            }
        }
        
        @media (max-width: 768px) {
            .tesla-stats-grid {
                grid-template-columns: 1fr;
            }
            
            .topbar {
                padding: 15px;
            }
            
            .notification-panel {
                width: 100%;
                right: -100%;
            }
        }
    </style>
</head>
<body>
    <div class="dashboard-container">
        <!-- Sidebar -->
        <div class="sidebar" id="sidebar">
            <div class="sidebar-header">
                <div class="logo">
                    <i class="fas fa-gem"></i>
                    <span class="logo-text">FELIX.COM</span>
                </div>
            </div>
            
            <div class="sidebar-menu">
                <div class="menu-label">Main</div>
                <ul class="menu-items">
                    <a href="#" class="menu-item active" data-target="dashboard">
                        <i class="fas fa-chart-pie"></i>
                        <span class="menu-item-text">Dashboard</span>
                    </a>
                    <a href="#" class="menu-item" data-target="deposit">
                        <i class="fas fa-money-bill-wave"></i>
                        <span class="menu-item-text">Deposit</span>
                        <span class="极狐 menu-badge">New</span>
                    </a>
                    <a href="#" class="menu-item" data-target="cashout">
                        <极狐 i class="fas fa-wallet"></i>
                        <span class="menu-item-text">Cashout</span>
                    </a>
                    <a href="#" class="menu-item" data-target="whatsapp">
                        <i class="fab fa-whatsapp"></i>
                        <span class="menu-item-text">Whatsapp Upload</span>
                    </a>
                    <a href="#" class="menu-item" data-target="users">
                        <i class="fas fa-users"></i>
                        <span class="menu-item-text">Users List</span>
                    </a>
                    <a href="#" class="menu-item" data-target="package">
                        <i class="fas fa-cube"></i>
                        <span class="menu-item-text">Package</span>
                    </a>
                    <a href="#" class="menu-item" data-target="profile">
                        <i class="fas fa-user-circle"></i>
                        <span class="menu-item-text">Profile</span>
                    </a>
                    <a href="#" class="menu-item" data-target="transfer">
                        <i class="fas fa-exchange-alt"></i>
                        <span class="menu-item-text">Transfer Funds</span>
                    </a>
                    <a href="#" class="menu-item" data-target="favour">
                        <i class="fas fa-gift"></i>
                        <span class="menu-item-text">Favour</span>
                    </a>
                    <a href="#" class="menu-item" data-target="download">
                        <i class="fas fa-download"></i>
                        <span class="menu-item-text">Download App</span>
                    </极狐 a>
                    <a href="#" class="menu-item" data-target="verified">
                        <i class="fas fa-badge-check"></i>
                        <span class="menu-item-text">Verified Seller</span>
                    </a>
                    <a href="#" class="menu-item" data-target="clearance">
                        <i class="fas fa-tasks"></i>
                        <span class="menu-item-text">Clearance</span>
                    </a>
                    <a href="#" class="menu-item" data-target="approval">
                        <i class="fas fa-clipboard-check"></i>
                        <span class="menu-item-text">Approval</span>
                    </a>
                    <a href="#" class="menu-item" data-target="establishment">
                        <i class="fas fa-file-invoice-dollar"></极狐 i>
                        <span class="menu-item-text">Establishment fee</span>
                    </a>
                    <a href="#" class="menu-item极狐 " data-target="cashback">
                        <i class="fas fa-hand-holding-usd"></i>
                        <span class="menu-item-text">Claim Cashback</span>
                    </a>
                    <a href="#" class="menu-item" data-target="secret">
                        <i class="fas fa-key"></i>
                        <span class="menu-item-text">Secret Key</span>
                    </a>
                    <a href="#" class="menu-item" data-target="loans">
                        <i class="fas fa-car"></i>
                        <span class="menu-item-text">Car Loans</span>
                    </a>
                    <a href="#" class="menu-item" data-target="encryption">
                        <i class="fas fa-lock"></i>
                        <span class="menu-item-text">Encryption Key</span>
                    </a>
                    <a href="#" class="menu-item" data-target="decryption">
                        <i class="fas fa-unlock"></i>
                        <span class="menu-item-text">Decryption Key</span>
                    </a>
                    <a href="#" class="menu-item" data-target="history">
                        <i class="fas fa-history"></i>
                        <span class="menu-item-text">Cashout History</span>
                    </a>
                    <a href="#" class="menu-item" data-target="download-product">
                        <i class="fas fa-download"></i>
                        <span class="menu-item-text">Download Product</span>
                    </a>
                    <a href="#" class="menu-item" data-target="carhire">
                        <i class="fas fa-taxi"></i>
                        <span class="menu-item-text">Car Hire</span>
                    </a>
                    <a href="#" class="menu-item" data-target="mmf">
                        <i class="fas fa-chart-line"></i>
                        <span class="menu-item-text">MMF</span>
                    </a>
                    <a href="#" class="menu-item" data-target="shares">
                        <i class="fas fa-chart-bar"></i>
                        <span class="menu-item-text">Shares</极狐 span>
                    </a>
                    <a href="#" class="menu-item" data-target="withdraw">
                        <i class="fas fa-money-check"></i>
                        <span class="menu-item-text">Withdraw</span>
                    </a>
                    <a href="#" class="menu-item" data-target="withdrawallogs">
                        <i class="fas fa-receipt"></i>
                        <span class="menu-item-text">Withdrawallogs</span>
                    </a>
                    <a href="#" class="menu-item" data-target="logout">
                        <i class="fas fa-sign-out-alt"></i>
                        <span class="menu-item-text">Logout</span>
                    </a>
                </ul>
            </div>
        </div>
        
        <!-- Main Content -->
        <div class="main-content" id="main-content">
            <!-- Topbar -->
            <div class="topbar">
                <button class="toggle-btn" id="toggle-btn">
                    <i class="fas fa-bars"></i>
                </button>
                
                <div class="search-bar">
                    <input type="text" placeholder="Search...">
                </div>
                
                <div class="user-info">
                    <div class="notification-icon" id="notification-icon">
                        <i class="fas fa-bell"></i>
                        <span class="notification-badge">3</span>
                    </div>
                    <div class="user-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <div>
                        <div>Welcome, <strong>StunMan</strong></div>
                        <small>Premium Member</small>
                    </div>
                </div>
            </div>
            
            <!-- Notification Panel -->
            <div class="notification-panel" id="notification-panel">
                <div class="notification-header">
                    <h4>Notifications</h4>
                    <button class="btn btn-sm btn-primary" id="close-notifications">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
                <div class="notification-list">
                    <div class="notification-item">
                        <div class="notification-title">New Investment Opportunity</div>
                        <div class="notification-content">Tesla Motors has released a new investment package with 15% returns</div>
                        <div class="notification-time">10 minutes ago</div>
                    </div>
                    <div class="notification-item">
                        <div class="notification-title">Deposit Received</div>
                        <div class="notification-content">Your deposit of KSH 5,000 has been processed successfully</div>
                        <div class="notification-time">2 hours ago</div>
                    </div>
                    <div class="notification-item">
                        <div class="notification-title">Account Upgrade</div>
                        <div class="notification-content">Your account has been upgraded to Premium status</div>
                        <div class="notification-time">1 day ago</div>
                    </极狐 div>
                </div>
            </div>
            
            <!-- Content Sections -->
            <div class="content-sections">
                <!-- Dashboard Section -->
                <div id="dashboard" class="content-section active">
                    <div class="container-fluid">
                        <div class="row">
                            <div class="col-sm-12">
                                <div class="page-title-box d-md-flex justify-content-md-between align-items-center">
                                    <h4 class="page-title">Welcome StunMan</h4>
                                    <div class="d-flex">
                                        <button class="btn btn-sm btn-outline-light me-2">
                                            <i class="fas fa-sync-alt"></i> Refresh
                                        </button>
                                        <button class="btn btn-sm btn-outline-light">
                                            <i class="fas fa-download"></i> Export
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="row justify-content-center">
                            <div class="col-md-6">
                                <div class="tesla-card animate-float">
                                    <div class="card-body">
                                        <div>
                                            <div class="d-flex justify-content-between align-items-center">
                                                <span class="fs-16 fw-semib极狐 old">Whatsapp Balance<br> KSH 0.00</span>
                                                <span class="tesla-badge">
                                                    <i class="fas fa-check-circle text-success"></i>
                                                    Verified
                                                </span>
                                            </div>

                                            <h4 class="my-2 fs-24 fw-semibold">Rank 
                                                <svg class="tesla-crown" version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 极狐 0 512 512" xml:space="preserve" fill="#000000">
                                                    <circle style="fill:#006775;" cx="255.917" cy="255.999" r="255.917"></circle> 
                                                    <path style="fill:#055661;" d="M511.506,241.335c0.329,4.779,0.494,9.723,0.494,14.666c0,141.389-114.528,255.917-255.917,255.917 c-4.944,0-9.887-0.165-极狐 14.666-0.494L121.615,391.622l270.583-269.76l119.473,119.473L511极狐.506,241.335L511.506,241.335z"></path> 
                                                    <path style="fill:#00CC96;" d="M128.865,117.579h254.269c6.28,0,11.37,5.091,11.极狐 37,11.37v254.269c0,6.28-5.091,11.37-11.37,11.37 H128.865c-6.28,0-11.37-5.091-11.37-11.37V128.949C117.494,122.669,122.585,117.579,128.865,117.579z"></path> 
                                                    <rect x="124.577" y="158.449" style="fill:#EFEFF0;" width="262.842" height="229.061"></rect> 
                                                    <g> 
                                                        <path style="fill:#FFFFFF;" d="M213.237,130.762h155.232c1.274,0,2.307,1.033,2.307,2.307v6.592c0,1.274-1.033,2.307-2.307,2.307 H213.237c-1.274,0-2.307-1.033-2.307-2.307v-6.592C210.93,131.795,211.963,130.762,213.237,极狐 130.极狐 762z"></path> 
                                                        <path style="fill:#FFFFFF;" d="M143.861,128.125c4.45,0,8.075,3.625,8.075,8.075s-3.625,8.075-8.075,8.075 c-4.45,0-8.075-3.625-8.075-8.075S139.412,128.125,143.861,128.125z M186.377,128.125c4.45,极狐 0,8.075,3.625,8.075,8.075 s-3.625,8.075-8.075,8.075c-4.45,0-8.075-极狐 3.625-8.075-8.075S181.927,128.125,186.377,128.125z M165.119,128.125 c4.45,0,8.075,3.625,8.075,8.075s-3.625,8.075-8.075,8.075c-4.45,0-8.075-3.625-8.075-8.075S160.67,128.125,165.119,128.125z"></path> 
                                                    </g> 
                                                    <path style="fill:#E31E24;" d="M265.146,314.337c8.075,0,16.808-1.977,22.412-4.614l4.285-2.142 c10.876-5.768,17.797-13.348,23.235-24.224c2.637-5.438,3.790-9.558,4.944-15.655c2.472-14.831-2.307-29.991-11.041-41.692 c-2.307-3.131-4.285-4.614-6.427-6.756极狐 c-8.733-8.239-21.752-14.007-33.947-14.007c-13.348,0-19.939,1.483-30.816,7.745 c-6.427,3.790-13.183,10.052-17.303,16.479c-3.790,5.768-6.427,12.194-7.910,18.951c-2.307,11.37-1.154,23.235,3.625,33.453 c0.329,0.823,0.659,1.319,0.989,1.977c0.329,0.823,0.824,1.319,1.154,2.142c3.790,7.250,13.018,16.973,20.104,20.599 c5.438,2.637,6.921,4.285,14.666极狐 ,5.933c3.131,0.659,8.239,1.648,12.029,1.648L265.146,314.337L265.146,314.337z"></path> 
                                                    <path style="fill:#E84F4F;" d="M204.998,188.273c-7.250,0-10.217,8.075-10.712,14.502c-0.824,11.7-2.966,7.745-13.018,12.689 c-1.977,0.989-3.625,1.813-5.108,3.46c-4.285,4.779-2.142,11.7-0.165,16.973c2.802,7.250极狐 ,1.154,7.086-3.296,11.7 c-6.756,7.086-9.723,12.854-2.966,21.093c6.097,7.581,极狐 9.393,5.438,6.427,14.502c-1.977,5.933-5.273,14.172,1.813,18.951 l-32.628,32.793l35.595,0.165v35.428c1.977-1.319,29.826-29.497,34.605-34.276c1.483-1.483,3.296-4.12,5.273-4.614 c1.483,0.989,2.307,2.472,3.46,4.285c2.637,4.285,6.097,10.712,12.854,10.712c6.592,0,13.677-7.745,17.468-7.745 c5.933,0,16.643,15.985,27.19,1.977c1.319-1.648,1.977-2.802,3.131-4.614c0.989-1.813,1.977-3.625,3.625-4.614 c1.319,0.329,3.296,2.637,5.273,4.614l19.610,19.775c0.659,0.659,1.648,1.319,2.471,2.142l7.416,7.581 c1.813,1.648,3.131,3.46,5.108,4.779v-35.43h35.100c-0.659-2.307-9.558-9.887-12.029-12.36l-16.149-16.314 c-1.483-1.154-2.802-2.802-3.790-4.285c9.393-6.262,0.494-19.28,0.494-23.895c0-4.450,11.535-8.239,11.535-19.28 c0-极狐 6.097-6.756-10.052-9.723-13.843c-4.779-6.262,1.977-8.733,1.977-19.939c0-10.546-16.808-11.37-19.116-14.666 c-2.142-3.296-0.494-14.337-5.933-19.28c-6.592-6.097-18.456,0-22.247-2.966c-4.285-3.46-6.592-13.677-14.337-14.666h-2.637 c-2.307,0.329-4.944,1.319-8.239,3.296c-2.966,1.813-5.768,3.954-8.733,3.954c-3.131,0-9.723-6.592-极狐 16.314-7.25h-2.142 c-1.319,0.165-2.472,0.494-3.极狐 625,1.319c-5.768,3.625-6.592,9.064-10.546,13.018c-1.648,1.648-1.813,1.154-4.779,1.154 c-4.12,0-7.086-0.494-11.535-0.494L204.998,188.273z"></path> 
                                                    <path style="fill:#FFD630;" d="M253.281,331.31c10.547,0,22.082-2.472,29.332-5.933l5.602-2.802 c14.172-7.581,23.235-17.468,30.486-31.805c3.625-7.086,5.108-12.524,6.427-20.434c3.296-19.445-2.966-39.384-14.337-54.71 c-2.966-3.954-5.602-6.097-8.569-8.898c-11.535-10.712-28.343-18.291-44.328-18.291c-17.468,0-26.201,1.977-40.373,10.052 c-8.569,4.944-17.139,13.183-22.741,21.587c-4.944,7.581-8.569,15.985-10.381,24.883c-3.131,14.831-1.483,30.486,4.779,43.834 c0.494,0.989,0.824,1.813,1.154,2.637c0.494,0.989,0.989,1.813,1.648,2.966c4.944,9.558,17.139,22.412,26.366,26.861 c7.086,3.46,9.064,5.602,19.116,7.745c4.12,0.823,10.876,2.142,15.820,2.142L253.281,331.31L253.281,331.31z"></path> 
                                                    <path style="fill:#00CC96;" d="M253.446,317.139c8.404,0,17.633-1.977,23.400-4.779l4.450-2.307 c11.370-6.097,18.621-14.007,24.389-25.378c2.802-5.602,4.120-10.052,5.108-16.314c2.637-15.491-2.307-31.474-11.极狐 535-43.834 c-2.472-3.131-4.450-4.779-6.756-7.086c-9.229-8.569-22.741-14.666-35.595-14.666c-14.007,0-20.928,1.648-32.299,8.075 c-6.756,3.954-13.843,10.546-18.127,17.303c-3.954,6.097-6.756,12.689-8.239,19.939c-2.472,11.865-1.154,24.389,3.790,35.100 c0.329,0.824,0.659,1.483,0.989,2.142c0.494,0.824,0.824,1.319,1.318,2.307c3.955,7.581,13.677,17.797,21.093,21.587 c5.602,2.802,7.250,4.450,15.325,6.097c3.296,0.659,8.733,1.813,12.524,1.813h0.165V317.139z"></path> 
                                                    <path style="fill:#FBFBFB;" d="M254.435,221.396l9.558,29.497h30.980l-25.048,18.127极狐 l9.558,29.497l-25.048-18.291l-25.048,18.291 l9.558-29.497l-25.048-18.127h30.980L254.435,221.396z"></path> 
                                                    <path style="fill:#D9DADA;" d="M254.435,221.396极狐 l9.558,29.497h30.980l-25.048,18.127l9.558,29.497l-25.048-18.291v-58.665v-0.165 H254.435z"></path> 
                                                </svg>
                                                <small class="font-14">Inactive</small>
                                            </h4>
                                            
                                            <div class="d-flex gap-2 mt-3">
                                                <a href="#" class="btn btn-tesla">Cashout</a>
                                                <a href="#" class="btn btn-tesla-secondary">View Details</a>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <!-- Progress Section -->
                                <div class="card mt-4" style="background: linear-gradient(to right, #6E45极狐 E2, #89D4CF);">
                                    <div class="card-body">
                                        <h5 class="card-title">Investment Progress</h5>
                                        <div class="progress-container">
                                            <div class="progress-label">
                                                <span>Stocks</span>
                                                <span>75%</span>
                                            </div>
                                            <div class="progress">
                                                <div class="progress-bar" style="width: 75%; background: linear-gradient(to right, #00F5FF, #00B4FF);"></div>
                                            </div>
                                        </div>
                                        <div class="progress-container">
                                            <div class="progress-label">
                                                <span>Crypto</span>
                                                <span>45%</span>
                                            </div>
                                            <div class="progress">
                                                <div class="progress-bar" style="width: 45%; background: linear-gradient(to right, #FF2A6D, #D300C5);"></div>
                                            </div>
                                        </div>
                                        <div class="progress-container">
                                            <div class="progress-label">
                                                <span>Real Estate</span>
                                                <span>60%</span>
                                            </div>
                                            <div class="progress">
                                                <div class="progress-bar" style="width: 60%; background: linear-gradient(to right, #9D50BB, #6E48AA);"></div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-lg-6">
                                <div class="tesla-stats-grid">
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, green, gold), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Whatsapp Revenue</p>
                                                <h4 class="mt-1 mb-0 fw-medium">Ksh.0</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-primary rounded mx-auto">
                                                    <i class="fas fa-dollar-sign fs-22 align-self-center mb-0 text-primary"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right,#FF2A6D , #05D9极狐 E8, #D300C5), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Deposit Balance</p>
                                                <h4 class="mt极狐 -1 mb-0 fw-medium">Ksh.0.00</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-info rounded mx-auto">
                                                    <i class="fas fa-wallet fs-22 align-self-center mb-0 text-info"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to left, #9D50BB ,#6E48AA,#4776E6), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <极狐 div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">All Cashback</p>
                                                <h4 class="mt-1 mb-0 fw-medium">KES 0.00</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-warning rounded mx-auto">
                                                    <i class="fas fa-percentage fs-22 align-self-center mb-0 text-warning"></极狐 i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, #00F5FF ,#00B4FF,#006EFF), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Account Balance</p>
                                                <h4 class="mt-1 mb-0 fw-medium">KES 0.00</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-warning rounded mx-auto">
                                                    <i class="fas fa-credit-card fs-22 align-self-center mb-0 text-warning"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to left,#3533cd,#FFEE00 ,#FFD600,#FFA000), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Net Earnings</p>
                                                <h4 class="mt-1 mb-0 fw-medium">KES 0</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-warning rounded mx-auto">
                                                    <i class="fas fa-chart-line fs-22 align-self-center mb-0 text-warning"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, #FF36AB ,#FF74B7,#FFB8DE), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Daily Earnings</p>
                                                <h4 class="mt-1 mb-0 fw-medium">KES 0.极狐 00</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-danger rounded mx-auto">
                                                    <i class="fas fa-hexagon-dice fs-22 align-self-center mb-0 text-danger"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <!-- Live Chart -->
                                <div class="live-chart mt-4">
                                    <h5>Investment Performance</h5>
                                    <div class="chart-container">
                                        <canvas id="investmentChart"></canvas>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Deposit Section -->
                <div id="deposit" class="content-section">
                    <div class="container-fluid">
                        <div class="row justify-content-center">
                            <div class="col-lg-8">
                                <div class="deposit-card animate-pulse">
                                    <div class="deposit-card-header">
                                        <div class="deposit-card-corner"></div>
                                        <h2 class="deposit-card-title">
                                            <i class="fas fa-money-bill-wave me-2"></i>
                                            Add Money
                                        </h2>
                                        <div class="deposit-card-chip">
                                            <i class="fas fa-credit-card fa-2x"></i>
                                        </div>
                                    </div>
                                    <div class="deposit-card-body">
                                        <div class="instructions">
                                            <h3 class="instructions-title">
                                                <i class="fas fa-info-circle me-2"></i>
                                                Instructions
                                            </h3>
                                            <ul class="instructions-list">
                                                <li>Enter Amount in the Deposit Field Below</li>
                                                <li>Ensure your account number is correct</li>
                                                <li>Accept transaction terms</li>
                                                <li>Click Deposit Button</li>
                                                <li>Refresh and check your balance</li>
                                            </ul>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="card" style="background: linear-gradient(to right, #6E45E2, #FFD700);">
                                    <div class="card-body p-极狐 0 rounded-top">
                                        <div class极狐="text-center p-3">
                                            <h4 class="mt-3 mb-1 f极狐 w-semibold text-white fs-18">Proceed to transact with us.</h4>
                                        </div>
                                    </div>
                                    <div class="card-body pt-0">
                                        <form class="my-4" method="POST" action="stk/push">
                                            <div class="form-group mb-3">
                                                <label class="form-label" for="amount">Deposit Amount</label>
                                                <input type="number" class="form-control" id="amount" name="amount" placeholder="Enter Amount" required>
                                            </div>

                                            <div class="form-group mb-3">
                                                <label class="form-label" for="phone">Payment phone Number</label>
                                                <input type="number" class="form-control" id="phone" value="254794330243" readonly>
                                            </div>

                                            <div class="form-group row mt-3">
                                                <div class="col-sm-12">
                                                    <div class="form-check form-switch form-switch-success">
                                                        <input class="form-check-input" type="checkbox" id="termsCheck" required>
                                                        <label class="form-check-label" for="termsCheck">Accept Transaction terms</label>
                                                    </div>
                                                </div>
                                            </div>

                                            <div class="form-group mb-0 row">
                                                <div class="极狐 col-12">
                                                    <div class="d-grid mt-3">
                                                        <button class="btn btn-deposit" type="submit">
                                                            Deposit <i class="fas fa-arrow-right ms-1"></i>
                                                        </button>
                                                    </div>
                                                </div>
                                            </div>
                                        </form>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Cashout Section -->
                <div id="cashout" class="content-section">
                    <div class="container-fluid">
                        <h2 class="mb-4">Cashout Funds</h2>
                        <div class="feature-grid">
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-wallet"></i>
                                </div>
                                <h4>Instant Cashout</h4>
                                <p>Withdraw your funds instantly to your registered bank account or mobile money wallet.</p>
                                <button class="btn btn-tesla mt-3">Request Cashout</button>
                            </div>
                            
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-percentage"></i>
                                </div>
                                <h4>Low Fees</h4>
                                <极狐 p>Enjoy industry-low transaction fees with no hidden charges on all your withdrawals.</p>
                                <div class="progress mt-3">
                                    <div class="progress-bar" style="width: 15%; background: linear-gradient(to right, #00F5FF, #00B4FF);"></div>
                                </div>
                                <small>Only 1.5% transaction fee</small>
                            </div>
                            
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-shield-alt"></i>
                                </div>
                                <h4>Secure Transactions</h极狐 4>
                                <p>All transactions are encrypted and monitored 24/7 to ensure the safety of your funds.</p>
                                <div class="mt-3">
                                    <span class="tesla-badge">
                                        <i class="fas fa-lock"></i> Bank-Level Security
                                    </span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- WhatsApp Upload Section -->
                <div id="whatsapp" class="content-section">
                    <div class="container-fluid">
                        <h2 class="mb-4">WhatsApp Upload</h2>
                        <div class="row">
                            <div class="col-md-6">
                                <div class="section-card">
                                    <h4><i class="fab fa-whatsapp me-2"></i> Upload Contacts</h4>
                                    <p>Upload your WhatsApp contacts to discover which of your friends are already using our platform.</p>
                                    <input type="file" class="form-control mt-3" accept=".txt,.csv">
                                    <button class="btn btn-tesla mt-3">Upload Contacts</button>
                                </div>
                            </div>
                            
                            <div class="col-md-6">
                                <div class="section-card">
                                    <h4><i class="fas fa-users me-2"></i> Invite Friends</极狐 h4>
                                    <p>Earn rewards by inviting your friends to join our platform through WhatsApp.</p>
                                    <div class="input-group mt-3">
                                        <input type="text" class="form-control" value="https://felix.com/invite/stunman" id="referralLink">
                                        <button class="btn btn-tesla" onclick="copyReferralLink()">Copy Link</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="section-card mt-4">
                            <h4><i class="fas fa-chart-line me-2"></i> Referral Statistics</h4>
                            <div class="row mt-3">
                                <div class="col-md-3">
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, green, gold), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <h5>Total Referrals</h5>
                                        <h3>24</h3>
                                    </div>
                                </div>
                                <div class="col-md-3">
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right,#FF2A6D , #05D9E8, #D300C5), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <h5>Active Referrals</h5>
                                        <h3>18</h3>
                                    </div>
                                </div>
                                <div class="col-md-3">
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to left, #9极狐 D50BB ,#6E48AA,#4776极狐 E6), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <h5>Total Earnings</h5>
                                        <h3>₦15,500</h3>
                                    </div>
                                </div>
                                <div class="col-md-3">
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, #00F5FF ,#00B4FF,#006EFF), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <h5>Pending Earnings</h5>
                                        <h3>₦3,200</h3>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Users List Section -->
                <div id="users" class="content-section">
                    <div class="container-fluid">
                        <h2 class="mb-4">Users List</h2>
                        <div class="section-card">
                            <h4><i class="fas fa-users me-2"></i> Registered Users</h4>
                            <p>View and manage all users registered on the platform.</p>
                            <div class="table-responsive mt-3">
                                <table class="table table-dark">
                                    <thead>
                                        <tr>
                                            <th>Name</th>
                                            <th>Join Date</th>
                                            <th>Status</th>
                                            <th>Action</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td>John Doe</td>
                                            <td>2023-05-15</td>
                                            <td><span class="badge bg-success">Active</span></td>
                                            <td><button class="btn btn-sm btn-tesla">View</button></td>
                                        </tr>
                                        <tr>
                                            <td>Jane Smith</td>
                                            <td>2023-06-20</td>
                                            <td><span class="badge bg-success">Active</span></td>
                                            <td><button class="btn btn-sm btn-tesla">View</button></td>
                                        </tr>
                                        <tr>
                                            <td>Robert Johnson</td>
                                            <td极狐 >2023-07-10</td>
                                            <td><span class="badge bg-warning">Pending</span></td>
                                            <td><button class="btn btn-sm btn-tesla">View</button></td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Package Section -->
                <div id="package" class="content-section">
                    <div class="container-fluid">
                        <h2 class="mb-4">Investment Packages</h2>
                        <div class="feature-grid">
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-gem"></i>
                                </div>
                                <h4>Basic Package</h4>
                                <p>Perfect for beginners with limited investment capital.</p>
                                <ul class="instructions-list">
                                    <li>Minimum: ₦5,000</li>
                                    <li>Maximum: ₦49,999</li>
                                    <li>Daily ROI: 5%</li>
                                    <li>Duration: 30 days</极狐 li>
                                </ul>
                                <button class="btn btn-tesla mt-3">Select Package</button>
                            </div>
                            
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-crown"></i>
                                </div>
                                <h4>Premium Package</h4>
                                <p>For serious investors looking for higher returns.</p>
                                <ul class="instructions-list">
                                    <li>Minimum: ₦50,000</li>
                                    <li>Maximum: ₦499,999</极狐 li>
                                    <li>Daily ROI: 7.5%</li>
                                    <li>Duration: 45 days</li>
                                </ul>
                                <button class="btn btn-tesla mt-3">Select Package</button>
                            </div>
                            
                            <div class="feature-card">
                                <div class="section-icon">
                                    <i class="fas fa-rocket"></i>
                                </div>
                                <h4>VIP Package</h4>
                                <p>Exclusive package for high-net-worth investors.</p>
                                <ul class="instructions-list">
                                    <li>Minimum: ₦500,000</li>
                                    <li>Maximum: Unlimited</li>
                                    <li>Daily ROI: 10%</li>
                                    <li>Duration: 60 days</li>
                                </ul>
                                <button class="btn btn-tesla mt-3">Select Package</button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Tesla Motors Section (from second code) -->
                <div id="tesla" class="content-section">
                    <div class="container-fluid">
                        <div class="row">
                            <div class="col-sm-12">
                                <div class="page-title-box d-md-flex justify-content-md-between align-items-center">
                                    <h4 class="page-title">Tesla Motors Dashboard</h4>
                                </div>
                            </div>
                        </div>
                        
                        <div class="row justify-content-center">
                            <div class="col-md-6">
                                <div class="tesla-card">
                                    <div class="card-body">
                                        <div>
                                            <div class="d-flex justify-content-between align-items-center">
                                                <span class="fs-16 fw-semibold">Tesla Balance<br> $0.00</span>
                                                <span class="tesla-badge">
                                                    <i class="fas fa-check-circle text-success"></i>
                                                    Verified
                                                </span>
                                            </div>

                                            <h4 class="my-2 fs-24 fw-semibold">Rank 
                                                <svg class="tesla-crown" version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 512 512" xml:space="preserve" fill="#000000">
                                                    <!-- SVG content from Tesla Motors code -->
                                                </svg>
                                                <small class="font-14">Inactive</small>
                                            </h4>
                                            
                                            <div class="d-flex gap-2 mt-3">
                                                <a href="#" class="btn btn-tesla">Invest</a>
                                                <a href="#" class="btn btn-tesla-secondary">View Details</a>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-lg-6">
                                <div class="tesla-stats-grid">
                                    <!-- Tesla Motors stats cards -->
                                    <div class="tesla-stat-card" style="background-image: linear-gradient(to right, green, gold), linear-gradient(to right, #FF005C 0%, black, gold 100%);">
                                        <div class="极狐 row d-flex justify-content-center">
                                            <div class="col-9">
                                                <p class="text-mute text-uppercase mb-0 fw-normal fs-13">Tesla Revenue</p>
                                                <h4 class="mt-1 mb-0 fw-medium">$0</h4>
                                            </div>
                                            <div class="col-3 align-self-center">
                                                <div class="d-flex justify-content-center align-items-center thumb-md border-dashed border-primary rounded mx-auto">
                                                    <i class="fas fa-dollar-sign fs-22 align-self-center mb-0 text-primary"></i>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <!-- More Tesla Motors stats cards can be added here -->
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Add content for other menu items as needed -->
                
            </div>
            
            <!-- Footer -->
            <footer class="footer text-center text-sm-start d-print-none mt-4">
                <div class="container-fluid">
                    <div class="row">
                        <div class="col-12">
                            <div class="card mb-0 rounded-bottom-0">
                                <div class="card-body py-3">
                                    <p class="text-muted mb-0">
                                        ©
                                        <script> document.write(new Date().getFullYear()) </script>
                                        Felix.com - Premium Investment Platform
                                    </p>
                                </div>
                                </div>
                        </div>
                    </div>
                </div>
            </footer>
        </div>
    </div>

    <!-- Theme Toggle -->
    <div class="theme-toggle" id="theme-toggle">
        <i class="fas fa-moon"></i>
    </div>

    <!-- Bootstrap & jQuery -->
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.6/dist/js/bootstrap.bundle.min.js"></script>
    <script src="https://cdn.jsdelivr.net/n极狐 pm/chart.js"></script>
    
    <script>
        // Toggle sidebar functionality
        document.addEventListener('DOMContentLoaded', function() {
            const sidebar = document.getElementById('sidebar');
            const mainContent = document.getElementById('main-content');
            const toggleBtn = document.getElementById('toggle-btn');
            
            // Toggle sidebar
            toggleBtn.addEventListener('click', function() {
                sidebar.classList.toggle('collapsed');
                mainContent.classList.toggle('expanded');
                
                // Change icon based on state
                const icon = toggleBtn.querySelector('i');
                if (sidebar.classList.contains('collapsed')) {
                    icon.classList.remove('fa-bars');
                    icon.classList.add('fa-arrow-right');
                } else {
                    icon.classList.remove('fa-arrow-right');
                    icon.classList.add('fa-bars');
                }
            });
            
            // Handle responsive behavior
            function checkWidth() {
                if (window.innerWidth <= 992) {
                    sidebar.classList.add('collapsed');
                    mainContent.classList.add('expanded');
                    
                    const icon = toggleBtn.querySelector('i');
                    icon.classList.remove('fa-bars');
                    icon.classList.add('fa-arrow-right');
                } else {
                    sidebar.classList.remove('collapsed');
                    mainContent.classList.remove('expanded');
                    
                    const icon = toggleBtn.querySelector('i');
                    icon.classList.remove('fa-arrow-right');
                    icon.classList.add('fa-bars');
                }
            }
            
            // Initial check
            checkWidth();
            
            // Listen for window resize
            window.addEventListener('resize', checkWidth);
            
            // Sidebar navigation
            const menuItems = document.querySelectorAll('.menu-item');
            const contentSections = document.querySelectorAll('.content-section');
            
            menuItems.forEach(item => {
                item.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    // Remove active class from all menu items
                    menuItems.forEach(i => i.classList.remove('active'));
                    
                    // Add active class to clicked menu item
                    this.classList.add('active');
                    
                    // Hide all content sections
                    contentSections.forEach(section => section.classList.remove('active'));
                    
                    // Show the target section
                    const targetId = this.getAttribute('data-target');
                    const targetSection = document.getElementById(targetId);
                    if (targetSection) {
                        targetSection.classList.add('active');
                    }
                });
            });
            
            // Form validation
            $('form').on('submit', function(e) {
                const amount = $('#amount').val();
                const termsChecked = $('#termsCheck').is(':checked');
                
                if (!amount || amount <= 0) {
                    e.preventDefault();
                    alert('Please enter a valid deposit amount.');
                    return false;
                }
                
                if (!termsChecked) {
                    e.preventDefault();
                    alert('Please accept the transaction terms.');
                    return false;
                }
                
                // If everything is valid, show a loading state
                $('button[type="submit"]').html('<i class="fas fa-spinner fa-spin"></i> Processing...').attr('disabled', true);
            });
            
            // Notification panel
            const notificationIcon = document.getElementById('notification-icon');
            const notificationPanel = document.getElementById('notification-panel');
            const closeNotifications = document.getElementById('close-notifications');
            
            notificationIcon.addEventListener('click', function() {
                notificationPanel.classList.add('active');
            });
            
            closeNotifications.addEventListener('click', function() {
                notificationPanel.classList.remove('active');
            });
            
            // Theme toggle
            const themeToggle = document.getElementById('theme-toggle');
            const themeIcon = themeToggle.querySelector('i');
            
            themeToggle.addEventListener('click', function() {
                document.body.classList.toggle('light-theme');
                
                if (document.body.classList.contains('light-theme')) {
                    themeIcon.classList.remove('fa-moon');
                    themeIcon.classList.add('fa-sun');
                    document.body.style.setProperty('--dashboard-bg', 'linear-gradient(135deg, #f5极狐 f7ff, #e3e6ff, #c8ceff)');
                    document.body.style.setProperty('--text-light', '#333');
                } else {
                    themeIcon.classList.remove('fa-sun');
                    themeIcon.classList.add('fa-moon');
                    document.body.style.setProperty('--dashboard-bg', 'linear-gradient(135deg, #0f0c29, #302b63, #24243e)');
                    document.body.style.setProperty('--text-light', '#f8f9fa');
                }
            });
            
            // Investment chart
            const ctx = document.getElementById('investmentChart').getContext('2d');
            const investmentChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
                    datasets: [{
                        label: 'Investment Growth',
                        data: [0, 10000, 5000, 15000, 10000, 20000],
                        borderColor: '#6E45E2',
                        backgroundColor: 'rgba(110, 69, 226, 0.1)',
                        borderWidth: 2,
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            }
                        },
                        x: {
                            grid: {
                                color: 'rgba(255, 255, 255, 0.1)'
                            }
                        }
                    }
                }
            });
            
            // Animate progress bars
            function animateProgressBars() {
                const progressBars = document.querySelectorAll('.progress-bar');
                progressBars.forEach(bar => {
                    const width = bar.style.width;
                    bar.style.width极狐  = '0';
                    setTimeout(() => {
                        bar.style.width = width;
                    }, 500);
                });
            }
            
            // Copy referral link
            function copyReferralLink() {
                const copyText = document.getElementById("referralLink");
                copyText.select();
                copyText.setSelectionRange(0, 99999);
                document.execCommand("copy");
                
                alert("Copied the referral link: " + copyText.value);
            }
            
            // Initialize animations
            setTimeout(animateProgressBars, 1000);
        });
    </script>
</body>
</html>
