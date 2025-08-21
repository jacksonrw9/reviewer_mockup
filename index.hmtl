<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CalibTech Pro - Reviewer Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }
        
        .app-container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            min-height: 100vh;
            box-shadow: 0 0 30px rgba(0,0,0,0.1);
        }
        
        /* Header */
        .header {
            background: linear-gradient(135deg, #8e44ad 0%, #9b59b6 100%);
            color: white;
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        
        .connection-status {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
        }
        
        .status-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #27ae60;
        }
        
        /* Notification Bell */
        .notification-bell {
            position: relative;
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 50%;
            transition: all 0.3s ease;
            background: rgba(255, 255, 255, 0.1);
        }
        
        .notification-bell:hover {
            background: rgba(255, 255, 255, 0.2);
        }
        
        .bell-icon {
            font-size: 1.2rem;
            color: white;
        }
        
        .notification-badge {
            position: absolute;
            top: -2px;
            right: -2px;
            background: #e74c3c;
            color: white;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 0.7rem;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        
        /* Notification Dropdown */
        .notification-dropdown {
            position: absolute;
            top: 100%;
            right: 0;
            background: white;
            border-radius: 8px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            width: 380px;
            max-height: 450px;
            overflow-y: auto;
            z-index: 1001;
            margin-top: 0.5rem;
        }
        
        .notification-header {
            padding: 1rem;
            border-bottom: 1px solid #ecf0f1;
            background: #f8f9fa;
            border-radius: 8px 8px 0 0;
        }
        
        .notification-title {
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 0.5rem;
        }
        
        .notification-subtitle {
            font-size: 0.85rem;
            color: #7f8c8d;
        }
        
        .notification-item {
            padding: 1rem;
            border-bottom: 1px solid #f1f2f6;
            transition: background-color 0.3s ease;
            cursor: pointer;
        }
        
        .notification-item:hover {
            background: #f8f9fa;
        }
        
        .notification-item:last-child {
            border-bottom: none;
            border-radius: 0 0 8px 8px;
        }
        
        .notification-content {
            display: flex;
            align-items: flex-start;
            gap: 0.8rem;
        }
        
        .notification-icon {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            flex-shrink: 0;
        }
        
        .notification-icon.urgent {
            background: #f8d7da;
            color: #721c24;
        }
        
        .notification-icon.review {
            background: #e7f3ff;
            color: #0c5460;
        }
        
        .notification-icon.correction {
            background: #fff3cd;
            color: #856404;
        }
        
        .notification-icon.approved {
            background: #d4edda;
            color: #155724;
        }
        
        .notification-text {
            flex: 1;
        }
        
        .notification-primary {
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 0.3rem;
            font-size: 0.9rem;
        }
        
        .notification-secondary {
            font-size: 0.8rem;
            color: #7f8c8d;
            line-height: 1.4;
        }
        
        .notification-time {
            font-size: 0.75rem;
            color: #95a5a6;
            margin-top: 0.3rem;
        }
        
        /* Review Form Modal */
        .review-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
        }
        
        .review-modal-content {
            background: white;
            border-radius: 12px;
            max-width: 90%;
            width: 1000px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 25px 80px rgba(0, 0, 0, 0.4);
            animation: reviewModalSlideIn 0.3s ease-out;
        }
        
        @keyframes reviewModalSlideIn {
            from {
                opacity: 0;
                transform: translateY(-30px) scale(0.95);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        
        .review-form-header {
            background: linear-gradient(135deg, #8e44ad 0%, #9b59b6 100%);
            color: white;
            padding: 2rem;
            border-radius: 12px 12px 0 0;
            text-align: center;
        }
        
        .review-form-title {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }
        
        .review-form-subtitle {
            opacity: 0.9;
            font-size: 1rem;
        }
        
        .review-form-body {
            padding: 2rem;
        }
        
        .review-section {
            margin-bottom: 2rem;
            border: 1px solid #e1e5e9;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .review-section-header {
            background: #f8f9fa;
            padding: 1rem;
            border-bottom: 1px solid #e1e5e9;
            font-weight: 600;
            color: #2c3e50;
        }
        
        .review-section-content {
            padding: 1.5rem;
        }
        
        .review-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.8rem 0;
            border-bottom: 1px solid #f1f2f6;
        }
        
        .review-item:last-child {
            border-bottom: none;
        }
        
        .review-item-label {
            font-weight: 500;
            color: #2c3e50;
            flex: 1;
        }
        
        .review-item-value {
            color: #7f8c8d;
            margin: 0 1rem;
            min-width: 200px;
        }
        
        .review-checkbox {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .review-checkbox input[type="checkbox"] {
            width: 18px;
            height: 18px;
            cursor: pointer;
        }
        
        .review-checkbox label {
            cursor: pointer;
            font-size: 0.9rem;
        }
        
        .review-notes {
            width: 100%;
            min-height: 100px;
            padding: 1rem;
            border: 2px solid #e1e5e9;
            border-radius: 6px;
            font-size: 0.9rem;
            resize: vertical;
        }
        
        .review-notes:focus {
            outline: none;
            border-color: #8e44ad;
        }
        
        .review-actions {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
            padding-top: 2rem;
            border-top: 2px solid #ecf0f1;
        }
        
        /* E-Signature Modal for Reviewer */
        .reviewer-signature-modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.7);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 3000;
        }
        
        .reviewer-signature-content {
            background: white;
            border-radius: 12px;
            padding: 2rem;
            max-width: 600px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            box-shadow: 0 25px 80px rgba(0, 0, 0, 0.5);
            animation: signatureSlideIn 0.3s ease-out;
        }
        
        @keyframes signatureSlideIn {
            from {
                opacity: 0;
                transform: translateY(-30px) scale(0.9);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        
        .reviewer-signature-header {
            text-align: center;
            margin-bottom: 2rem;
            padding-bottom: 1rem;
            border-bottom: 2px solid #ecf0f1;
        }
        
        .reviewer-signature-title {
            font-size: 1.4rem;
            font-weight: 600;
            color: #8e44ad;
            margin-bottom: 0.5rem;
        }
        
        .reviewer-signature-subtitle {
            color: #7f8c8d;
            font-size: 0.9rem;
        }
        
        .reviewer-review-summary {
            background: #f8f9fa;
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 2rem;
            border-left: 4px solid #8e44ad;
        }
        
        .review-summary-title {
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 1rem;
            font-size: 1rem;
        }
        
        .review-summary-grid {
            display: grid;
            grid-template-columns: auto 1fr;
            gap: 0.5rem 1rem;
            margin-bottom: 1rem;
        }
        
        .review-summary-label {
            color: #7f8c8d;
            font-weight: 500;
            font-size: 0.9rem;
        }
        
        .review-summary-value {
            color: #2c3e50;
            font-weight: 600;
        }
        
        .reviewer-signature-form {
            background: #fff;
            padding: 1.5rem;
            border: 2px solid #8e44ad;
            border-radius: 8px;
            margin-bottom: 2rem;
        }
        
        .reviewer-signature-form-title {
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 1rem;
            font-size: 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .reviewer-signature-input-group {
            margin-bottom: 1rem;
        }
        
        .reviewer-signature-label {
            display: block;
            font-weight: 500;
            color: #2c3e50;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
        }
        
        .reviewer-signature-input {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e1e5e9;
            border-radius: 6px;
            font-size: 0.9rem;
            transition: border-color 0.3s ease;
        }
        
        .reviewer-signature-input:focus {
            outline: none;
            border-color: #8e44ad;
            box-shadow: 0 0 0 3px rgba(142, 68, 173, 0.1);
        }
        
        .reviewer-compliance-notice {
            background: #e8f4fd;
            border: 1px solid #bee5eb;
            border-radius: 6px;
            padding: 1rem;
            margin-bottom: 2rem;
            font-size: 0.85rem;
            line-height: 1.5;
        }
        
        .reviewer-compliance-title {
            font-weight: 600;
            color: #0c5460;
            margin-bottom: 0.5rem;
        }
        
        .reviewer-compliance-text {
            color: #0c5460;
        }
        
        .reviewer-signature-actions {
            display: flex;
            gap: 1rem;
            justify-content: space-between;
        }
        
        /* Layout */
        .app-layout {
            display: flex;
            min-height: calc(100vh - 80px);
        }
        
        /* Side Navigation */
        .side-nav {
            width: 250px;
            background: linear-gradient(180deg, #8e44ad 0%, #9b59b6 100%);
            padding: 1.5rem 0;
            box-shadow: 2px 0 10px rgba(0,0,0,0.1);
        }
        
        .nav-tab {
            display: flex;
            align-items: center;
            width: 100%;
            padding: 1rem 1.5rem;
            background: none;
            border: none;
            color: #d7bde2;
            cursor: pointer;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            text-align: left;
            gap: 0.75rem;
        }
        
        .nav-tab:hover {
            background: rgba(255,255,255,0.1);
            color: white;
        }
        
        .nav-tab.active {
            background: linear-gradient(90deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            font-weight: 600;
            border-right: 4px solid #f39c12;
        }
        
        .nav-icon {
            font-size: 1.2rem;
            width: 20px;
        }
        
        /* Main Content */
        .main-content {
            flex: 1;
            padding: 2rem;
            background: #f8f9fa;
            overflow-y: auto;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        /* Quick Actions */
        .quick-actions {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 1rem;
            margin-bottom: 2rem;
        }
        
        .quick-action {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            padding: 1.5rem;
            border-radius: 12px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            font-size: 1rem;
        }
        
        .quick-action:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(231, 76, 60, 0.3);
        }
        
        .quick-action.priority {
            background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
        }
        
        .quick-action.approved {
            background: linear-gradient(135deg, #27ae60 0%, #229954 100%);
        }
        
        /* Section Titles */
        .section-title {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 1rem;
            color: #2c3e50;
        }
        
        /* Review Cards */
        .review-card {
            background: white;
            border: 1px solid #e1e5e9;
            border-radius: 8px;
            padding: 1.5rem;
            margin-bottom: 1rem;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }
        
        .review-card:hover {
            box-shadow: 0 4px 16px rgba(0,0,0,0.15);
            transform: translateY(-1px);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }
        
        .instrument-id {
            font-size: 1.1rem;
            font-weight: 600;
            color: #2c3e50;
        }
        
        .status-badge {
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 500;
        }
        
        .status-pending {
            background: #fff3cd;
            color: #856404;
            border: 1px solid #feebc8;
        }
        
        .status-review {
            background: #e7f3ff;
            color: #0c5460;
            border: 1px solid #bee5eb;
        }
        
        .status-approved {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .status-issue {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        .card-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.5rem;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }
        
        .detail-label {
            color: #666;
        }
        
        .detail-value {
            font-weight: 500;
        }
        
        .card-actions {
            display: flex;
            gap: 0.5rem;
        }
        
        .btn {
            padding: 0.6rem 1.2rem;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
            text-align: center;
        }
        
        .btn-primary {
            background: #e74c3c;
            color: white;
        }
        
        .btn-primary:hover {
            background: #c0392b;
        }
        
        .btn-secondary {
            background: #95a5a6;
            color: white;
        }
        
        .btn-secondary:hover {
            background: #7f8c8d;
        }
        
        .btn-success {
            background: #27ae60;
            color: white;
        }
        
        .btn-warning {
            background: #f39c12;
            color: white;
        }
        
        .btn-danger {
            background: #e74c3c;
            color: white;
        }
        
        /* Audit Trail */
        .audit-entry {
            background: #f8f9fa;
            padding: 1rem;
            border-radius: 6px;
            margin-bottom: 0.5rem;
            border-left: 4px solid #3498db;
        }
        
        .audit-timestamp {
            font-weight: 600;
            color: #2c3e50;
            font-size: 0.9rem;
        }
        
        .audit-action {
            font-size: 0.85rem;
            color: #7f8c8d;
            margin-top: 0.3rem;
        }
        
        /* Statistics Cards */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-bottom: 2rem;
        }
        
        .stat-card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .stat-number {
            font-size: 2rem;
            font-weight: bold;
            color: #e74c3c;
        }
        
        .stat-label {
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-top: 0.5rem;
        }
        
        .hidden {
            display: none !important;
        }
        
        /* Mobile Responsive */
        @media (max-width: 768px) {
            .app-layout {
                flex-direction: column;
            }
            
            .side-nav {
                width: 100%;
                padding: 1rem 0;
                display: flex;
                overflow-x: auto;
            }
            
            .nav-tab {
                min-width: 120px;
                padding: 0.8rem;
                font-size: 0.8rem;
            }
            
            .main-content {
                padding: 1rem;
            }
            
            .quick-actions {
                grid-template-columns: 1fr;
            }
            
            .card-details {
                grid-template-columns: 1fr;
            }
            
            .stats-grid {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- Header -->
        <header class="header">
            <div class="logo">🔍 CalibTech Pro - Reviewer</div>
            <div class="user-info">
                <div class="connection-status">
                    <span class="status-dot" id="connectionDot"></span>
                    <span id="connectionText">Online</span>
                </div>
                
                <!-- Notification Bell -->
                <div class="notification-bell" onclick="toggleNotifications()" id="notificationBell">
                    <span class="bell-icon">🔔</span>
                    <span class="notification-badge" id="notificationBadge">7</span>
                    
                    <!-- Notification Dropdown -->
                    <div class="notification-dropdown hidden" id="notificationDropdown" onclick="event.stopPropagation()">
                        <div class="notification-header">
                            <div class="notification-title">Review Notifications</div>
                            <div class="notification-subtitle">7 items requiring attention</div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon urgent">🚨</div>
                                <div class="notification-text">
                                    <div class="notification-primary">High Priority Review</div>
                                    <div class="notification-secondary">SIG-008 requires immediate review • Customer escalation</div>
                                    <div class="notification-time">Scheduled: Today 2:00 PM</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon review">📋</div>
                                <div class="notification-text">
                                    <div class="notification-primary">New Calibration Submitted</div>
                                    <div class="notification-secondary">PWR-007 ready for review • John Smith</div>
                                    <div class="notification-time">Submitted: 2 hours ago</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon correction">📝</div>
                                <div class="notification-text">
                                    <div class="notification-primary">Correction Response</div>
                                    <div class="notification-secondary">CURR-012 resubmitted with environmental data • Sarah Lee</div>
                                    <div class="notification-time">Updated: 1 hour ago</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon review">📋</div>
                                <div class="notification-text">
                                    <div class="notification-primary">New Calibration Submitted</div>
                                    <div class="notification-secondary">FREQ-015 ready for review • Mike Wilson</div>
                                    <div class="notification-time">Submitted: 3 hours ago</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon approved">✅</div>
                                <div class="notification-text">
                                    <div class="notification-primary">Quality Manager Approved</div>
                                    <div class="notification-secondary">DVM-006 certificate issued • Final approval complete</div>
                                    <div class="notification-time">Approved: 4 hours ago</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon review">📋</div>
                                <div class="notification-text">
                                    <div class="notification-primary">Review Reminder</div>
                                    <div class="notification-secondary">PRES-009 scheduled for tomorrow 10:00 AM</div>
                                    <div class="notification-time">Reminder: Tomorrow</div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="notification-item">
                            <div class="notification-content">
                                <div class="notification-icon correction">📝</div>
                                <div class="notification-text">
                                    <div class="notification-primary">Correction Overdue</div>
                                    <div class="notification-secondary">TEMP-003 corrections overdue • Follow up required</div>
                                    <div class="notification-time">Overdue: 2 days</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <span>👤 Sarah Johnson (Reviewer)</span>
            </div>
        </header>

        <div class="app-layout">
            <!-- Side Navigation -->
            <nav class="side-nav">
                <button class="nav-tab active" onclick="showTab('instruments')">
                    <span class="nav-icon">🔧</span>
                    Instruments
                </button>
                <button class="nav-tab" onclick="showTab('reviews')">
                    <span class="nav-icon">📋</span>
                    Reviews
                </button>
                <button class="nav-tab" onclick="showTab('data')">
                    <span class="nav-icon">💾</span>
                    Data
                </button>
                <button class="nav-tab" onclick="showTab('audit')">
                    <span class="nav-icon">📊</span>
                    Audit
                </button>
                <button class="nav-tab" onclick="showTab('reporting')">
                    <span class="nav-icon">📈</span>
                    Reporting
                </button>
            </nav>

            <!-- Main Content -->
            <main class="main-content">
                <!-- Instruments Tab -->
                <div id="instruments" class="tab-content active">
                    <!-- Quick Stats -->
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">7</div>
                            <div class="stat-label">Pending Reviews</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">23</div>
                            <div class="stat-label">This Week</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">2</div>
                            <div class="stat-label">Issues Found</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">98%</div>
                            <div class="stat-label">Approval Rate</div>
                        </div>
                    </div>

                    <!-- Quick Actions -->
                    <div class="quick-actions">
                        <button class="quick-action priority" onclick="showHighPriority()">
                            ⚠️ High Priority Reviews
                        </button>
                        <button class="quick-action" onclick="showTab('reviews')">
                            📋 Pending Calibrations
                        </button>
                        <button class="quick-action approved" onclick="showApproved()">
                            ✅ Recently Approved
                        </button>
                    </div>

                    <!-- Instrument Overview -->
                    <section>
                        <h2 class="section-title">🔧 Instrument Status Overview</h2>
                        
                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">DVM-001 - Fluke 8846A</div>
                                <div class="status-badge status-pending">Pending Review</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 20, 2025</span></div>
                                <div><span class="detail-label">Location:</span> <span class="detail-value">Lab A - Bench 3</span></div>
                                <div><span class="detail-label">Result:</span> <span class="detail-value">Pass - All in tolerance</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-primary" onclick="reviewCalibration('DVM-001')">Start Review</button>
                                <button class="btn btn-secondary" onclick="testReview()">Test</button>
                                <button class="btn btn-secondary" onclick="viewRawData('DVM-001')">View Data</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">TEMP-002 - Fluke 1594A</div>
                                <div class="status-badge status-issue">Needs Correction</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 20, 2025</span></div>
                                <div><span class="detail-label">Issue:</span> <span class="detail-value">Missing environmental data</span></div>
                                <div><span class="detail-label">Status:</span> <span class="detail-value">Returned for correction</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-warning" onclick="viewIssues('TEMP-002')">View Issues</button>
                                <button class="btn btn-secondary" onclick="contactTechnician('TEMP-002')">Contact Tech</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">OSC-003 - Tektronix MSO64</div>
                                <div class="status-badge status-approved">Approved</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Reviewed:</span> <span class="detail-value">Aug 19, 2025</span></div>
                                <div><span class="detail-label">Review Time:</span> <span class="detail-value">15 minutes</span></div>
                                <div><span class="detail-label">Next Step:</span> <span class="detail-value">Quality Manager</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-success" onclick="viewApproved('OSC-003')">View Certificate</button>
                                <button class="btn btn-secondary" onclick="printReport('OSC-003')">Print Report</button>
                            </div>
                        </div>
                    </section>
                </div>

                <!-- Reviews Tab -->
                <div id="reviews" class="tab-content">
                    <h2 class="section-title">📋 Calibration Reviews</h2>
                    
                    <div class="review-card">
                        <div class="card-header">
                            <div class="instrument-id">PWR-007 - Keysight E36312A</div>
                            <div class="status-badge status-review">In Review</div>
                        </div>
                        <div class="card-details">
                            <div><span class="detail-label">Submitted:</span> <span class="detail-value">2 hours ago</span></div>
                            <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                            <div><span class="detail-label">Data Points:</span> <span class="detail-value">6 measurements</span></div>
                            <div><span class="detail-label">Priority:</span> <span class="detail-value">Standard</span></div>
                        </div>
                        
                        <!-- Review Checklist -->
                        <div style="background: #f8f9fa; padding: 1rem; border-radius: 6px; margin: 1rem 0;">
                            <strong>Review Checklist:</strong>
                            <div style="margin-top: 0.5rem;">
                                ✅ Environmental conditions documented<br>
                                ✅ Measurements within tolerance<br>
                                ✅ Standards traceability verified<br>
                                ⏳ Calculations being verified<br>
                                ⏳ Procedure compliance check
                            </div>
                        </div>
                        
                        <div class="card-actions">
                            <button class="btn btn-primary" onclick="reviewMeasurements('PWR-007')">📊 Review Measurements</button>
                            <button class="btn btn-warning" onclick="requestCorrection('PWR-007')">📝 Request Correction</button>
                        </div>
                    </div>
                </div>

                <!-- Data Tab -->
                <div id="data" class="tab-content">
                    <!-- Review Schedule -->
                    <section>
                        <h2 class="section-title">📅 Scheduled Reviews</h2>
                        
                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">SIG-008 - Keysight 33622A</div>
                                <div class="status-badge status-pending">Scheduled Today</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Scheduled Time:</span> <span class="detail-value">2:00 PM - 2:30 PM</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">Mike Wilson</span></div>
                                <div><span class="detail-label">Priority:</span> <span class="detail-value">High (Customer Request)</span></div>
                                <div><span class="detail-label">Estimated Duration:</span> <span class="detail-value">30 minutes</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-primary" onclick="startScheduledReview('SIG-008')">🚀 Start Review</button>
                                <button class="btn btn-secondary" onclick="rescheduleReview('SIG-008')">📅 Reschedule</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">PRES-009 - Fluke 718</div>
                                <div class="status-badge status-pending">Scheduled Tomorrow</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Scheduled Time:</span> <span class="detail-value">Aug 21, 10:00 AM</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Priority:</span> <span class="detail-value">Standard</span></div>
                                <div><span class="detail-label">Review Type:</span> <span class="detail-value">Routine Calibration</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-secondary" onclick="viewScheduleDetails('PRES-009')">📋 View Details</button>
                                <button class="btn btn-secondary" onclick="rescheduleReview('PRES-009')">📅 Reschedule</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">FLOW-010 - Brooks 5850S</div>
                                <div class="status-badge status-pending">Scheduled This Week</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Scheduled Time:</span> <span class="detail-value">Aug 22, 3:00 PM</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">Sarah Lee</span></div>
                                <div><span class="detail-label">Priority:</span> <span class="detail-value">Standard</span></div>
                                <div><span class="detail-label">Special Notes:</span> <span class="detail-value">New technician - extra review time</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-secondary" onclick="viewScheduleDetails('FLOW-010')">📋 View Details</button>
                                <button class="btn btn-secondary" onclick="rescheduleReview('FLOW-010')">📅 Reschedule</button>
                            </div>
                        </div>
                    </section>

                    <!-- Completed Reviews -->
                    <section>
                        <h2 class="section-title">✅ Recently Completed Reviews</h2>
                        
                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">DVM-006 - Fluke 8845A</div>
                                <div class="status-badge status-approved">Completed - Approved</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 20, 11:45 AM</span></div>
                                <div><span class="detail-label">Review Duration:</span> <span class="detail-value">12 minutes</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Result:</span> <span class="detail-value">All measurements verified</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-success" onclick="viewCompletedReview('DVM-006')">📄 View Certificate</button>
                                <button class="btn btn-secondary" onclick="printReport('DVM-006')">🖨️ Print Report</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">VOLT-011 - Keysight 34461A</div>
                                <div class="status-badge status-approved">Completed - Approved</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 20, 9:30 AM</span></div>
                                <div><span class="detail-label">Review Duration:</span> <span class="detail-value">18 minutes</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">Mike Wilson</span></div>
                                <div><span class="detail-label">Result:</span> <span class="detail-value">Minor calculation verified</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-success" onclick="viewCompletedReview('VOLT-011')">📄 View Certificate</button>
                                <button class="btn btn-secondary" onclick="printReport('VOLT-011')">🖨️ Print Report</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">CURR-012 - Fluke 5720A</div>
                                <div class="status-badge status-issue">Completed - Correction Requested</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 19, 4:15 PM</span></div>
                                <div><span class="detail-label">Review Duration:</span> <span class="detail-value">25 minutes</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">Sarah Lee</span></div>
                                <div><span class="detail-label">Issue:</span> <span class="detail-value">Environmental data incomplete</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-warning" onclick="viewCorrectionRequest('CURR-012')">📝 View Request</button>
                                <button class="btn btn-secondary" onclick="trackCorrection('CURR-012')">📊 Track Status</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">CAP-013 - Andeen-Hagerling 2500A</div>
                                <div class="status-badge status-approved">Completed - Approved</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 19, 2:00 PM</span></div>
                                <div><span class="detail-label">Review Duration:</span> <span class="detail-value">22 minutes</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">John Smith</span></div>
                                <div><span class="detail-label">Result:</span> <span class="detail-value">Complex calibration verified</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-success" onclick="viewCompletedReview('CAP-013')">📄 View Certificate</button>
                                <button class="btn btn-secondary" onclick="printReport('CAP-013')">🖨️ Print Report</button>
                            </div>
                        </div>

                        <div class="review-card">
                            <div class="card-header">
                                <div class="instrument-id">FREQ-014 - HP 53131A</div>
                                <div class="status-badge status-approved">Completed - Approved</div>
                            </div>
                            <div class="card-details">
                                <div><span class="detail-label">Completed:</span> <span class="detail-value">Aug 18, 3:45 PM</span></div>
                                <div><span class="detail-label">Review Duration:</span> <span class="detail-value">15 minutes</span></div>
                                <div><span class="detail-label">Technician:</span> <span class="detail-value">Mike Wilson</span></div>
                                <div><span class="detail-label">Result:</span> <span class="detail-value">Frequency accuracy confirmed</span></div>
                            </div>
                            <div class="card-actions">
                                <button class="btn btn-success" onclick="viewCompletedReview('FREQ-014')">📄 View Certificate</button>
                                <button class="btn btn-secondary" onclick="printReport('FREQ-014')">🖨️ Print Report</button>
                            </div>
                        </div>
                    </section>
                </div>

                <!-- Audit Tab -->
                <div id="audit" class="tab-content">
                    <h2 class="section-title">📊 Audit Trail & Compliance</h2>
                    
                    <div class="review-card">
                        <div class="card-header">
                            <div class="instrument-id">📝 Recent Audit Activities</div>
                            <div class="status-badge status-approved">Compliant</div>
                        </div>
                        
                        <div class="audit-entry">
                            <div class="audit-timestamp">Aug 20, 2025 - 3:45 PM</div>
                            <div class="audit-action">Sarah Johnson approved calibration DVM-001 (Electronic Signature Applied)</div>
                        </div>
                        
                        <div class="audit-entry">
                            <div class="audit-timestamp">Aug 20, 2025 - 2:30 PM</div>
                            <div class="audit-action">TEMP-002 returned to John Smith for missing environmental data</div>
                        </div>
                        
                        <div class="audit-entry">
                            <div class="audit-timestamp">Aug 20, 2025 - 1:15 PM</div>
                            <div class="audit-action">PWR-007 review started by Sarah Johnson</div>
                        </div>
                        
                        <div class="card-actions">
                            <button class="btn btn-primary" onclick="generateAuditReport()">📋 Generate Report</button>
                            <button class="btn btn-secondary" onclick="exportAuditTrail()">📤 Export Trail</button>
                        </div>
                    </div>
                </div>

                <!-- Reporting Tab -->
                <div id="reporting" class="tab-content">
                    <h2 class="section-title">📈 Performance Reports & Analytics</h2>
                    
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">15 min</div>
                            <div class="stat-label">Avg Review Time</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">98%</div>
                            <div class="stat-label">First-Pass Rate</div>
                        </div>
                    </div>
                    
                    <div class="review-card">
                        <div class="card-header">
                            <div class="instrument-id">📊 Weekly Review Summary</div>
                            <div class="status-badge status-approved">Aug 14-20, 2025</div>
                        </div>
                        <div class="card-details">
                            <div><span class="detail-label">Reviews Completed:</span> <span class="detail-value">23 calibrations</span></div>
                            <div><span class="detail-label">Approved:</span> <span class="detail-value">21 (91%)</span></div>
                            <div><span class="detail-label">Corrections Requested:</span> <span class="detail-value">2 (9%)</span></div>
                            <div><span class="detail-label">Average Time:</span> <span class="detail-value">15 minutes</span></div>
                        </div>
                        <div class="card-actions">
                            <button class="btn btn-primary" onclick="generateWeeklyReport()">📋 Generate Report</button>
                            <button class="btn btn-secondary" onclick="scheduleReports()">📅 Schedule Reports</button>
                        </div>
                    </div>
                </div>
            </main>
        </div>
    </div>

    <script>
        // Tab functionality
        function showTab(tabName) {
            // Hide all tab contents
            const tabs = document.querySelectorAll('.tab-content');
            tabs.forEach(tab => {
                tab.classList.remove('active');
            });
            
            // Remove active class from all nav tabs
            const navTabs = document.querySelectorAll('.nav-tab');
            navTabs.forEach(tab => {
                tab.classList.remove('active');
            });
            
            // Show selected tab content
            const targetTab = document.getElementById(tabName);
            if (targetTab) {
                targetTab.classList.add('active');
            }
            
            // Add active class to clicked nav tab
            event.target.classList.add('active');
        }

        // Reviewer-specific functions
        // Test function
        function testReview() {
            alert('Test function working!');
            console.log('Test review function called');
        }

        // Review form functions
        function reviewCalibration(assetId) {
            console.log('reviewCalibration called with:', assetId);
            alert('Review function called for: ' + assetId);
            
            const subtitleElement = document.getElementById('reviewFormSubtitle');
            if (subtitleElement) {
                subtitleElement.textContent = `${assetId} - Fluke 8846A Digital Multimeter`;
            }
            
            const reviewModal = document.getElementById('reviewModal');
            if (reviewModal) {
                reviewModal.classList.remove('hidden');
                updateReviewProgress();
            } else {
                console.log('reviewModal element not found');
            }
        }

        function closeReviewModal() {
            const reviewModal = document.getElementById('reviewModal');
            if (reviewModal) {
                reviewModal.classList.add('hidden');
                // Reset form
                document.querySelectorAll('#reviewModal input[type="checkbox"]').forEach(cb => cb.checked = false);
                const reviewNotes = document.getElementById('reviewNotes');
                if (reviewNotes) reviewNotes.value = '';
                updateReviewProgress();
            }
        }

        function updateReviewProgress() {
            const checkboxes = document.querySelectorAll('#reviewModal input[type="checkbox"]');
            const checked = document.querySelectorAll('#reviewModal input[type="checkbox"]:checked');
            const progress = document.getElementById('reviewProgress');
            const approveBtn = document.getElementById('approveBtn');
            
            if (progress) {
                progress.textContent = `${checked.length}/${checkboxes.length} items verified`;
            }
            
            if (approveBtn) {
                if (checked.length === checkboxes.length) {
                    approveBtn.disabled = false;
                    approveBtn.style.opacity = '1';
                } else {
                    approveBtn.disabled = true;
                    approveBtn.style.opacity = '0.6';
                }
            }
        }

        function requestCorrections() {
            const notes = document.getElementById('reviewNotes');
            const notesValue = notes ? notes.value : '';
            
            if (!notesValue.trim()) {
                alert('Please provide specific correction notes before requesting corrections.');
                return;
            }
            
            alert(`📝 Correction Request Sent\n\nCalibration returned to technician with notes:\n"${notesValue}"\n\nTechnician will be notified and tracking number assigned.`);
            closeReviewModal();
        }

        function approveReview() {
            const checkboxes = document.querySelectorAll('#reviewModal input[type="checkbox"]');
            const checked = document.querySelectorAll('#reviewModal input[type="checkbox"]:checked');
            
            if (checked.length !== checkboxes.length) {
                alert('Please verify all review items before approving.');
                return;
            }
            
            // Close review modal and open signature modal
            const reviewModal = document.getElementById('reviewModal');
            const signatureModal = document.getElementById('reviewerSignatureModal');
            
            if (reviewModal) reviewModal.classList.add('hidden');
            if (signatureModal) signatureModal.classList.remove('hidden');
            
            // Update signature modal with review data
            const instrument = document.getElementById('reviewFormSubtitle');
            const summaryInstrument = document.getElementById('reviewSummaryInstrument');
            
            if (instrument && summaryInstrument) {
                summaryInstrument.textContent = instrument.textContent;
            }
        }

        // Reviewer signature functions
        function toggleReviewerPassword() {
            const passwordInput = document.getElementById('reviewerSignerPassword');
            if (!passwordInput) return;
            
            const toggleBtn = passwordInput.nextElementSibling;
            
            if (passwordInput.type === 'password') {
                passwordInput.type = 'text';
                if (toggleBtn) toggleBtn.textContent = '🙈';
            } else {
                passwordInput.type = 'password';
                if (toggleBtn) toggleBtn.textContent = '👁️';
            }
        }

        function cancelReviewerSignature() {
            // Clear form and close modal
            const employeeId = document.getElementById('reviewerEmployeeId');
            const password = document.getElementById('reviewerSignerPassword');
            const meaning = document.getElementById('reviewerSignatureMeaning');
            const signatureModal = document.getElementById('reviewerSignatureModal');
            const reviewModal = document.getElementById('reviewModal');
            
            if (employeeId) employeeId.value = '';
            if (password) password.value = '';
            if (meaning) meaning.value = '';
            if (signatureModal) signatureModal.classList.add('hidden');
            if (reviewModal) reviewModal.classList.remove('hidden');
        }

        function confirmReviewerSignature() {
            const employeeId = document.getElementById('reviewerEmployeeId');
            const password = document.getElementById('reviewerSignerPassword');
            const meaning = document.getElementById('reviewerSignatureMeaning');
            
            const employeeIdValue = employeeId ? employeeId.value : '';
            const passwordValue = password ? password.value : '';
            const meaningValue = meaning ? meaning.value : '';
            
            // Validate required fields
            if (!employeeIdValue || !passwordValue || !meaningValue) {
                alert('❌ Please complete all required fields for electronic signature.');
                return;
            }
            
            // Simulate signature verification
            if (passwordValue.length < 6) {
                alert('❌ Invalid password. Please check your credentials.');
                return;
            }
            
            // Success - approve calibration
            alert(`✅ Calibration Review Approved!\n\nReview completed and signed:\n• Reviewer: Sarah Johnson (${employeeIdValue})\n• Signature: ${meaningValue}\n• Timestamp: ${new Date().toLocaleString()}\n• Status: Forwarded to Quality Manager\n\nCalibration record is now locked and audit trail updated.`);
            
            // Clear form and close modals
            cancelReviewerSignature();
            const reviewModal = document.getElementById('reviewModal');
            if (reviewModal) reviewModal.classList.add('hidden');
        }

        // Enable/disable submit button based on form completion
        function checkReviewerSignatureForm() {
            const employeeId = document.getElementById('reviewerEmployeeId');
            const password = document.getElementById('reviewerSignerPassword');
            const meaning = document.getElementById('reviewerSignatureMeaning');
            const submitBtn = document.getElementById('reviewerConfirmSignBtn');
            
            const employeeIdValue = employeeId ? employeeId.value : '';
            const passwordValue = password ? password.value : '';
            const meaningValue = meaning ? meaning.value : '';
            
            if (submitBtn) {
                if (employeeIdValue && passwordValue && meaningValue) {
                    submitBtn.disabled = false;
                    submitBtn.style.opacity = '1';
                } else {
                    submitBtn.disabled = true;
                    submitBtn.style.opacity = '0.6';
                }
            }
        }

        // Add event listeners for reviewer signature form validation
        document.addEventListener('DOMContentLoaded', function() {
            setTimeout(() => {
                const reviewerEmployeeInput = document.getElementById('reviewerEmployeeId');
                const reviewerPasswordInput = document.getElementById('reviewerSignerPassword');
                const reviewerMeaningSelect = document.getElementById('reviewerSignatureMeaning');
                
                if (reviewerEmployeeInput) reviewerEmployeeInput.addEventListener('input', checkReviewerSignatureForm);
                if (reviewerPasswordInput) reviewerPasswordInput.addEventListener('input', checkReviewerSignatureForm);
                if (reviewerMeaningSelect) reviewerMeaningSelect.addEventListener('change', checkReviewerSignatureForm);
            }, 100);
        });

        function reviewMeasurements(assetId) {
            alert(`📊 Reviewing measurements for ${assetId}\n\nMeasurement review interface:\n• Verify all data points\n• Check calculations\n• Validate tolerances\n• Confirm environmental conditions\n\nDetailed measurement analysis in progress...`);
        }

        // Scheduled review functions
        function startScheduledReview(assetId) {
            alert(`🚀 Starting scheduled review for ${assetId}\n\nReview session initiated:\n• Loading calibration data\n• Verifying measurements\n• Checking compliance\n• Estimated completion: 30 minutes`);
        }

        function rescheduleReview(assetId) {
            alert(`📅 Rescheduling review for ${assetId}\n\nRescheduling options:\n• Select new date/time\n• Notify technician\n• Update calendar\n• Send confirmation`);
        }

        function viewScheduleDetails(assetId) {
            alert(`📋 Schedule details for ${assetId}\n\nDetails:\n• Full calibration procedure\n• Required documentation\n• Estimated review time\n• Special requirements`);
        }

        // Completed review functions
        function viewCompletedReview(assetId) {
            alert(`📄 Viewing completed review for ${assetId}\n\nReview summary:\n• All measurements verified\n• Certificate generated\n• Quality approved\n• Ready for final certification`);
        }

        function printReport(assetId) {
            alert(`🖨️ Printing calibration report for ${assetId}\n\nPrint options:\n• Full calibration certificate\n• Measurement data sheet\n• Traceability documentation\n• Sending to default printer...`);
        }

        function viewCorrectionRequest(assetId) {
            alert(`📝 Viewing correction request for ${assetId}\n\nCorrection details:\n• Environmental data incomplete\n• Specific requirements\n• Resubmission deadline\n• Technician notified`);
        }

        function trackCorrection(assetId) {
            alert(`📊 Tracking correction status for ${assetId}\n\nStatus:\n• Request sent: Aug 19, 4:15 PM\n• Technician acknowledged: Aug 19, 4:45 PM\n• Expected completion: Aug 20, 2:00 PM\n• Current status: In progress`);
        }

        function rejectCalibration(assetId) {
            alert(`❌ Calibration Rejected: ${assetId}\n\nRejection actions:\n• Detailed feedback required\n• Returned to technician\n• Issue tracking created\n• Audit trail updated`);
        }

        function requestCorrection(assetId) {
            alert(`📝 Correction Requested: ${assetId}\n\nCorrection request:\n• Specific issues identified\n• Sent back to technician\n• Timeline for resubmission\n• Tracking number assigned`);
        }

        function viewRawData(assetId) {
            alert(`📊 Viewing raw data for ${assetId}\n\nData review interface:\n• Measurement values\n• Environmental conditions\n• Calculation worksheets\n• Standards certificates`);
        }

        function runDataValidation() {
            alert(`🔍 Running comprehensive data validation...\n\n✅ 156 records validated\n✅ No calculation errors found\n✅ Traceability verified\n✅ All compliance requirements met`);
        }

        function generateAuditReport() {
            alert(`📋 Generating audit report...\n\nReport includes:\n• All review activities\n• Electronic signatures\n• Compliance status\n• Issue tracking\n\nPDF report will be generated.`);
        }

        function generateWeeklyReport() {
            alert(`📊 Generating weekly performance report...\n\nReport contains:\n• Review statistics\n• Approval rates\n• Performance trends\n• Quality metrics\n\nExporting to Excel format.`);
        }

        // Quick action functions
        function showHighPriority() {
            alert('⚠️ High Priority Reviews\n\n2 urgent calibrations require immediate review:\n• Critical equipment overdue\n• Customer complaint investigations');
            showTab('reviews');
        }

        function showApproved() {
            alert('✅ Recently Approved Calibrations\n\n12 calibrations approved in last 24 hours\nAll forwarded to Quality Manager for final certification');
        }

        // Notification functions
        function toggleNotifications() {
            const dropdown = document.getElementById('notificationDropdown');
            dropdown.classList.toggle('hidden');
        }

        // Close notifications when clicking outside
        document.addEventListener('click', function(event) {
            const bell = document.getElementById('notificationBell');
            const dropdown = document.getElementById('notificationDropdown');
            
            if (!bell.contains(event.target)) {
                dropdown.classList.add('hidden');
            }
        });

        // Initialize the app
        document.addEventListener('DOMContentLoaded', function() {
            console.log('CalibTech Pro Reviewer Interface initialized');
            
            // Simulate connection status changes
            setInterval(() => {
                const dot = document.getElementById('connectionDot');
                const text = document.getElementById('connectionText');
                
                if (Math.random() < 0.05) {
                    dot.style.background = '#e74c3c';
                    text.textContent = 'Offline';
                }
            }, 5000);
        });
    </script>
</body>
</html>
