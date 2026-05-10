<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Planejador Financeiro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; }
        body { font-family: 'Nunito', sans-serif; background: #f0f4fa; }
        .hidden { display: none !important; }

        /* ── COLORS ── */
        :root {
            --navy: #0d1b2e;
            --navy-mid: #162438;
            --navy-light: #1e3050;
            --yellow: #f5c518;
            --yellow-dark: #d4a800;
            --white: #ffffff;
            --gray-bg: #f0f4fa;
            --gray-card: #ffffff;
            --text-dark: #0d1b2e;
            --text-mid: #4a5568;
            --text-light: #8898aa;
        }

        /* ── LOGIN ── */
        #login-screen {
            min-height: 100vh;
            background: linear-gradient(160deg, var(--navy) 0%, var(--navy-light) 60%, #1a3a5c 100%);
            display: flex; align-items: center; justify-content: center; padding: 1.5rem;
        }
        .login-card {
            background: white;
            border-radius: 28px;
            padding: 2.5rem 2rem;
            width: 100%; max-width: 420px;
            box-shadow: 0 30px 80px rgba(0,0,0,0.35);
        }
        .login-logo {
            width: 72px; height: 72px;
            background: var(--yellow);
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 1.25rem;
            box-shadow: 0 8px 20px rgba(245,197,24,0.4);
        }
        .login-input {
            width: 100%; padding: 0.875rem 1.1rem;
            border: 2px solid #e2e8f0;
            border-radius: 14px;
            font-family: 'Nunito', sans-serif;
            font-size: 0.95rem;
            outline: none;
            transition: border-color 0.2s;
            margin-bottom: 0.875rem;
        }
        .login-input:focus { border-color: var(--yellow); }
        .login-btn {
            width: 100%; padding: 0.9rem;
            background: var(--yellow);
            color: var(--navy);
            border: none; border-radius: 14px;
            font-family: 'Nunito', sans-serif;
            font-weight: 800; font-size: 1rem;
            cursor: pointer;
            transition: background 0.2s, transform 0.1s;
        }
        .login-btn:hover { background: var(--yellow-dark); transform: translateY(-1px); }

        /* ── SHELL ── */
        #app-shell {
            min-height: 100vh;
            display: flex; flex-direction: column;
        }

        /* ── TOP HEADER ── */
        .app-header {
            background: var(--navy);
            padding: 1rem 1.5rem 2.5rem;
            position: relative;
        }
        .header-top {
            display: flex; align-items: center; justify-content: space-between;
            margin-bottom: 1.5rem;
        }
        .user-greeting { display: flex; align-items: center; gap: 0.75rem; }
        .avatar {
            width: 44px; height: 44px; border-radius: 50%;
            background: var(--yellow);
            display: flex; align-items: center; justify-content: center;
            font-weight: 800; font-size: 1.1rem; color: var(--navy);
            flex-shrink: 0;
        }
        .greeting-text { color: white; }
        .greeting-text .label { font-size: 0.8rem; opacity: 0.7; }
        .greeting-text .name { font-size: 1.1rem; font-weight: 800; display: flex; align-items: center; gap: 0.3rem; }
        .header-actions { display: flex; gap: 0.5rem; }
        .icon-btn {
            width: 38px; height: 38px;
            background: rgba(255,255,255,0.12);
            border: none; border-radius: 50%;
            color: white; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            font-size: 0.9rem; transition: background 0.2s;
        }
        .icon-btn:hover { background: rgba(255,255,255,0.2); }

        /* ── QUICK ACTIONS ── */
        .quick-actions {
            display: grid; grid-template-columns: repeat(4, 1fr);
            gap: 0.5rem;
        }
        .quick-action {
            background: rgba(255,255,255,0.1);
            border-radius: 16px;
            padding: 0.75rem 0.5rem;
            text-align: center;
            cursor: pointer;
            transition: background 0.2s;
            border: none;
        }
        .quick-action:hover { background: rgba(255,255,255,0.18); }
        .quick-action-icon {
            width: 36px; height: 36px;
            background: rgba(255,255,255,0.15);
            border-radius: 10px;
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 0.4rem;
            font-size: 0.95rem; color: white;
        }
        .quick-action span {
            font-size: 0.65rem; color: rgba(255,255,255,0.85);
            font-weight: 700; display: block;
        }

        /* ── MAIN CONTENT ── */
        .main-content {
            flex: 1;
            padding: 0 1rem 6rem;
            margin-top: -1.25rem;
        }

        /* ── BALANCE CARD ── */
        .balance-card {
            background: white;
            border-radius: 22px;
            padding: 1.25rem 1.5rem;
            margin-bottom: 1.25rem;
            box-shadow: 0 4px 24px rgba(13,27,46,0.1);
            display: flex; align-items: center; justify-content: space-between;
        }
        .balance-label { font-size: 0.8rem; color: var(--text-light); font-weight: 700; }
        .balance-amount { font-size: 1.5rem; font-weight: 900; color: var(--text-dark); }
        .balance-amount.positive { color: #16a34a; }
        .balance-amount.negative { color: #dc2626; }
        .balance-icon {
            width: 46px; height: 46px;
            background: #f0f4fa; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.1rem; color: var(--navy);
        }

        /* ── SECTION HEADERS ── */
        .section-title {
            font-size: 1rem; font-weight: 800; color: var(--text-dark);
            margin: 1.25rem 0 0.75rem;
        }

        /* ── NAV CIRCLES (like reference: Voo, Hotel, Carro...) ── */
        .nav-circles {
            display: grid; grid-template-columns: repeat(5, 1fr);
            gap: 0.5rem; margin-bottom: 0.25rem;
        }
        .nav-circle { text-align: center; cursor: pointer; }
        .nav-circle-btn {
            width: 52px; height: 52px;
            background: var(--yellow);
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 0.35rem;
            font-size: 1.1rem; color: var(--navy);
            border: none; cursor: pointer;
            transition: transform 0.15s, box-shadow 0.15s;
            box-shadow: 0 3px 10px rgba(245,197,24,0.35);
        }
        .nav-circle-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 16px rgba(245,197,24,0.45); }
        .nav-circle-btn.active-tab { background: var(--navy); color: var(--yellow); }
        .nav-circle span {
            font-size: 0.62rem; font-weight: 700; color: var(--text-mid); display: block;
        }

        /* ── INFO CARDS ── */
        .info-card {
            background: white;
            border-radius: 18px;
            padding: 1.1rem 1.25rem;
            margin-bottom: 0.75rem;
            box-shadow: 0 2px 14px rgba(13,27,46,0.07);
            display: flex; align-items: center; justify-content: space-between;
            cursor: pointer; transition: box-shadow 0.2s;
        }
        .info-card:hover { box-shadow: 0 4px 20px rgba(13,27,46,0.13); }
        .info-card-left h4 { font-size: 0.92rem; font-weight: 800; color: var(--text-dark); margin-bottom: 0.2rem; }
        .info-card-left p { font-size: 0.75rem; color: var(--text-light); }
        .info-card-icon {
            width: 44px; height: 44px;
            background: #f0f4fa; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.05rem; color: var(--navy); position: relative;
        }
        .badge {
            position: absolute; top: -4px; right: -4px;
            width: 16px; height: 16px;
            background: #ef4444; border-radius: 50%;
            border: 2px solid white;
        }

        /* ── STATS ROW ── */
        .stats-row {
            display: grid; grid-template-columns: repeat(3, 1fr);
            gap: 0.75rem; margin-bottom: 1rem;
        }
        .stat-card {
            background: white;
            border-radius: 16px;
            padding: 1rem 0.85rem;
            box-shadow: 0 2px 14px rgba(13,27,46,0.07);
            text-align: center;
        }
        .stat-card .stat-val { font-size: 1rem; font-weight: 900; color: var(--text-dark); }
        .stat-card .stat-val.green { color: #16a34a; }
        .stat-card .stat-val.red { color: #dc2626; }
        .stat-card .stat-lbl { font-size: 0.62rem; font-weight: 700; color: var(--text-light); margin-top: 0.2rem; }
        .stat-card .stat-icon {
            width: 32px; height: 32px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 0.5rem; font-size: 0.85rem;
        }

        /* ── FULL-PAGE VIEWS ── */
        .page-view { display: none; flex-direction: column; }
        .page-view.active { display: flex; }
        .page-header {
            background: var(--navy);
            padding: 1rem 1.5rem 1.5rem;
            display: flex; align-items: center; gap: 1rem;
        }
        .back-btn {
            width: 36px; height: 36px;
            background: rgba(255,255,255,0.15);
            border: none; border-radius: 50%;
            color: white; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
        }
        .page-header h2 { color: white; font-size: 1.1rem; font-weight: 800; }
        .page-body { flex: 1; padding: 1rem 1rem 6rem; overflow-y: auto; }

        /* ── FORM CARD ── */
        .form-card {
            background: white; border-radius: 20px;
            padding: 1.25rem; margin-bottom: 1rem;
            box-shadow: 0 2px 14px rgba(13,27,46,0.07);
        }
        .form-label { font-size: 0.78rem; font-weight: 700; color: var(--text-mid); margin-bottom: 0.35rem; display: block; }
        .form-input, .form-select {
            width: 100%; padding: 0.75rem 0.9rem;
            border: 2px solid #e2e8f0; border-radius: 12px;
            font-family: 'Nunito', sans-serif; font-size: 0.87rem;
            outline: none; transition: border-color 0.2s; background: white;
            color: var(--text-dark);
        }
        .form-input:focus, .form-select:focus { border-color: var(--yellow); }
        .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; margin-bottom: 0.75rem; }
        .form-grid.full { grid-template-columns: 1fr; }
        .yellow-btn {
            width: 100%; padding: 0.9rem;
            background: var(--yellow); color: var(--navy);
            border: none; border-radius: 14px;
            font-family: 'Nunito', sans-serif;
            font-weight: 800; font-size: 0.95rem;
            cursor: pointer; transition: background 0.2s;
            display: flex; align-items: center; justify-content: center; gap: 0.5rem;
        }
        .yellow-btn:hover { background: var(--yellow-dark); }

        /* ── TRANSACTION LIST ── */
        .txn-item {
            background: white; border-radius: 16px;
            padding: 0.9rem 1.1rem;
            display: flex; align-items: center; gap: 0.9rem;
            margin-bottom: 0.6rem;
            box-shadow: 0 2px 10px rgba(13,27,46,0.06);
        }
        .txn-icon {
            width: 40px; height: 40px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 0.9rem; flex-shrink: 0;
        }
        .txn-icon.income { background: #dcfce7; color: #16a34a; }
        .txn-icon.expense { background: #fee2e2; color: #dc2626; }
        .txn-info { flex: 1; min-width: 0; }
        .txn-info .txn-desc { font-size: 0.85rem; font-weight: 700; color: var(--text-dark); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .txn-info .txn-meta { font-size: 0.7rem; color: var(--text-light); }
        .txn-right { text-align: right; flex-shrink: 0; }
        .txn-amount { font-size: 0.9rem; font-weight: 800; }
        .txn-amount.income { color: #16a34a; }
        .txn-amount.expense { color: #dc2626; }
        .txn-delete { color: #e2e8f0; cursor: pointer; font-size: 0.8rem; margin-top: 0.2rem; transition: color 0.2s; }
        .txn-delete:hover { color: #ef4444; }

        /* ── FILTER BAR ── */
        .filter-row {
            display: flex; gap: 0.5rem; overflow-x: auto; padding-bottom: 0.5rem;
            scrollbar-width: none;
        }
        .filter-row::-webkit-scrollbar { display: none; }
        .filter-chip {
            padding: 0.4rem 0.9rem; border-radius: 20px;
            border: 2px solid #e2e8f0; background: white;
            font-family: 'Nunito', sans-serif; font-size: 0.75rem; font-weight: 700;
            color: var(--text-mid); cursor: pointer; white-space: nowrap;
            transition: all 0.15s;
        }
        .filter-chip.active { background: var(--navy); color: white; border-color: var(--navy); }

        /* ── GOAL CARD ── */
        .goal-card {
            background: white; border-radius: 20px;
            padding: 1.25rem; margin-bottom: 0.85rem;
            box-shadow: 0 2px 14px rgba(13,27,46,0.07);
        }
        .goal-progress-bar { height: 8px; background: #f0f4fa; border-radius: 999px; overflow: hidden; margin: 0.75rem 0; }
        .goal-progress-fill { height: 100%; background: linear-gradient(90deg, var(--yellow), var(--navy)); border-radius: 999px; transition: width 0.5s; }

        /* ── CHARTS ── */
        .chart-card { background: white; border-radius: 20px; padding: 1.25rem; margin-bottom: 1rem; box-shadow: 0 2px 14px rgba(13,27,46,0.07); }
        .chart-wrap { position: relative; height: 200px; }

        /* ── BOTTOM NAV ── */
        .bottom-nav {
            position: fixed; bottom: 0; left: 0; right: 0;
            background: white;
            border-top: 1px solid #e2e8f0;
            display: flex; align-items: center; justify-content: space-around;
            padding: 0.6rem 0.5rem calc(0.6rem + env(safe-area-inset-bottom));
            z-index: 100;
            box-shadow: 0 -4px 20px rgba(13,27,46,0.08);
        }
        .nav-item {
            display: flex; flex-direction: column; align-items: center; gap: 0.25rem;
            cursor: pointer; flex: 1;
            border: none; background: none; padding: 0.25rem 0;
        }
        .nav-item i { font-size: 1.1rem; color: var(--text-light); transition: color 0.2s; }
        .nav-item span { font-size: 0.6rem; font-weight: 700; color: var(--text-light); font-family: 'Nunito', sans-serif; }
        .nav-item.active i { color: var(--navy); }
        .nav-item.active span { color: var(--navy); }
        .nav-fab {
            width: 52px; height: 52px;
            background: var(--yellow); border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.2rem; color: var(--navy);
            box-shadow: 0 4px 16px rgba(245,197,24,0.5);
            border: none; cursor: pointer;
            margin-top: -1rem;
            transition: transform 0.15s;
        }
        .nav-fab:hover { transform: scale(1.08); }

        /* ── DESKTOP LAYOUT ── */
        @media (min-width: 768px) {
            #app-shell { flex-direction: row; }
            .bottom-nav {
                position: fixed; left: 0; top: 0; bottom: 0; right: auto;
                width: 220px; flex-direction: column; justify-content: flex-start;
                border-top: none; border-right: 1px solid #e2e8f0;
                padding: 2rem 1rem; gap: 0.25rem;
                box-shadow: 4px 0 20px rgba(13,27,46,0.06);
            }
            .sidebar-logo {
                display: flex; align-items: center; gap: 0.75rem;
                padding: 0 0.5rem 1.5rem; border-bottom: 1px solid #f0f4fa;
                margin-bottom: 1rem; width: 100%;
            }
            .sidebar-logo-icon { width: 40px; height: 40px; background: var(--yellow); border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 1rem; color: var(--navy); }
            .sidebar-logo-text { font-size: 0.85rem; font-weight: 800; color: var(--navy); }
            .nav-item {
                flex-direction: row; gap: 0.75rem; justify-content: flex-start;
                padding: 0.75rem 1rem; border-radius: 14px; width: 100%;
            }
            .nav-item i { font-size: 1rem; }
            .nav-item span { font-size: 0.82rem; }
            .nav-item.active { background: #f0f4fa; }
            .nav-fab {
                width: 100%; border-radius: 14px; margin-top: 0; margin-bottom: 0.5rem;
                height: 46px; font-size: 0.9rem; gap: 0.5rem;
            }
            .nav-fab::after { content: 'Novo Lançamento'; font-family: 'Nunito', sans-serif; font-size: 0.82rem; font-weight: 800; }
            .sidebar-spacer { flex: 1; }
            .desktop-main { margin-left: 220px; flex: 1; min-height: 100vh; display: flex; flex-direction: column; }
            .app-header { padding: 1.5rem 2rem 3rem; }
            .main-content { padding: 0 2rem 2rem; max-width: 900px; width: 100%; }
            .quick-actions { grid-template-columns: repeat(4, 1fr); }
            .nav-circles { grid-template-columns: repeat(5, 1fr); }
            .page-body { padding: 1.5rem 2rem 2rem; max-width: 900px; }
            .stats-row { grid-template-columns: repeat(3, 1fr); }
        }
        @media (min-width: 1024px) {
            .stats-row { grid-template-columns: repeat(4, 1fr); }
        }

        /* ── YEAR SELECT ── */
        .year-pill {
            background: rgba(255,255,255,0.15); color: white;
            border: none; border-radius: 20px;
            padding: 0.35rem 0.85rem;
            font-family: 'Nunito', sans-serif; font-size: 0.8rem; font-weight: 700;
            cursor: pointer; outline: none;
        }
        .year-pill option { background: var(--navy); }

        /* Scrollbar hide */
        .scrollbar-hide { scrollbar-width: none; }
        .scrollbar-hide::-webkit-scrollbar { display: none; }

        /* Sidebar logo hidden on mobile */
        .sidebar-logo { display: none; }
        @media (min-width: 768px) { .sidebar-logo { display: flex; } }
        .sidebar-spacer { display: none; }
        @media (min-width: 768px) { .sidebar-spacer { display: block; } }

        /* Error box */
        .error-box { background: #fef2f2; border-left: 4px solid #ef4444; border-radius: 12px; padding: 0.75rem 1rem; color: #dc2626; font-size: 0.82rem; margin-bottom: 1rem; display: flex; align-items: center; gap: 0.5rem; }

        input[type="date"] { -webkit-appearance: textfield; appearance: textfield; }

        /* Category detail row */
        .cat-row { display: flex; align-items: center; justify-content: space-between; padding: 0.65rem 0; border-bottom: 1px solid #f0f4fa; }
        .cat-dot { width: 12px; height: 12px; border-radius: 50%; flex-shrink: 0; }
    </style>
</head>
<body>

<!-- ══════════════ LOGIN ══════════════ -->
<div id="login-screen">
    <div class="login-card">
        <div class="login-logo">
            <i class="fas fa-dollar-sign" style="font-size:1.6rem;color:var(--navy)"></i>
        </div>
        <h1 style="text-align:center;font-size:1.4rem;font-weight:900;color:var(--navy);margin-bottom:0.25rem">Planejador Financeiro</h1>
        <p style="text-align:center;font-size:0.8rem;color:var(--text-light);margin-bottom:1.5rem">Gerencie suas finanças com inteligência</p>
        <div id="login-error" class="hidden error-box"><i class="fas fa-exclamation-circle"></i><span></span></div>
        <form id="login-form">
            <label class="form-label">Email</label>
            <input type="email" id="login-email" class="login-input" placeholder="seu@email.com" autocomplete="email">
            <label class="form-label">Senha</label>
            <input type="password" id="login-password" class="login-input" placeholder="••••••••" autocomplete="current-password">
            <button type="submit" class="login-btn">Entrar no Sistema</button>
        </form>
        <p style="text-align:center;font-size:0.72rem;color:var(--text-light);margin-top:1rem"><i class="fas fa-lock"></i> Sistema de acesso exclusivo</p>
    </div>
</div>

<!-- ══════════════ APP SHELL ══════════════ -->
<div id="app-shell" class="hidden">

    <!-- ── SIDEBAR / BOTTOM NAV ── -->
    <nav class="bottom-nav" id="bottom-nav">
        <div class="sidebar-logo">
            <div class="sidebar-logo-icon"><i class="fas fa-dollar-sign"></i></div>
            <span class="sidebar-logo-text">Financeiro</span>
        </div>
        <button class="nav-fab" id="fab-btn" title="Novo Lançamento"><i class="fas fa-plus"></i></button>
        <button class="nav-item active" data-view="home"><i class="fas fa-home"></i><span>Início</span></button>
        <button class="nav-item" data-view="transactions"><i class="fas fa-list"></i><span>Lançamentos</span></button>
        <button class="nav-item" data-view="goals"><i class="fas fa-bullseye"></i><span>Objetivos</span></button>
        <button class="nav-item" data-view="analysis"><i class="fas fa-chart-pie"></i><span>Análises</span></button>
        <div class="sidebar-spacer"></div>
        <button class="nav-item" id="logout-btn"><i class="fas fa-sign-out-alt"></i><span>Sair</span></button>
    </nav>

    <!-- ── DESKTOP WRAPPER ── -->
    <div class="desktop-main" id="desktop-main">

        <!-- ════ HOME VIEW ════ -->
        <div id="view-home" class="page-view active" style="flex-direction:column">
            <div class="app-header">
                <div class="header-top">
                    <div class="user-greeting">
                        <div class="avatar" id="user-avatar">U</div>
                        <div class="greeting-text">
                            <div class="label">Olá,</div>
                            <div class="name"><span id="user-name">Usuário</span> <i class="fas fa-chevron-right" style="font-size:0.7rem;opacity:0.6"></i></div>
                        </div>
                    </div>
                    <div class="header-actions">
                        <button class="icon-btn" id="toggle-balance-btn" title="Mostrar/ocultar saldo"><i id="toggle-balance-icon" class="fas fa-eye" style="font-size:0.85rem"></i></button>
                        <select id="year-select" class="year-pill"></select>
                    </div>
                </div>
                <!-- Quick Actions -->
                <div class="quick-actions">
                    <button class="quick-action" data-view="transactions">
                        <div class="quick-action-icon"><i class="fas fa-receipt"></i></div>
                        <span>Lançamentos</span>
                    </button>
                    <button class="quick-action" data-view="categories-view">
                        <div class="quick-action-icon"><i class="fas fa-tags"></i></div>
                        <span>Categorias</span>
                    </button>
                    <button class="quick-action" data-view="goals">
                        <div class="quick-action-icon"><i class="fas fa-bullseye"></i></div>
                        <span>Objetivos</span>
                    </button>
                    <button class="quick-action" data-view="analysis">
                        <div class="quick-action-icon"><i class="fas fa-chart-bar"></i></div>
                        <span>Análises</span>
                    </button>
                </div>
            </div>

            <div class="main-content">
                <!-- Balance -->
                <div class="balance-card" style="margin-top:0">
                    <div>
                        <div class="balance-label">Saldo do ano</div>
                        <div class="balance-amount positive" id="year-balance-value">R$ 0,00</div>
                        <div style="font-size:0.7rem;color:var(--text-light);margin-top:0.15rem" id="overview-month-label"></div>
                    </div>
                    <div class="balance-icon"><i class="fas fa-wallet"></i></div>
                </div>

                <!-- Month Stats -->
                <p class="section-title">Resumo do Mês</p>
                <div class="stats-row">
                    <div class="stat-card">
                        <div class="stat-icon" style="background:#dcfce7"><i class="fas fa-arrow-down" style="color:#16a34a;font-size:0.8rem"></i></div>
                        <div class="stat-val green" id="total-income">R$ 0</div>
                        <div class="stat-lbl">Receita</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-icon" style="background:#fee2e2"><i class="fas fa-arrow-up" style="color:#dc2626;font-size:0.8rem"></i></div>
                        <div class="stat-val red" id="total-expenses">R$ 0</div>
                        <div class="stat-lbl">Despesas</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-icon" style="background:#dbeafe"><i class="fas fa-piggy-bank" style="color:#2563eb;font-size:0.8rem"></i></div>
                        <div class="stat-val" id="total-savings" style="color:#2563eb">R$ 0</div>
                        <div class="stat-lbl">Economia</div>
                    </div>
                    <div class="stat-card" style="display:none" id="rate-card">
                        <div class="stat-icon" style="background:#f3e8ff"><i class="fas fa-percent" style="color:#7c3aed;font-size:0.8rem"></i></div>
                        <div class="stat-val" id="savings-rate" style="color:#7c3aed">0%</div>
                        <div class="stat-lbl">Poupança</div>
                    </div>
                </div>

                <!-- Nav circles (tab-like) -->
                <p class="section-title">Explorar</p>
                <div class="nav-circles" style="margin-bottom:1rem">
                    <div class="nav-circle">
                        <button class="nav-circle-btn" data-view="home"><i class="fas fa-home"></i></button>
                        <span>Visão Geral</span>
                    </div>
                    <div class="nav-circle">
                        <button class="nav-circle-btn" data-view="transactions"><i class="fas fa-list-ul"></i></button>
                        <span>Lançamentos</span>
                    </div>
                    <div class="nav-circle">
                        <button class="nav-circle-btn" data-view="categories-view"><i class="fas fa-tags"></i></button>
                        <span>Categorias</span>
                    </div>
                    <div class="nav-circle">
                        <button class="nav-circle-btn" data-view="goals"><i class="fas fa-star"></i></button>
                        <span>Objetivos</span>
                    </div>
                    <div class="nav-circle">
                        <button class="nav-circle-btn" data-view="analysis"><i class="fas fa-chart-pie"></i></button>
                        <span>Análises</span>
                    </div>
                </div>

                <!-- Info Cards -->
                <div class="info-card" onclick="navigate('transactions')">
                    <div class="info-card-left">
                        <h4>Lançamentos Recentes</h4>
                        <p id="txn-count-label">Veja todos os lançamentos</p>
                    </div>
                    <div class="info-card-icon"><i class="fas fa-chevron-right"></i><div class="badge"></div></div>
                </div>
                <div class="info-card" onclick="navigate('goals')">
                    <div class="info-card-left">
                        <h4>Meus Objetivos</h4>
                        <p id="goals-count-label">Acompanhe suas metas</p>
                    </div>
                    <div class="info-card-icon"><i class="fas fa-chevron-right"></i></div>
                </div>

                <!-- Cashflow chart -->
                <p class="section-title">Fluxo de Caixa <span style="font-size:0.72rem;color:var(--text-light);font-weight:600" id="chart-year-label"></span></p>
                <div class="chart-card">
                    <div class="chart-wrap"><canvas id="cashflow-chart"></canvas></div>
                </div>
            </div>
        </div>

        <!-- ════ TRANSACTIONS VIEW ════ -->
        <div id="view-transactions" class="page-view" style="flex-direction:column">
            <div class="page-header">
                <button class="back-btn" onclick="navigate('home')"><i class="fas fa-arrow-left"></i></button>
                <h2>Lançamentos</h2>
            </div>
            <div class="page-body">
                <!-- Filters -->
                <div class="filter-row" id="filter-row" style="margin-bottom:1rem">
                    <button class="filter-chip active" data-ftype="">Todos</button>
                    <button class="filter-chip" data-ftype="income">Receitas</button>
                    <button class="filter-chip" data-ftype="expense">Despesas</button>
                </div>
                <div class="form-card" style="padding:0.75rem 1rem;margin-bottom:1rem">
                    <div class="form-grid">
                        <div>
                            <label class="form-label">Ano</label>
                            <select id="filter-year" class="form-select" style="padding:0.55rem 0.75rem;font-size:0.8rem">
                                <option value="">Todos</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label">Mês</label>
                            <select id="filter-month" class="form-select" style="padding:0.55rem 0.75rem;font-size:0.8rem">
                                <option value="">Todos</option>
                                <option value="0">Jan</option><option value="1">Fev</option><option value="2">Mar</option>
                                <option value="3">Abr</option><option value="4">Mai</option><option value="5">Jun</option>
                                <option value="6">Jul</option><option value="7">Ago</option><option value="8">Set</option>
                                <option value="9">Out</option><option value="10">Nov</option><option value="11">Dez</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label">Categoria</label>
                            <select id="filter-category" class="form-select" style="padding:0.55rem 0.75rem;font-size:0.8rem">
                                <option value="">Todas</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label">Buscar</label>
                            <input type="text" id="filter-search" class="form-input" style="padding:0.55rem 0.75rem;font-size:0.8rem" placeholder="Descrição...">
                        </div>
                    </div>
                </div>
                <p style="font-size:0.78rem;font-weight:700;color:var(--text-light);margin-bottom:0.6rem"><span id="transaction-count">0</span> lançamento(s)</p>
                <div id="transaction-list"></div>
                <div id="no-transactions" class="hidden" style="text-align:center;padding:2rem;color:var(--text-light);font-size:0.85rem">Nenhum lançamento encontrado</div>
            </div>
        </div>

        <!-- ════ ADD TRANSACTION VIEW ════ -->
        <div id="view-add-transaction" class="page-view" style="flex-direction:column">
            <div class="page-header">
                <button class="back-btn" onclick="navigate('home')"><i class="fas fa-arrow-left"></i></button>
                <h2>Novo Lançamento</h2>
            </div>
            <div class="page-body">
                <div class="form-card">
                    <div class="form-grid">
                        <div>
                            <label class="form-label">Data</label>
                            <input type="date" id="new-transaction-date" class="form-input">
                        </div>
                        <div>
                            <label class="form-label">Tipo</label>
                            <select id="new-transaction-type" class="form-select">
                                <option value="expense">Despesa</option>
                                <option value="income">Receita</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label">Categoria</label>
                            <select id="new-transaction-category" class="form-select"></select>
                        </div>
                        <div>
                            <label class="form-label">Valor (R$)</label>
                            <input type="number" step="0.01" id="new-transaction-amount" class="form-input" placeholder="0,00">
                        </div>
                    </div>
                    <div style="margin-bottom:0.75rem">
                        <label class="form-label">Descrição</label>
                        <input type="text" id="new-transaction-description" class="form-input" placeholder="Descreva o lançamento">
                    </div>
                    <button class="yellow-btn" id="add-transaction-btn"><i class="fas fa-plus"></i> Adicionar Lançamento</button>
                </div>
            </div>
        </div>

        <!-- ════ CATEGORIES VIEW ════ -->
        <div id="view-categories-view" class="page-view" style="flex-direction:column">
            <div class="page-header">
                <button class="back-btn" onclick="navigate('home')"><i class="fas fa-arrow-left"></i></button>
                <h2>Categorias</h2>
            </div>
            <div class="page-body">
                <div class="form-card" style="padding:0.75rem 1rem;margin-bottom:1rem">
                    <div class="form-grid">
                        <div>
                            <label class="form-label">Ano</label>
                            <select id="category-filter-year" class="form-select" style="padding:0.55rem;font-size:0.8rem">
                                <option value="">Todos</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label">Mês</label>
                            <select id="category-filter-month" class="form-select" style="padding:0.55rem;font-size:0.8rem">
                                <option value="">Todos</option>
                                <option value="0">Jan</option><option value="1">Fev</option><option value="2">Mar</option>
                                <option value="3">Abr</option><option value="4">Mai</option><option value="5">Jun</option>
                                <option value="6">Jul</option><option value="7">Ago</option><option value="8">Set</option>
                                <option value="9">Out</option><option value="10">Nov</option><option value="11">Dez</option>
                            </select>
                        </div>
                    </div>
                </div>
                <div class="chart-card">
                    <p style="font-size:0.85rem;font-weight:800;color:var(--text-dark);margin-bottom:0.75rem">Distribuição de Despesas</p>
                    <div class="chart-wrap"><canvas id="category-chart"></canvas></div>
                </div>
                <div class="chart-card">
                    <p style="font-size:0.85rem;font-weight:800;color:var(--text-dark);margin-bottom:0.75rem">Detalhamento</p>
                    <div id="category-details"></div>
                </div>
            </div>
        </div>

        <!-- ════ GOALS VIEW ════ -->
        <div id="view-goals" class="page-view" style="flex-direction:column">
            <div class="page-header">
                <button class="back-btn" onclick="navigate('home')"><i class="fas fa-arrow-left"></i></button>
                <h2>Objetivos Financeiros</h2>
            </div>
            <div class="page-body">
                <div class="form-card">
                    <p style="font-size:0.9rem;font-weight:800;color:var(--text-dark);margin-bottom:0.75rem">Novo Objetivo</p>
                    <div class="form-grid">
                        <div>
                            <label class="form-label">Nome</label>
                            <input type="text" id="new-goal-name" class="form-input" placeholder="Ex: Comprar carro">
                        </div>
                        <div>
                            <label class="form-label">Meta (R$)</label>
                            <input type="number" step="0.01" id="new-goal-target" class="form-input" placeholder="10000">
                        </div>
                        <div>
                            <label class="form-label">Atual (R$)</label>
                            <input type="number" step="0.01" id="new-goal-current" class="form-input" placeholder="0">
                        </div>
                        <div>
                            <label class="form-label">Data Limite</label>
                            <input type="date" id="new-goal-deadline" class="form-input">
                        </div>
                    </div>
                    <button class="yellow-btn" id="add-goal-btn"><i class="fas fa-plus"></i> Adicionar Objetivo</button>
                </div>
                <div id="goals-list"></div>
                <div id="no-goals" class="hidden" style="text-align:center;padding:2rem;color:var(--text-light);font-size:0.85rem">Nenhum objetivo cadastrado.</div>
            </div>
        </div>

        <!-- ════ ANALYSIS VIEW ════ -->
        <div id="view-analysis" class="page-view" style="flex-direction:column">
            <div class="page-header">
                <button class="back-btn" onclick="navigate('home')"><i class="fas fa-arrow-left"></i></button>
                <h2>Análises Financeiras</h2>
            </div>
            <div class="page-body">
                <div class="chart-card">
                    <p style="font-size:0.85rem;font-weight:800;color:var(--text-dark);margin-bottom:0.75rem">Comparação Mensal</p>
                    <div class="chart-wrap"><canvas id="monthly-chart"></canvas></div>
                </div>
                <div class="form-card" style="background:linear-gradient(135deg,var(--navy),var(--navy-light))">
                    <p style="font-size:0.8rem;font-weight:700;color:rgba(255,255,255,0.7)">Taxa de Poupança</p>
                    <p id="analysis-savings-rate" style="font-size:2rem;font-weight:900;color:var(--yellow);margin:0.25rem 0">0%</p>
                    <p id="recommendation" style="font-size:0.78rem;color:rgba(255,255,255,0.8)">Considere aumentar sua taxa de poupança para pelo menos 20%</p>
                </div>
                <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-bottom:1rem">
                    <div class="stat-card"><div class="stat-icon" style="background:#dcfce7"><i class="fas fa-arrow-down" style="color:#16a34a;font-size:0.8rem"></i></div><div class="stat-val green" id="analysis-income">R$ 0</div><div class="stat-lbl">Receita (mês)</div></div>
                    <div class="stat-card"><div class="stat-icon" style="background:#fee2e2"><i class="fas fa-arrow-up" style="color:#dc2626;font-size:0.8rem"></i></div><div class="stat-val red" id="analysis-expenses">R$ 0</div><div class="stat-lbl">Despesas (mês)</div></div>
                </div>
            </div>
        </div>

    </div><!-- /desktop-main -->
</div><!-- /app-shell -->

<!-- Firebase -->
<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
    import { getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
    import { getFirestore, collection, addDoc, getDocs, deleteDoc, doc, updateDoc, query, where } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

    const firebaseConfig = {
        apiKey: "AIzaSyCdLPPg0DNm99j5sL02QGONqa_LQZ4Ns7M",
        authDomain: "financial-planner-e90e2.firebaseapp.com",
        projectId: "financial-planner-e90e2",
        storageBucket: "financial-planner-e90e2.firebasestorage.app",
        messagingSenderId: "313457678965",
        appId: "1:313457678965:web:3d2059b93cc7cabf59f63c"
    };
    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    const categories = {
        expense: ['Moradia', 'Alimentação', 'Transporte', 'Saúde', 'Lazer', 'Educação', 'Cartão de Crédito', 'Outros'],
        income: ['Salário', 'Freelance', 'Investimentos', 'Outros']
    };

    let transactions = [], goals = [], currentUser = null;
    let selectedYear = new Date().getFullYear();
    let filters = { year: String(new Date().getFullYear()), month: String(new Date().getMonth()), category: '', type: '', search: '' };
    let categoryFilters = { year: String(new Date().getFullYear()), month: String(new Date().getMonth()) };
    let cashflowChart, monthlyChart, categoryChart;
    let balanceVisible = localStorage.getItem('balanceVisible') !== 'false';

    // ── AUTH ──
    onAuthStateChanged(auth, async (user) => {
        if (user) {
            currentUser = user;
            const name = user.email.split('@')[0];
            document.getElementById('user-name').textContent = name;
            document.getElementById('user-avatar').textContent = name[0].toUpperCase();
            document.getElementById('login-screen').classList.add('hidden');
            document.getElementById('app-shell').classList.remove('hidden');
            await loadUserData();
            updateUI();
        } else {
            currentUser = null;
            document.getElementById('login-screen').classList.remove('hidden');
            document.getElementById('app-shell').classList.add('hidden');
        }
    });

    document.getElementById('login-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        const email = document.getElementById('login-email').value.trim();
        const password = document.getElementById('login-password').value.trim();
        const errorDiv = document.getElementById('login-error');
        const errorSpan = errorDiv.querySelector('span');
        errorDiv.classList.remove('hidden');
        errorSpan.textContent = 'Conectando...';
        try {
            await signInWithEmailAndPassword(auth, email, password);
            document.getElementById('login-form').reset();
            errorDiv.classList.add('hidden');
        } catch (error) {
            errorDiv.classList.remove('hidden');
            if (['auth/wrong-password','auth/user-not-found','auth/invalid-credential'].includes(error.code)) {
                errorSpan.textContent = 'Email ou senha incorretos.';
            } else if (error.code === 'auth/network-request-failed') {
                errorSpan.textContent = 'Sem conexão com internet.';
            } else if (error.code === 'auth/too-many-requests') {
                errorSpan.textContent = 'Muitas tentativas. Aguarde.';
            } else {
                errorSpan.textContent = 'Erro ao fazer login. Tente novamente.';
            }
        }
    });

    document.getElementById('logout-btn').addEventListener('click', async () => {
        await signOut(auth); transactions = []; goals = [];
    });

    // ── LOAD DATA ──
    async function loadUserData() {
        if (!currentUser) return;
        const tq = query(collection(db, 'transactions'), where('userId', '==', currentUser.uid));
        const ts = await getDocs(tq);
        transactions = ts.docs.map(d => ({ id: d.id, ...d.data() }));
        const gq = query(collection(db, 'goals'), where('userId', '==', currentUser.uid));
        const gs = await getDocs(gq);
        goals = gs.docs.map(d => ({ id: d.id, ...d.data() }));
        updateYears();
    }

    function updateYears() {
        const now = new Date();
        const cy = now.getFullYear();
        const years = [...new Set([...transactions.map(t => new Date(t.date).getFullYear()), cy, cy+1, cy+2, cy+3, cy+4])].sort();
        const opts = years.map(y => `<option value="${y}">${y}</option>`).join('');
        const allOpt = '<option value="">Todos</option>' + opts;
        document.getElementById('year-select').innerHTML = opts;
        document.getElementById('year-select').value = selectedYear;
        document.getElementById('filter-year').innerHTML = allOpt;
        document.getElementById('category-filter-year').innerHTML = allOpt;
        document.getElementById('filter-year').value = String(cy);
        document.getElementById('filter-month').value = String(now.getMonth());
        document.getElementById('category-filter-year').value = String(cy);
        document.getElementById('category-filter-month').value = String(now.getMonth());
        filters.year = String(cy); filters.month = String(now.getMonth());
        categoryFilters.year = String(cy); categoryFilters.month = String(now.getMonth());
        // filter-category
        const cats = [...new Set([...categories.expense, ...categories.income])];
        document.getElementById('filter-category').innerHTML = '<option value="">Todas</option>' + cats.map(c => `<option value="${c}">${c}</option>`).join('');
    }

    // ── NAVIGATION ──
    window.navigate = function(view) {
        document.querySelectorAll('.page-view').forEach(v => v.classList.remove('active'));
        const el = document.getElementById('view-' + view);
        if (el) { el.classList.add('active'); }
        document.querySelectorAll('.nav-item[data-view]').forEach(b => {
            b.classList.toggle('active', b.dataset.view === view);
        });
        if (['home','categories-view','analysis'].includes(view)) updateCharts();
    };

    // NAV items
    document.querySelectorAll('.nav-item[data-view], .quick-action[data-view], .nav-circle-btn[data-view]').forEach(btn => {
        btn.addEventListener('click', () => navigate(btn.dataset.view));
    });
    document.getElementById('fab-btn').addEventListener('click', () => navigate('add-transaction'));

    // Type filter chips
    document.getElementById('filter-row').addEventListener('click', e => {
        const chip = e.target.closest('.filter-chip');
        if (!chip) return;
        document.querySelectorAll('.filter-chip').forEach(c => c.classList.remove('active'));
        chip.classList.add('active');
        filters.type = chip.dataset.ftype;
        updateUI();
    });

    // ── UPDATE CATEGORIES SELECT ──
    function updateCategories() {
        const type = document.getElementById('new-transaction-type').value;
        document.getElementById('new-transaction-category').innerHTML = categories[type].map(c => `<option value="${c}">${c}</option>`).join('');
    }
    document.getElementById('new-transaction-type').addEventListener('change', updateCategories);
    updateCategories();

    // ── YEAR SELECT ──
    document.getElementById('year-select').addEventListener('change', () => {
        selectedYear = parseInt(document.getElementById('year-select').value);
        updateUI();
    });

    // ── FILTERS ──
    document.getElementById('filter-year').addEventListener('change', e => { filters.year = e.target.value; updateUI(); });
    document.getElementById('filter-month').addEventListener('change', e => { filters.month = e.target.value; updateUI(); });
    document.getElementById('filter-category').addEventListener('change', e => { filters.category = e.target.value; updateUI(); });
    document.getElementById('filter-search').addEventListener('input', e => { filters.search = e.target.value; updateUI(); });
    document.getElementById('category-filter-year').addEventListener('change', e => { categoryFilters.year = e.target.value; updateCharts(); });
    document.getElementById('category-filter-month').addEventListener('change', e => { categoryFilters.month = e.target.value; updateCharts(); });

    function getFilteredTransactions() {
        return transactions.filter(t => {
            const d = new Date(t.date);
            if (filters.year && d.getFullYear() !== parseInt(filters.year)) return false;
            if (filters.month !== '' && d.getMonth() !== parseInt(filters.month)) return false;
            if (filters.category && t.category !== filters.category) return false;
            if (filters.type && t.type !== filters.type) return false;
            if (filters.search && !t.description.toLowerCase().includes(filters.search.toLowerCase())) return false;
            return true;
        });
    }

    // ── ADD TRANSACTION ──
    document.getElementById('add-transaction-btn').addEventListener('click', async () => {
        if (!currentUser) return;
        const date = document.getElementById('new-transaction-date').value;
        const type = document.getElementById('new-transaction-type').value;
        const category = document.getElementById('new-transaction-category').value;
        const amount = parseFloat(document.getElementById('new-transaction-amount').value);
        const description = document.getElementById('new-transaction-description').value;
        if (!date || !amount || !description) { alert('Preencha todos os campos.'); return; }
        const transaction = { userId: currentUser.uid, date, type, category, amount, description, createdAt: new Date().toISOString() };
        try {
            const docRef = await addDoc(collection(db, 'transactions'), transaction);
            transactions.push({ id: docRef.id, ...transaction });
            document.getElementById('new-transaction-date').value = '';
            document.getElementById('new-transaction-amount').value = '';
            document.getElementById('new-transaction-description').value = '';
            updateCategories(); updateYears(); updateUI();
            alert('Lançamento adicionado!');
            navigate('transactions');
        } catch (err) { alert('Erro: ' + err.message); }
    });

    // ── DELETE TRANSACTION ──
    window.deleteTransaction = async (id) => {
        if (!confirm('Excluir este lançamento?')) return;
        try {
            await deleteDoc(doc(db, 'transactions', id));
            transactions = transactions.filter(t => t.id !== id);
            updateYears(); updateUI();
        } catch (err) { alert('Erro ao excluir.'); }
    };

    // ── ADD GOAL ──
    document.getElementById('add-goal-btn').addEventListener('click', async () => {
        if (!currentUser) return;
        const goal = {
            userId: currentUser.uid,
            name: document.getElementById('new-goal-name').value,
            target: parseFloat(document.getElementById('new-goal-target').value),
            current: parseFloat(document.getElementById('new-goal-current').value),
            deadline: document.getElementById('new-goal-deadline').value
        };
        if (!goal.name || !goal.target || !goal.deadline) { alert('Preencha todos os campos.'); return; }
        try {
            const docRef = await addDoc(collection(db, 'goals'), goal);
            goals.push({ id: docRef.id, ...goal });
            document.getElementById('new-goal-name').value = '';
            document.getElementById('new-goal-target').value = '';
            document.getElementById('new-goal-current').value = '';
            document.getElementById('new-goal-deadline').value = '';
            updateUI();
        } catch (err) { alert('Erro ao adicionar objetivo.'); }
    });

    // ── DELETE GOAL ──
    window.deleteGoal = async (id) => {
        if (!confirm('Excluir este objetivo?')) return;
        try {
            await deleteDoc(doc(db, 'goals', id));
            goals = goals.filter(g => g.id !== id); updateUI();
        } catch (err) { alert('Erro ao excluir.'); }
    };

    // ── UPDATE GOAL PROGRESS ──
    window.updateGoalProgress = async (id, value) => {
        const newValue = parseFloat(value) || 0;
        try {
            await updateDoc(doc(db, 'goals', id), { current: newValue });
            goals = goals.map(g => g.id === id ? { ...g, current: newValue } : g);
            updateUI();
        } catch (err) { alert('Erro ao atualizar.'); }
    };

    // ── BALANCE TOGGLE ──
    function applyBalanceVisibility() {
        const icon = document.getElementById('toggle-balance-icon');
        const el = document.getElementById('year-balance-value');
        if (balanceVisible) {
            icon.className = 'fas fa-eye'; updateYearBalance();
        } else {
            icon.className = 'fas fa-eye-slash';
            el.textContent = '••••••'; el.className = 'balance-amount';
        }
    }
    document.getElementById('toggle-balance-btn').addEventListener('click', () => {
        balanceVisible = !balanceVisible;
        localStorage.setItem('balanceVisible', balanceVisible);
        applyBalanceVisibility();
    });
    function updateYearBalance() {
        if (!balanceVisible) return;
        const yt = transactions.filter(t => new Date(t.date).getFullYear() === selectedYear);
        const income = yt.filter(t => t.type === 'income').reduce((s, t) => s + t.amount, 0);
        const expenses = yt.filter(t => t.type === 'expense').reduce((s, t) => s + t.amount, 0);
        const bal = income - expenses;
        const el = document.getElementById('year-balance-value');
        el.textContent = `R$ ${bal.toLocaleString('pt-BR', { minimumFractionDigits: 2 })}`;
        el.className = `balance-amount ${bal >= 0 ? 'positive' : 'negative'}`;
    }
    applyBalanceVisibility();

    // ── CHARTS ──
    function updateCharts() {
        const monthlyData = ['Jan','Fev','Mar','Abr','Mai','Jun','Jul','Ago','Set','Out','Nov','Dez'].map((m, i) => {
            const mt = transactions.filter(t => { const d = new Date(t.date); return d.getFullYear() === selectedYear && d.getMonth() === i; });
            const income = mt.filter(t => t.type === 'income').reduce((s, t) => s + t.amount, 0);
            const expenses = mt.filter(t => t.type === 'expense').reduce((s, t) => s + t.amount, 0);
            return { month: m, income, expenses, savings: income - expenses };
        });

        const catData = (() => {
            let ct = transactions.filter(t => t.type === 'expense');
            if (categoryFilters.year) ct = ct.filter(t => new Date(t.date).getFullYear() === parseInt(categoryFilters.year));
            else ct = ct.filter(t => new Date(t.date).getFullYear() === selectedYear);
            if (categoryFilters.month !== '') ct = ct.filter(t => new Date(t.date).getMonth() === parseInt(categoryFilters.month));
            const totals = {};
            ct.forEach(t => { totals[t.category] = (totals[t.category] || 0) + t.amount; });
            const colors = ['#f5c518','#0d1b2e','#3b82f6','#10b981','#f59e0b','#ef4444','#8b5cf6','#ec4899'];
            return Object.entries(totals).map(([name, value], i) => ({ name, value, color: colors[i % colors.length] }));
        })();

        document.getElementById('chart-year-label').textContent = selectedYear;

        const cashflowEl = document.getElementById('cashflow-chart');
        if (cashflowEl) {
            if (cashflowChart) cashflowChart.destroy();
            cashflowChart = new Chart(cashflowEl, {
                type: 'line',
                data: {
                    labels: monthlyData.map(d => d.month),
                    datasets: [
                        { label: 'Receita', data: monthlyData.map(d => d.income), borderColor: '#10b981', backgroundColor: 'rgba(16,185,129,0.08)', fill: true, tension: 0.4, pointBackgroundColor: '#10b981', pointRadius: 4 },
                        { label: 'Despesas', data: monthlyData.map(d => d.expenses), borderColor: '#ef4444', backgroundColor: 'rgba(239,68,68,0.08)', fill: true, tension: 0.4, pointBackgroundColor: '#ef4444', pointRadius: 4 },
                        { label: 'Economia', data: monthlyData.map(d => d.savings), borderColor: '#f5c518', backgroundColor: 'rgba(245,197,24,0.08)', fill: true, tension: 0.4, pointBackgroundColor: '#f5c518', pointRadius: 4 }
                    ]
                },
                options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { font: { family: 'Nunito', size: 11 }, boxWidth: 12 } } }, scales: { x: { ticks: { font: { family: 'Nunito', size: 10 } } }, y: { ticks: { font: { family: 'Nunito', size: 10 } } } } }
            });
        }

        const monthlyEl = document.getElementById('monthly-chart');
        if (monthlyEl) {
            if (monthlyChart) monthlyChart.destroy();
            monthlyChart = new Chart(monthlyEl, {
                type: 'bar',
                data: {
                    labels: monthlyData.map(d => d.month),
                    datasets: [
                        { label: 'Receita', data: monthlyData.map(d => d.income), backgroundColor: '#10b981', borderRadius: 6 },
                        { label: 'Despesas', data: monthlyData.map(d => d.expenses), backgroundColor: '#ef4444', borderRadius: 6 }
                    ]
                },
                options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { font: { family: 'Nunito', size: 11 }, boxWidth: 12 } } }, scales: { x: { ticks: { font: { family: 'Nunito', size: 10 } } }, y: { ticks: { font: { family: 'Nunito', size: 10 } } } } }
            });
        }

        const catEl = document.getElementById('category-chart');
        if (catEl) {
            if (categoryChart) categoryChart.destroy();
            categoryChart = new Chart(catEl, {
                type: 'doughnut',
                data: {
                    labels: catData.map(d => d.name),
                    datasets: [{ data: catData.map(d => d.value), backgroundColor: catData.map(d => d.color), borderWidth: 3, borderColor: '#fff' }]
                },
                options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom', labels: { font: { family: 'Nunito', size: 11 }, boxWidth: 12 } } } }
            });
        }

        const totalCat = catData.reduce((s, c) => s + c.value, 0);
        const catDetails = document.getElementById('category-details');
        if (catDetails) {
            catDetails.innerHTML = catData.length > 0 ? catData.map(c => `
                <div class="cat-row">
                    <div style="display:flex;align-items:center;gap:0.6rem">
                        <div class="cat-dot" style="background:${c.color}"></div>
                        <span style="font-size:0.82rem;font-weight:700;color:var(--text-dark)">${c.name}</span>
                    </div>
                    <div style="text-align:right">
                        <div style="font-size:0.85rem;font-weight:800;color:var(--text-dark)">R$ ${c.value.toLocaleString('pt-BR')}</div>
                        <div style="font-size:0.68rem;color:var(--text-light)">${((c.value/totalCat)*100).toFixed(1)}%</div>
                    </div>
                </div>
            `).join('') : '<p style="text-align:center;color:var(--text-light);font-size:0.82rem;padding:1rem 0">Nenhuma despesa no período</p>';
        }
    }

    // ── UPDATE UI ──
    function updateUI() {
        if (!currentUser) return;
        updateYearBalance();

        const now = new Date();
        const cm = now.getMonth(), cy = now.getFullYear();
        const months = ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
        document.getElementById('overview-month-label').textContent = `${months[cm]} ${cy}`;

        const cmt = transactions.filter(t => { const d = new Date(t.date); return d.getFullYear() === cy && d.getMonth() === cm; });
        const income = cmt.filter(t => t.type === 'income').reduce((s, t) => s + t.amount, 0);
        const expenses = cmt.filter(t => t.type === 'expense').reduce((s, t) => s + t.amount, 0);
        const savings = income - expenses;
        const rate = income > 0 ? (savings / income) * 100 : 0;

        document.getElementById('total-income').textContent = `R$ ${income.toLocaleString('pt-BR')}`;
        document.getElementById('total-expenses').textContent = `R$ ${expenses.toLocaleString('pt-BR')}`;
        document.getElementById('total-savings').textContent = `R$ ${savings.toLocaleString('pt-BR')}`;
        document.getElementById('savings-rate').textContent = `${rate.toFixed(1)}%`;
        document.getElementById('analysis-savings-rate').textContent = `${rate.toFixed(1)}%`;
        document.getElementById('analysis-income').textContent = `R$ ${income.toLocaleString('pt-BR')}`;
        document.getElementById('analysis-expenses').textContent = `R$ ${expenses.toLocaleString('pt-BR')}`;
        document.getElementById('recommendation').textContent = rate < 20 ? 'Considere aumentar sua taxa de poupança para pelo menos 20%' : 'Excelente taxa de poupança! Continue assim 🎉';

        // Transactions list
        const filtered = getFilteredTransactions().sort((a, b) => new Date(b.date) - new Date(a.date));
        document.getElementById('transaction-count').textContent = filtered.length;
        document.getElementById('txn-count-label').textContent = `${transactions.length} lançamento(s) no total`;
        document.getElementById('goals-count-label').textContent = `${goals.length} objetivo(s) cadastrado(s)`;

        const list = document.getElementById('transaction-list');
        list.innerHTML = filtered.map(t => `
            <div class="txn-item">
                <div class="txn-icon ${t.type}">
                    <i class="fas ${t.type === 'income' ? 'fa-arrow-down' : 'fa-arrow-up'}"></i>
                </div>
                <div class="txn-info">
                    <div class="txn-desc">${t.description}</div>
                    <div class="txn-meta">${new Date(t.date).toLocaleDateString('pt-BR')} · ${t.category}</div>
                </div>
                <div class="txn-right">
                    <div class="txn-amount ${t.type}">${t.type === 'income' ? '+' : '-'} R$ ${t.amount.toLocaleString('pt-BR')}</div>
                    <div class="txn-delete" onclick="deleteTransaction('${t.id}')"><i class="fas fa-trash-alt"></i></div>
                </div>
            </div>
        `).join('');
        document.getElementById('no-transactions').classList.toggle('hidden', filtered.length > 0);

        // Goals
        const goalsList = document.getElementById('goals-list');
        goalsList.innerHTML = goals.map(g => {
            const pct = Math.min((g.current / g.target) * 100, 100);
            return `
            <div class="goal-card">
                <div style="display:flex;justify-content:space-between;align-items:start">
                    <div>
                        <p style="font-size:0.95rem;font-weight:800;color:var(--text-dark)">${g.name}</p>
                        <p style="font-size:0.72rem;color:var(--text-light)">Até ${new Date(g.deadline).toLocaleDateString('pt-BR')}</p>
                    </div>
                    <div style="display:flex;align-items:center;gap:0.5rem">
                        <span style="background:var(--navy);color:var(--yellow);padding:0.25rem 0.65rem;border-radius:20px;font-size:0.75rem;font-weight:800">${Math.round(pct)}%</span>
                        <button onclick="deleteGoal('${g.id}')" style="color:#e2e8f0;border:none;background:none;cursor:pointer;font-size:0.85rem" onmouseover="this.style.color='#ef4444'" onmouseout="this.style.color='#e2e8f0'"><i class="fas fa-trash-alt"></i></button>
                    </div>
                </div>
                <div class="goal-progress-bar"><div class="goal-progress-fill" style="width:${pct}%"></div></div>
                <div style="display:flex;justify-content:space-between;font-size:0.75rem;color:var(--text-light);margin-bottom:0.75rem">
                    <span>Atual: <strong style="color:var(--text-dark)">R$ ${g.current.toLocaleString('pt-BR')}</strong></span>
                    <span>Meta: <strong style="color:var(--text-dark)">R$ ${g.target.toLocaleString('pt-BR')}</strong></span>
                </div>
                <div style="display:flex;gap:0.5rem">
                    <input type="number" step="0.01" value="${g.current}" class="form-input" style="padding:0.6rem 0.75rem;font-size:0.82rem" placeholder="Atualizar">
                    <button onclick="updateGoalProgress('${g.id}', this.previousElementSibling.value)" style="padding:0.6rem 1rem;background:var(--navy);color:var(--yellow);border:none;border-radius:12px;font-family:'Nunito',sans-serif;font-weight:800;font-size:0.8rem;cursor:pointer;white-space:nowrap">Atualizar</button>
                </div>
            </div>`;
        }).join('');
        document.getElementById('no-goals').classList.toggle('hidden', goals.length > 0);

        updateCharts();
    }

    updateYears();
</script>
</body>
</html>
