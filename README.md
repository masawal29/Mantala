<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kedai Mantala - Sistem Manajemen</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --brand:#3B6D11;--brand-light:#EAF3DE;--brand-mid:#639922;
  --accent:#BA7517;--accent-light:#FAEEDA;
  --bg:#F5F5F0;--surface:#fff;--border:#E0DED6;
  --text:#1a1a1a;--text2:#666;--text3:#999;
  --red:#A32D2D;--red-bg:#FCEBEB;
  --blue:#185FA5;--blue-bg:#E6F1FB;
}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--bg);color:var(--text);font-size:14px}
#app{display:flex;height:100vh;overflow:hidden}

/* SIDEBAR */
.sidebar{width:210px;background:var(--surface);border-right:1px solid var(--border);display:flex;flex-direction:column;flex-shrink:0}
.logo{padding:1rem;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px}
.logo-icon{font-size:24px}
.logo-text .name{font-size:15px;font-weight:600;color:var(--brand)}
.logo-text .sub{font-size:11px;color:var(--text2)}
.nav{flex:1;padding:0.5rem 0;overflow-y:auto}
.nav-sec{font-size:10px;font-weight:600;color:var(--text3);padding:0.75rem 1rem 0.25rem;text-transform:uppercase;letter-spacing:0.05em}
.nav-item{display:flex;align-items:center;gap:10px;padding:0.5rem 1rem;cursor:pointer;color:var(--text2);border-left:3px solid transparent;transition:all 0.15s;font-size:13px}
.nav-item:hover{background:#f5f5f0;color:var(--text)}
.nav-item.active{background:var(--brand-light);color:var(--brand);border-left-color:var(--brand);font-weight:500}
.nav-icon{font-size:16px;width:20px;text-align:center}
.user-area{padding:0.75rem 1rem;border-top:1px solid var(--border)}
.user-role{font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:0.05em}
.user-name{font-size:13px;font-weight:500;margin-top:2px}
.logout-btn{font-size:12px;color:var(--red);cursor:pointer;margin-top:4px;display:inline-block}
.logout-btn:hover{text-decoration:underline}

/* MAIN */
.main{flex:1;overflow:hidden;display:flex;flex-direction:column}
.topbar{background:var(--surface);border-bottom:1px solid var(--border);padding:0.75rem 1.5rem;display:flex;align-items:center;justify-content:space-between;flex-shrink:0}
.page-title{font-size:16px;font-weight:600}
.topbar-right{font-size:12px;color:var(--text2)}
.content{flex:1;overflow-y:auto;padding:1.5rem}
.page{display:none}
.page.active{display:block}

/* LOGIN */
#login-screen{position:fixed;inset:0;background:var(--bg);display:flex;align-items:center;justify-content:center;z-index:1000}
.login-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:2rem;width:340px;box-shadow:0 4px 20px rgba(0,0,0,0.08)}
.login-logo{text-align:center;margin-bottom:1.5rem}
.login-logo .icon{font-size:36px;display:block;margin-bottom:8px}
.login-logo .name{font-size:20px;font-weight:700;color:var(--brand)}
.login-logo .sub{font-size:12px;color:var(--text2)}
.role-tabs{display:flex;gap:8px;margin-bottom:1rem;background:var(--bg);border-radius:8px;padding:4px}
.role-tab{flex:1;padding:0.4rem;border:none;border-radius:6px;background:transparent;font-size:13px;cursor:pointer;color:var(--text2);font-family:inherit}
.role-tab.active{background:var(--surface);color:var(--brand);font-weight:600;box-shadow:0 1px 4px rgba(0,0,0,0.1)}
.form-group{margin-bottom:1rem}
.form-label{display:block;font-size:12px;color:var(--text2);margin-bottom:4px;font-weight:500}
.form-input{width:100%;padding:0.55rem 0.75rem;border:1px solid var(--border);border-radius:8px;font-size:14px;background:var(--surface);color:var(--text);font-family:inherit}
.form-input:focus{outline:2px solid var(--brand);border-color:transparent}
.btn-primary{width:100%;padding:0.65rem;background:var(--brand);color:#fff;border:none;border-radius:8px;font-size:14px;font-weight:600;cursor:pointer;font-family:inherit}
.btn-primary:hover{background:#27500A}
.login-hint{font-size:11px;color:var(--text3);text-align:center;margin-top:1rem;line-height:1.6}

/* BUTTONS */
.btn{padding:0.4rem 0.9rem;border:1px solid var(--border);border-radius:7px;background:var(--surface);font-size:12px;cursor:pointer;font-family:inherit;color:var(--text);font-weight:500}
.btn:hover{background:var(--bg)}
.btn-green{background:var(--brand);color:#fff;border-color:var(--brand)}
.btn-green:hover{background:#27500A}
.btn-red{background:var(--red-bg);color:var(--red);border-color:var(--red)}
.btn-sm{padding:0.25rem 0.65rem;font-size:11px}

/* CARDS & METRICS */
.metric-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-bottom:1.5rem}
.metric-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1rem}
.metric-label{font-size:11px;color:var(--text2);margin-bottom:4px;font-weight:500}
.metric-value{font-size:22px;font-weight:700;color:var(--text)}
.metric-sub{font-size:11px;margin-top:3px}
.metric-up{color:var(--brand)}
.card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.25rem;margin-bottom:1rem}
.card-title{font-size:13px;font-weight:600;margin-bottom:0.75rem}

/* FILTER BAR */
.filter-bar{display:flex;gap:8px;margin-bottom:1.25rem;align-items:center}
.filter-btn{padding:0.35rem 0.9rem;border:1px solid var(--border);border-radius:20px;font-size:12px;cursor:pointer;background:var(--surface);color:var(--text2);font-family:inherit}
.filter-btn.active{background:var(--brand);color:#fff;border-color:var(--brand);font-weight:500}

/* DASHBOARD CHARTS */
.dash-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.bar-row{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.bar-label{font-size:12px;color:var(--text2);width:90px;flex-shrink:0}
.bar-track{flex:1;height:8px;background:var(--bg);border-radius:4px;overflow:hidden}
.bar-fill{height:100%;border-radius:4px;background:var(--brand)}
.bar-val{font-size:12px;font-weight:500;width:55px;text-align:right;flex-shrink:0;color:var(--text)}
.platform-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
.badge{font-size:11px;padding:2px 10px;border-radius:20px;font-weight:500}
.badge-publik{background:#EAF3DE;color:#3B6D11}
.badge-online{background:#E6F1FB;color:#185FA5}
.badge-member{background:#FAEEDA;color:#BA7517}
.omzet-row{display:flex;justify-content:space-between;padding:7px 0;border-bottom:1px solid var(--border);font-size:13px}
.omzet-row:last-child{border-bottom:none;font-weight:600}

/* POS KASIR */
.pos-layout{display:grid;grid-template-columns:1fr 310px;gap:1rem;height:calc(100vh - 110px)}
.menu-panel{overflow-y:auto}
.menu-cats{display:flex;gap:8px;margin-bottom:1rem;flex-wrap:wrap}
.cat-btn{padding:0.35rem 0.9rem;border:1px solid var(--border);border-radius:20px;font-size:12px;cursor:pointer;background:var(--surface);color:var(--text2);font-family:inherit;font-weight:500}
.cat-btn.active{background:var(--brand);color:#fff;border-color:var(--brand)}
.menu-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:10px}
.menu-item{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:0.85rem;cursor:pointer;transition:all 0.15s}
.menu-item:hover{border-color:var(--brand);background:var(--brand-light);transform:translateY(-1px)}
.menu-emoji{font-size:28px;display:block;margin-bottom:6px}
.menu-name{font-size:13px;font-weight:600;margin-bottom:3px}
.menu-price{font-size:13px;color:var(--brand);font-weight:600}
.menu-hpp{font-size:10px;color:var(--text3);margin-top:2px}

/* ORDER PANEL */
.order-panel{background:var(--surface);border:1px solid var(--border);border-radius:10px;display:flex;flex-direction:column;overflow:hidden}
.order-header{padding:0.85rem 1rem;border-bottom:1px solid var(--border)}
.order-header-title{font-size:14px;font-weight:600;margin-bottom:8px}
.cust-type{display:flex;gap:6px}
.cust-btn{flex:1;padding:5px;border:1px solid var(--border);border-radius:7px;font-size:11px;cursor:pointer;text-align:center;background:var(--bg);color:var(--text2);font-family:inherit;font-weight:500}
.cust-btn.active{background:var(--brand);border-color:var(--brand);color:#fff}
.order-items{flex:1;overflow-y:auto;padding:0.85rem 1rem}
.order-item{display:flex;align-items:center;gap:8px;padding:7px 0;border-bottom:1px solid var(--border)}
.order-item:last-child{border-bottom:none}
.oi-name{flex:1;font-size:12px;font-weight:500}
.qty-btn{width:24px;height:24px;border:1px solid var(--border);border-radius:5px;background:var(--bg);cursor:pointer;font-size:16px;display:flex;align-items:center;justify-content:center;line-height:1;color:var(--text)}
.qty-btn:hover{background:var(--brand-light)}
.oi-qty-num{font-size:13px;min-width:22px;text-align:center;font-weight:600}
.oi-price{font-size:12px;font-weight:600;width:65px;text-align:right;color:var(--text)}
.empty-order{text-align:center;padding:2rem;color:var(--text3);font-size:13px}
.order-footer{padding:0.85rem 1rem;border-top:1px solid var(--border);background:var(--bg);border-radius:0 0 10px 10px}
.total-row{display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px}
.total-row.grand{font-weight:700;font-size:15px;padding-top:7px;border-top:1px solid var(--border);margin-top:5px;color:var(--brand)}
.pay-btns{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin:0.75rem 0 0.5rem}
.pay-btn{padding:0.5rem;border:1px solid var(--border);border-radius:7px;cursor:pointer;font-size:12px;font-weight:600;text-align:center;background:var(--surface);color:var(--text2);font-family:inherit}
.pay-btn.active{background:var(--brand-light);border-color:var(--brand);color:var(--brand)}
.print-row{display:flex;gap:6px;margin-bottom:0.75rem;align-items:center}
.print-label{font-size:11px;color:var(--text2)}
.print-check{padding:3px 10px;border:1px solid var(--border);border-radius:20px;font-size:11px;cursor:pointer;background:var(--surface);color:var(--text2);font-family:inherit;font-weight:500}
.print-check.active{background:var(--brand-light);border-color:var(--brand);color:var(--brand)}
.btn-checkout{width:100%;padding:0.65rem;background:var(--brand);color:#fff;border:none;border-radius:8px;font-size:14px;font-weight:700;cursor:pointer;font-family:inherit}
.btn-checkout:hover{background:#27500A}

/* TABLE */
.table-wrap{background:var(--surface);border:1px solid var(--border);border-radius:10px;overflow:hidden}
.tbl{width:100%;border-collapse:collapse;font-size:13px}
.tbl th{padding:0.65rem 1rem;text-align:left;font-size:11px;font-weight:600;color:var(--text2);border-bottom:1px solid var(--border);background:var(--bg);text-transform:uppercase;letter-spacing:0.03em}
.tbl td{padding:0.65rem 1rem;border-bottom:1px solid var(--border)}
.tbl tr:last-child td{border-bottom:none}
.tbl tr:hover td{background:#fafaf7}
.badge-low{background:#FCEBEB;color:#A32D2D;font-size:10px;padding:2px 8px;border-radius:20px;font-weight:600}
.badge-ok{background:#EAF3DE;color:#3B6D11;font-size:10px;padding:2px 8px;border-radius:20px;font-weight:600}
.stock-actions{display:flex;gap:8px;margin-bottom:1rem;align-items:center}
.stock-search{flex:1;padding:0.45rem 0.75rem;border:1px solid var(--border);border-radius:8px;font-size:13px;background:var(--surface);color:var(--text);font-family:inherit}
.stock-search:focus{outline:2px solid var(--brand);border-color:transparent}

/* ABSENSI */
.absen-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1rem}
.clock-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.25rem;text-align:center}
.clock-name{font-size:14px;font-weight:700;margin-bottom:3px}
.clock-role{font-size:12px;color:var(--text2);margin-bottom:0.75rem}
.btn-clock-in{padding:0.5rem 1.5rem;background:var(--brand);color:#fff;border:none;border-radius:8px;font-size:13px;cursor:pointer;font-weight:600;font-family:inherit}
.btn-clock-out{padding:0.5rem 1.5rem;background:var(--red);color:#fff;border:none;border-radius:8px;font-size:13px;cursor:pointer;font-weight:600;font-family:inherit}
.clock-info{font-size:11px;color:var(--brand);margin-top:6px}
.salary-row{display:flex;justify-content:space-between;align-items:center;padding:9px 0;border-bottom:1px solid var(--border);font-size:13px}
.salary-row:last-child{border-bottom:none}

/* HPP RESEP */
.recipe-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem}
.recipe-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.25rem}
.recipe-name{font-size:15px;font-weight:700;margin-bottom:3px}
.recipe-price{font-size:12px;color:var(--text2);margin-bottom:0.75rem}
.ing-row{display:flex;justify-content:space-between;padding:4px 0;font-size:12px;border-bottom:1px solid var(--border)}
.ing-row:last-of-type{border-bottom:none}
.hpp-summary{display:flex;gap:1rem;margin-top:0.75rem;padding-top:0.75rem;border-top:2px solid var(--border)}
.hpp-item{flex:1;text-align:center}
.hpp-label{font-size:10px;color:var(--text2);font-weight:600;text-transform:uppercase;letter-spacing:0.03em}
.hpp-val{font-size:15px;font-weight:700;margin-top:2px}
.hpp-profit{color:var(--brand)}
.hpp-cost{color:var(--red)}

/* PENGATURAN */
.settings-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem}
.setting-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.25rem}
.setting-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:0.75rem}
.setting-name{font-size:14px;font-weight:700}
.edit-field{margin-bottom:8px}
.edit-field label{font-size:11px;color:var(--text2);display:block;margin-bottom:3px;font-weight:500}
.edit-field input,.edit-field select{width:100%;padding:0.4rem 0.6rem;font-size:13px;border:1px solid var(--border);border-radius:6px;background:var(--surface);color:var(--text);font-family:inherit}

/* PENGELUARAN */
.expense-form{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1.25rem;margin-bottom:1rem}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-bottom:0.75rem}
.fi label{font-size:11px;color:var(--text2);display:block;margin-bottom:3px;font-weight:500}
.fi input,.fi select{width:100%;padding:0.45rem 0.65rem;font-size:13px;border:1px solid var(--border);border-radius:7px;background:var(--surface);color:var(--text);font-family:inherit}

/* MODAL */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.4);z-index:500;display:none;align-items:center;justify-content:center}
.modal-overlay.open{display:flex}
.modal-box{background:var(--surface);border-radius:12px;padding:1.5rem;width:400px;max-height:85vh;overflow-y:auto;box-shadow:0 8px 40px rgba(0,0,0,0.15)}
.modal-title{font-size:16px;font-weight:700;margin-bottom:1.25rem;padding-bottom:0.75rem;border-bottom:1px solid var(--border)}
.modal-actions{display:flex;gap:8px;margin-top:1.25rem;padding-top:0.75rem;border-top:1px solid var(--border)}
.btn-cancel{flex:1;padding:0.55rem;border:1px solid var(--border);border-radius:8px;background:var(--bg);cursor:pointer;font-size:13px;font-family:inherit;font-weight:500}
.btn-save{flex:1;padding:0.55rem;background:var(--brand);color:#fff;border:none;border-radius:8px;cursor:pointer;font-size:13px;font-family:inherit;font-weight:600}

/* RECEIPT */
.receipt-box{font-family:'Courier New',monospace;font-size:12px;background:var(--bg);padding:1rem;border-radius:8px;white-space:pre;line-height:1.7;max-height:380px;overflow-y:auto;border:1px solid var(--border)}
.receipt-tabs{display:flex;gap:6px;margin-bottom:0.75rem}
.receipt-tab{padding:4px 12px;border:1px solid var(--border);border-radius:20px;font-size:11px;cursor:pointer;background:var(--surface);color:var(--text2);font-family:inherit;font-weight:500}
.receipt-tab.active{background:var(--brand-light);border-color:var(--brand);color:var(--brand)}

/* TOAST */
#toast{position:fixed;bottom:1.5rem;right:1.5rem;background:#1a1a1a;color:#fff;padding:0.65rem 1.25rem;border-radius:8px;font-size:13px;display:none;z-index:1000;animation:fadein 0.2s}
@keyframes fadein{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
</style>
</head>
<body>

<!-- LOGIN -->
<div id="login-screen">
  <div class="login-card">
    <div class="login-logo">
      <span class="icon">☕</span>
      <div class="name">Kedai Mantala</div>
      <div class="sub">Sistem Manajemen Kedai</div>
    </div>
    <div class="role-tabs">
      <button class="role-tab active" onclick="selectRole('admin',this)">👤 Admin</button>
      <button class="role-tab" onclick="selectRole('kasir',this)">🧾 Kasir</button>
    </div>
    <div class="form-group">
      <label class="form-label">Username</label>
      <input class="form-input" id="login-user" type="text" value="admin">
    </div>
    <div class="form-group">
      <label class="form-label">Password</label>
      <input class="form-input" id="login-pass" type="password" value="1234" onkeydown="if(event.key==='Enter')doLogin()">
    </div>
    <button class="btn-primary" onclick="doLogin()">Masuk →</button>
    <div class="login-hint">Admin: admin / 1234<br>Kasir: kasir / 1234</div>
  </div>
</div>

<!-- APP -->
<div id="app" style="display:none">
  <div class="sidebar">
    <div class="logo">
      <div class="logo-icon">☕</div>
      <div class="logo-text">
        <div class="name">Kedai Mantala</div>
        <div class="sub" id="role-badge">Admin</div>
      </div>
    </div>
    <div class="nav" id="sidebar-nav">
      <div class="nav-sec">Utama</div>
      <div class="nav-item active" onclick="gotoPage('dashboard')" id="nav-dashboard"><span class="nav-icon">📊</span> Dashboard</div>
      <div class="nav-item" onclick="gotoPage('kasir')" id="nav-kasir"><span class="nav-icon">🧾</span> Kasir</div>
      <div class="nav-sec admin-only">Manajemen</div>
      <div class="nav-item admin-only" onclick="gotoPage('stok')" id="nav-stok"><span class="nav-icon">📦</span> Stok Gudang</div>
      <div class="nav-item admin-only" onclick="gotoPage('pengeluaran')" id="nav-pengeluaran"><span class="nav-icon">💸</span> Pengeluaran</div>
      <div class="nav-item admin-only" onclick="gotoPage('absen')" id="nav-absen"><span class="nav-icon">📅</span> Absensi</div>
      <div class="nav-item admin-only" onclick="gotoPage('resep')" id="nav-resep"><span class="nav-icon">📋</span> HPP & Resep</div>
      <div class="nav-item admin-only" onclick="gotoPage('pengaturan')" id="nav-pengaturan"><span class="nav-icon">⚙️</span> Pengaturan Menu</div>
    </div>
    <div class="user-area">
      <div class="user-role" id="user-role-lbl">Admin</div>
      <div class="user-name" id="user-name-lbl">admin</div>
      <span class="logout-btn" onclick="doLogout()">Keluar</span>
    </div>
  </div>

  <div class="main">
    <div class="topbar">
      <div class="page-title" id="topbar-title">Dashboard</div>
      <div class="topbar-right" id="topbar-time"></div>
    </div>
    <div class="content">

      <!-- DASHBOARD -->
      <div class="page active" id="page-dashboard">
        <div class="filter-bar">
          <span style="font-size:12px;color:var(--text2);font-weight:500">Periode:</span>
          <button class="filter-btn active" onclick="setFilter('today',this)">Hari Ini</button>
          <button class="filter-btn" onclick="setFilter('month',this)">Bulan Ini</button>
          <button class="filter-btn" onclick="setFilter('all',this)">Semua Waktu</button>
        </div>
        <div class="metric-grid">
          <div class="metric-card"><div class="metric-label">💰 Pendapatan</div><div class="metric-value" id="m-pendapatan">Rp 847.000</div><div class="metric-sub metric-up">↑ +12% vs kemarin</div></div>
          <div class="metric-card"><div class="metric-label">📈 Laba Bersih</div><div class="metric-value" id="m-profit">Rp 312.000</div><div class="metric-sub metric-up">margin 36,8%</div></div>
          <div class="metric-card"><div class="metric-label">🧮 HPP Total</div><div class="metric-value" id="m-hpp">Rp 412.000</div><div class="metric-sub" style="color:var(--text3)">dari resep bahan</div></div>
          <div class="metric-card"><div class="metric-label">💸 Pengeluaran</div><div class="metric-value" id="m-keluar">Rp 123.000</div><div class="metric-sub" style="color:var(--text3)">operasional</div></div>
        </div>
        <div class="dash-grid">
          <div class="card">
            <div class="card-title">🏆 Produk Terlaris</div>
            <div id="top-products">
              <div class="bar-row"><span class="bar-label">Kopi Susu</span><div class="bar-track"><div class="bar-fill" style="width:85%"></div></div><span class="bar-val">42 cup</span></div>
              <div class="bar-row"><span class="bar-label">Matcha Latte</span><div class="bar-track"><div class="bar-fill" style="width:60%"></div></div><span class="bar-val">30 cup</span></div>
              <div class="bar-row"><span class="bar-label">Es Teh Manis</span><div class="bar-track"><div class="bar-fill" style="width:48%"></div></div><span class="bar-val">24 cup</span></div>
              <div class="bar-row"><span class="bar-label">Americano</span><div class="bar-track"><div class="bar-fill" style="width:36%"></div></div><span class="bar-val">18 cup</span></div>
            </div>
          </div>
          <div class="card">
            <div class="card-title">📱 Platform Terlaris</div>
            <div style="margin-bottom:1rem">
              <div class="platform-row"><span style="font-size:13px;font-weight:500">Publik</span><div style="display:flex;align-items:center;gap:8px"><div style="width:90px;height:8px;background:var(--bg);border-radius:4px;overflow:hidden"><div style="width:55%;height:100%;background:#639922;border-radius:4px"></div></div><span class="badge badge-publik">55%</span></div></div>
              <div class="platform-row"><span style="font-size:13px;font-weight:500">Online</span><div style="display:flex;align-items:center;gap:8px"><div style="width:90px;height:8px;background:var(--bg);border-radius:4px;overflow:hidden"><div style="width:28%;height:100%;background:#185FA5;border-radius:4px"></div></div><span class="badge badge-online">28%</span></div></div>
              <div class="platform-row"><span style="font-size:13px;font-weight:500">Member</span><div style="display:flex;align-items:center;gap:8px"><div style="width:90px;height:8px;background:var(--bg);border-radius:4px;overflow:hidden"><div style="width:17%;height:100%;background:#BA7517;border-radius:4px"></div></div><span class="badge badge-member">17%</span></div></div>
            </div>
            <div class="card-title">📑 Rincian Keuangan</div>
            <div class="omzet-row"><span>Omzet Kotor</span><span>Rp 847.000</span></div>
            <div class="omzet-row"><span>HPP</span><span style="color:var(--red)">- Rp 412.000</span></div>
            <div class="omzet-row"><span>Laba Kotor</span><span>Rp 435.000</span></div>
            <div class="omzet-row"><span>Pengeluaran</span><span style="color:var(--red)">- Rp 123.000</span></div>
            <div class="omzet-row"><span>Laba Bersih</span><span style="color:var(--brand)">Rp 312.000</span></div>
          </div>
        </div>
      </div>

      <!-- KASIR -->
      <div class="page" id="page-kasir">
        <div class="pos-layout">
          <div class="menu-panel">
            <div class="menu-cats">
              <button class="cat-btn active" onclick="filterMenu('semua',this)">Semua</button>
              <button class="cat-btn" onclick="filterMenu('kopi',this)">☕ Kopi</button>
              <button class="cat-btn" onclick="filterMenu('non-kopi',this)">🍵 Non-Kopi</button>
              <button class="cat-btn" onclick="filterMenu('makanan',this)">🍞 Makanan</button>
            </div>
            <div class="menu-grid" id="menu-grid"></div>
          </div>
          <div class="order-panel">
            <div class="order-header">
              <div class="order-header-title">🧾 Pesanan</div>
              <div class="cust-type">
                <button class="cust-btn active" onclick="setCust('Publik',this)">Publik</button>
                <button class="cust-btn" onclick="setCust('Member',this)">Member</button>
                <button class="cust-btn" onclick="setCust('Online',this)">Online</button>
              </div>
            </div>
            <div class="order-items" id="order-items"><div class="empty-order">☕<br><br>Pilih menu untuk mulai</div></div>
            <div class="order-footer">
              <div class="total-row"><span>Subtotal</span><span id="sub-total">Rp 0</span></div>
              <div class="total-row"><span>Diskon Member (10%)</span><span id="disc-val">-</span></div>
              <div class="total-row grand"><span>TOTAL</span><span id="grand-total">Rp 0</span></div>
              <div class="pay-btns">
                <button class="pay-btn active" onclick="setPayment('Tunai',this)">💵 Tunai</button>
                <button class="pay-btn" onclick="setPayment('QRIS',this)">📱 QRIS</button>
              </div>
              <div class="print-row">
                <span class="print-label">Cetak untuk:</span>
                <button class="print-check active" onclick="togglePrint('pelanggan',this)">Pelanggan</button>
                <button class="print-check" onclick="togglePrint('barista',this)">Barista</button>
              </div>
              <button class="btn-checkout" onclick="checkout()">Bayar Sekarang →</button>
            </div>
          </div>
        </div>
      </div>

      <!-- STOK -->
      <div class="page" id="page-stok">
        <div class="stock-actions">
          <input class="stock-search" type="text" placeholder="🔍 Cari bahan..." oninput="filterStock(this.value)" id="stock-search">
          <button class="btn btn-green" onclick="openModal('modal-stok-in')">+ Barang Masuk</button>
          <button class="btn" onclick="openModal('modal-stok-out')">- Barang Keluar</button>
          <button class="btn" onclick="openModal('modal-stok-add')">+ Tambah Bahan</button>
        </div>
        <div class="table-wrap">
          <table class="tbl">
            <thead><tr><th>Nama Bahan</th><th>Kategori</th><th>Stok</th><th>Satuan</th><th>Harga/Satuan</th><th>Min. Stok</th><th>Status</th><th>Aksi</th></tr></thead>
            <tbody id="stok-body"></tbody>
          </table>
        </div>
      </div>

      <!-- PENGELUARAN -->
      <div class="page" id="page-pengeluaran">
        <div class="expense-form">
          <div style="font-size:14px;font-weight:700;margin-bottom:1rem">+ Catat Pengeluaran Baru</div>
          <div class="form-row">
            <div class="fi"><label>Keterangan</label><input type="text" id="exp-desc" placeholder="mis. Beli gula pasir"></div>
            <div class="fi"><label>Kategori</label><select id="exp-cat"><option>Bahan Baku</option><option>Operasional</option><option>Gaji</option><option>Lain-lain</option></select></div>
          </div>
          <div class="form-row">
            <div class="fi"><label>Jumlah (Rp)</label><input type="number" id="exp-amount" placeholder="0"></div>
            <div class="fi"><label>Tanggal</label><input type="date" id="exp-date"></div>
          </div>
          <button class="btn btn-green" onclick="addExpense()">Simpan Pengeluaran</button>
        </div>
        <div class="table-wrap">
          <table class="tbl">
            <thead><tr><th>Tanggal</th><th>Keterangan</th><th>Kategori</th><th>Jumlah</th></tr></thead>
            <tbody id="expense-body"></tbody>
          </table>
        </div>
      </div>

      <!-- ABSENSI -->
      <div class="page" id="page-absen">
        <div class="absen-grid" id="absen-cards"></div>
        <div class="card">
          <div class="card-title">💰 Rekap Gaji Bulan Ini</div>
          <div id="salary-summary"></div>
        </div>
        <div class="card" style="padding:0">
          <div style="padding:1rem 1.25rem;border-bottom:1px solid var(--border)"><div class="card-title" style="margin:0">📋 Log Absensi</div></div>
          <table class="tbl"><thead><tr><th>Karyawan</th><th>Tanggal</th><th>Clock In</th><th>Clock Out</th><th>Durasi</th></tr></thead><tbody id="absen-log"></tbody></table>
        </div>
      </div>

      <!-- HPP & RESEP -->
      <div class="page" id="page-resep">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem">
          <div style="font-size:13px;color:var(--text2)">HPP dihitung otomatis dari harga bahan di Stok Gudang</div>
          <button class="btn btn-green" onclick="openModal('modal-resep-add')">+ Tambah Resep</button>
        </div>
        <div class="recipe-grid" id="recipe-grid"></div>
      </div>

      <!-- PENGATURAN MENU -->
      <div class="page" id="page-pengaturan">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem">
          <div style="font-size:13px;color:var(--text2)">Kelola menu, harga jual, kategori, dan ikon</div>
          <button class="btn btn-green" onclick="openAddMenu()">+ Tambah Menu</button>
        </div>
        <div class="settings-grid" id="settings-grid"></div>
      </div>

    </div>
  </div>
</div>

<!-- MODALS -->
<div class="modal-overlay" id="modal-stok-in">
  <div class="modal-box">
    <div class="modal-title">📥 Barang Masuk</div>
    <div class="form-group"><label class="form-label">Pilih Bahan</label><select class="form-input" id="sin-item"></select></div>
    <div class="form-group"><label class="form-label">Jumlah Masuk</label><input class="form-input" type="number" id="sin-qty" placeholder="0"></div>
    <div class="form-group"><label class="form-label">Update Harga/Satuan (Rp) — opsional</label><input class="form-input" type="number" id="sin-price" placeholder="Kosongkan jika tidak berubah"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-stok-in')">Batal</button><button class="btn-save" onclick="stockIn()">Simpan</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-stok-out">
  <div class="modal-box">
    <div class="modal-title">📤 Barang Keluar (Manual)</div>
    <div class="form-group"><label class="form-label">Pilih Bahan</label><select class="form-input" id="sout-item"></select></div>
    <div class="form-group"><label class="form-label">Jumlah Keluar</label><input class="form-input" type="number" id="sout-qty" placeholder="0"></div>
    <div class="form-group"><label class="form-label">Keterangan</label><input class="form-input" type="text" id="sout-note" placeholder="mis. rusak, hilang, terpakai manual"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-stok-out')">Batal</button><button class="btn-save" onclick="stockOut()">Simpan</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-stok-add">
  <div class="modal-box">
    <div class="modal-title">➕ Tambah Bahan Baru</div>
    <div class="form-group"><label class="form-label">Nama Bahan</label><input class="form-input" type="text" id="sa-name" placeholder="mis. Susu UHT"></div>
    <div class="form-group"><label class="form-label">Kategori</label><select class="form-input" id="sa-cat"><option>Bahan Baku</option><option>Packaging</option><option>Alat</option></select></div>
    <div class="form-group"><label class="form-label">Satuan</label><input class="form-input" type="text" id="sa-unit" placeholder="ml / gr / pcs / liter"></div>
    <div class="form-group"><label class="form-label">Stok Awal</label><input class="form-input" type="number" id="sa-stock" placeholder="0"></div>
    <div class="form-group"><label class="form-label">Stok Minimum (peringatan)</label><input class="form-input" type="number" id="sa-min" placeholder="10"></div>
    <div class="form-group"><label class="form-label">Harga / Satuan (Rp)</label><input class="form-input" type="number" id="sa-price" placeholder="0"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-stok-add')">Batal</button><button class="btn-save" onclick="addStock()">Simpan</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-stok-edit">
  <div class="modal-box">
    <div class="modal-title">✏️ Kelola Bahan</div>
    <input type="hidden" id="se-idx">
    <div class="form-group"><label class="form-label">Nama Bahan</label><input class="form-input" type="text" id="se-name"></div>
    <div class="form-group"><label class="form-label">Harga / Satuan (Rp)</label><input class="form-input" type="number" id="se-price"></div>
    <div class="form-group"><label class="form-label">Stok Minimum</label><input class="form-input" type="number" id="se-min"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-stok-edit')">Batal</button><button class="btn-save" onclick="saveStockEdit()">Simpan</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-menu-add">
  <div class="modal-box">
    <div class="modal-title" id="modal-menu-title">➕ Tambah Menu Baru</div>
    <input type="hidden" id="ma-idx" value="">
    <div class="form-group"><label class="form-label">Nama Menu</label><input class="form-input" type="text" id="ma-name" placeholder="mis. Es Kopi Susu"></div>
    <div class="form-group"><label class="form-label">Kategori</label><select class="form-input" id="ma-cat"><option value="kopi">Kopi</option><option value="non-kopi">Non-Kopi</option><option value="makanan">Makanan</option></select></div>
    <div class="form-group"><label class="form-label">Harga Jual (Rp)</label><input class="form-input" type="number" id="ma-price" placeholder="0"></div>
    <div class="form-group"><label class="form-label">Emoji / Ikon</label><input class="form-input" type="text" id="ma-emoji" placeholder="☕"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-menu-add')">Batal</button><button class="btn-save" onclick="saveMenu()">Simpan</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-resep-add">
  <div class="modal-box">
    <div class="modal-title">📋 Tambah / Edit Resep</div>
    <div class="form-group"><label class="form-label">Pilih Menu</label><select class="form-input" id="ra-menu"></select></div>
    <div id="ra-bahan-list"></div>
    <button class="btn" style="margin-bottom:0.75rem" onclick="addBahanField()">+ Tambah Bahan</button>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-resep-add')">Batal</button><button class="btn-save" onclick="saveResep()">Simpan Resep</button></div>
  </div>
</div>
<div class="modal-overlay" id="modal-receipt">
  <div class="modal-box" style="width:440px">
    <div class="modal-title">🖨️ Struk Transaksi</div>
    <div class="receipt-tabs">
      <button class="receipt-tab active" id="rc-pel" onclick="toggleRcTarget('pelanggan',this)">Struk Pelanggan</button>
      <button class="receipt-tab" id="rc-bar" onclick="toggleRcTarget('barista',this)">Tiket Barista</button>
    </div>
    <div class="receipt-box" id="receipt-content"></div>
    <div class="modal-actions"><button class="btn-cancel" onclick="closeModal('modal-receipt')">Tutup</button><button class="btn-save" onclick="printReceipt()">🖨️ Cetak</button></div>
  </div>
</div>

<div id="toast"></div>

<script>
let currentRole='admin';
let currentCust='Publik';
let currentPayment='Tunai';
let printTargets=['pelanggan'];
let rcTargets=['pelanggan'];
let orderItems=[];
let currentMenuFilter='semua';
let bahanFieldCount=0;

const menus=[
  {id:1,name:'Kopi Susu',cat:'kopi',price:22000,emoji:'☕'},
  {id:2,name:'Americano',cat:'kopi',price:18000,emoji:'🖤'},
  {id:3,name:'Matcha Latte',cat:'non-kopi',price:25000,emoji:'🍵'},
  {id:4,name:'Es Teh Manis',cat:'non-kopi',price:8000,emoji:'🍹'},
  {id:5,name:'Coklat Panas',cat:'non-kopi',price:20000,emoji:'🍫'},
  {id:6,name:'Roti Bakar',cat:'makanan',price:15000,emoji:'🍞'},
  {id:7,name:'Kentang Goreng',cat:'makanan',price:18000,emoji:'🍟'},
  {id:8,name:'Pisang Goreng',cat:'makanan',price:12000,emoji:'🍌'},
];

const stocks=[
  {name:'Susu UHT',cat:'Bahan Baku',stock:5000,unit:'ml',price:15,minStock:500},
  {name:'Kopi Arabika',cat:'Bahan Baku',stock:800,unit:'gr',price:120,minStock:200},
  {name:'Gula Pasir',cat:'Bahan Baku',stock:2000,unit:'gr',price:12,minStock:500},
  {name:'Matcha Powder',cat:'Bahan Baku',stock:150,unit:'gr',price:200,minStock:50},
  {name:'Es Batu',cat:'Bahan Baku',stock:10000,unit:'gr',price:2,minStock:2000},
  {name:'Coklat Bubuk',cat:'Bahan Baku',stock:80,unit:'gr',price:80,minStock:100},
  {name:'Cup 16oz',cat:'Packaging',stock:50,unit:'pcs',price:800,minStock:100},
];

const karyawan=[
  {name:'Budi',role:'Barista',gajiPerJam:8000,clockedIn:false,clockIn:null,clockInTime:null,totalJam:0,logs:[]},
  {name:'Sari',role:'Kasir',gajiPerJam:8000,clockedIn:false,clockIn:null,clockInTime:null,totalJam:0,logs:[]},
  {name:'Andi',role:'Barista',gajiPerJam:7500,clockedIn:false,clockIn:null,clockInTime:null,totalJam:0,logs:[]},
];

const reseps=[
  {menuId:1,bahan:[{stockIdx:0,qty:200},{stockIdx:1,qty:18},{stockIdx:2,qty:10}]},
  {menuId:2,bahan:[{stockIdx:1,qty:18},{stockIdx:4,qty:100}]},
  {menuId:3,bahan:[{stockIdx:3,qty:15},{stockIdx:0,qty:200},{stockIdx:2,qty:15}]},
  {menuId:4,bahan:[{stockIdx:2,qty:20},{stockIdx:4,qty:150}]},
];

const expenses=[
  {date:'2026-04-27',desc:'Beli Susu UHT',cat:'Bahan Baku',amount:120000},
  {date:'2026-04-26',desc:'Gas LPG',cat:'Operasional',amount:25000},
  {date:'2026-04-25',desc:'Sabun cuci',cat:'Operasional',amount:15000},
];

const absenLogs=[];

function fmt(n){return'Rp '+Math.round(n).toLocaleString('id-ID')}
function toast(msg){const t=document.getElementById('toast');t.textContent=msg;t.style.display='block';setTimeout(()=>t.style.display='none',2500)}

function selectRole(r,el){
  currentRole=r;
  document.querySelectorAll('.role-tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('login-user').value=r;
}
function doLogin(){
  const u=document.getElementById('login-user').value.trim();
  const p=document.getElementById('login-pass').value;
  if(!((u==='admin'&&p==='1234')||(u==='kasir'&&p==='1234'))){alert('Username atau password salah!');return;}
  currentRole=u==='admin'?'admin':'kasir';
  document.getElementById('login-screen').style.display='none';
  document.getElementById('app').style.display='flex';
  document.getElementById('role-badge').textContent=currentRole==='admin'?'👤 Admin':'🧾 Kasir';
  document.getElementById('user-role-lbl').textContent=currentRole==='admin'?'Admin':'Kasir';
  document.getElementById('user-name-lbl').textContent=u;
  if(currentRole==='kasir'){
    document.querySelectorAll('.admin-only').forEach(el=>el.style.display='none');
    document.getElementById('nav-dashboard').style.display='none';
    gotoPage('kasir');
  } else {
    renderStok();renderResep();renderSettings();renderAbsen();renderExpenses();
    gotoPage('dashboard');
  }
  renderMenuGrid();
  updateTime();
  setInterval(updateTime,1000);
  document.getElementById('exp-date').value=new Date().toISOString().split('T')[0];
}
function doLogout(){
  document.getElementById('login-screen').style.display='flex';
  document.getElementById('app').style.display='none';
  orderItems=[];
  document.querySelectorAll('.admin-only').forEach(el=>el.style.display='');
  document.getElementById('nav-dashboard').style.display='';
}
function updateTime(){
  document.getElementById('topbar-time').textContent=new Date().toLocaleString('id-ID',{weekday:'long',day:'numeric',month:'long',hour:'2-digit',minute:'2-digit'});
}
function gotoPage(pg){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-'+pg).classList.add('active');
  const ni=document.getElementById('nav-'+pg);
  if(ni)ni.classList.add('active');
  const titles={dashboard:'📊 Dashboard',kasir:'🧾 Kasir',stok:'📦 Stok Gudang',pengeluaran:'💸 Pengeluaran',absen:'📅 Absensi',resep:'📋 HPP & Resep',pengaturan:'⚙️ Pengaturan Menu'};
  document.getElementById('topbar-title').textContent=titles[pg]||pg;
}
function setFilter(f,el){
  document.querySelectorAll('.filter-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  const d={today:{p:'Rp 847.000',pr:'Rp 312.000',h:'Rp 412.000',k:'Rp 123.000'},month:{p:'Rp 18.200.000',pr:'Rp 7.100.000',h:'Rp 8.800.000',k:'Rp 2.300.000'},all:{p:'Rp 124.000.000',pr:'Rp 48.000.000',h:'Rp 58.000.000',k:'Rp 18.000.000'}};
  document.getElementById('m-pendapatan').textContent=d[f].p;
  document.getElementById('m-profit').textContent=d[f].pr;
  document.getElementById('m-hpp').textContent=d[f].h;
  document.getElementById('m-keluar').textContent=d[f].k;
}

// KASIR
function renderMenuGrid(){
  const grid=document.getElementById('menu-grid');
  const filtered=currentMenuFilter==='semua'?menus:menus.filter(m=>m.cat===currentMenuFilter);
  const r=reseps;
  grid.innerHTML=filtered.map(m=>{
    const res=r.find(rx=>rx.menuId===m.id);
    const hpp=res?res.bahan.reduce((a,b)=>a+(stocks[b.stockIdx]?stocks[b.stockIdx].price*b.qty:0),0):0;
    return`<div class="menu-item" onclick="addToOrder(${m.id})">
      <span class="menu-emoji">${m.emoji}</span>
      <div class="menu-name">${m.name}</div>
      <div class="menu-price">${fmt(m.price)}</div>
      ${hpp>0?`<div class="menu-hpp">HPP: ${fmt(hpp)}</div>`:''}
    </div>`;}).join('');
}
function filterMenu(cat,el){
  currentMenuFilter=cat;
  document.querySelectorAll('.cat-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  renderMenuGrid();
}
function addToOrder(id){
  const menu=menus.find(m=>m.id===id);
  const ex=orderItems.find(o=>o.id===id);
  if(ex)ex.qty++;
  else{
    const res=reseps.find(r=>r.menuId===id);
    const hpp=res?res.bahan.reduce((a,b)=>a+(stocks[b.stockIdx]?stocks[b.stockIdx].price*b.qty:0),0):0;
    orderItems.push({id,name:menu.name,price:menu.price,hpp,qty:1});
  }
  renderOrder();
}
function renderOrder(){
  const container=document.getElementById('order-items');
  if(!orderItems.length){container.innerHTML='<div class="empty-order">☕<br><br>Pilih menu untuk mulai</div>';updateTotals();return;}
  container.innerHTML=orderItems.map((o,i)=>`
    <div class="order-item">
      <div class="oi-name">${o.name}</div>
      <div style="display:flex;align-items:center;gap:4px">
        <button class="qty-btn" onclick="changeQty(${i},-1)">−</button>
        <span class="oi-qty-num">${o.qty}</span>
        <button class="qty-btn" onclick="changeQty(${i},1)">+</button>
      </div>
      <div class="oi-price">${fmt(o.price*o.qty)}</div>
    </div>`).join('');
  updateTotals();
}
function changeQty(i,d){
  orderItems[i].qty+=d;
  if(orderItems[i].qty<=0)orderItems.splice(i,1);
  renderOrder();
}
function updateTotals(){
  const sub=orderItems.reduce((a,o)=>a+o.price*o.qty,0);
  const disc=currentCust==='Member'?Math.round(sub*0.1):0;
  document.getElementById('sub-total').textContent=fmt(sub);
  document.getElementById('disc-val').textContent=disc>0?'- '+fmt(disc):'-';
  document.getElementById('grand-total').textContent=fmt(sub-disc);
}
function setCust(c,el){
  currentCust=c;
  document.querySelectorAll('.cust-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  updateTotals();
}
function setPayment(p,el){
  currentPayment=p;
  document.querySelectorAll('.pay-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
}
function togglePrint(t,el){
  el.classList.toggle('active');
  if(printTargets.includes(t))printTargets=printTargets.filter(x=>x!==t);
  else printTargets.push(t);
}
function toggleRcTarget(t,el){
  el.classList.toggle('active');
  if(rcTargets.includes(t))rcTargets=rcTargets.filter(x=>x!==t);
  else rcTargets.push(t);
  showReceipt();
}
function buildReceiptPelanggan(){
  const sub=orderItems.reduce((a,o)=>a+o.price*o.qty,0);
  const disc=currentCust==='Member'?Math.round(sub*0.1):0;
  const grand=sub-disc;
  const now=new Date().toLocaleString('id-ID');
  const sep='─'.repeat(32);
  return `       ☕ KEDAI MANTALA ☕\n${sep}\n${now}\nPelanggan: ${currentCust} | Bayar: ${currentPayment}\n${sep}\n`+
    orderItems.map(o=>`${o.name}\n  ${o.qty} × ${fmt(o.price).padEnd(14)} ${fmt(o.price*o.qty)}`).join('\n')+
    `\n${sep}\nSubtotal   : ${fmt(sub)}\nDiskon     : ${disc>0?'- '+fmt(disc):'-'}\nTOTAL      : ${fmt(grand)}\n${sep}\n  Terima kasih sudah mampir!\n   Sampai jumpa lagi 😊`;
}
function buildReceiptBarista(){
  const now=new Date().toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'});
  const sep='─'.repeat(32);
  return `[ TIKET BARISTA ] ${now}\n${sep}\nPelanggan: ${currentCust}\n${sep}\n`+
    orderItems.map(o=>`▶ ${o.name.padEnd(20)} ×${o.qty}`).join('\n')+
    `\n${sep}\nPembayaran: ${currentPayment}`;
}
function showReceipt(){
  let content='';
  if(rcTargets.includes('pelanggan'))content+=buildReceiptPelanggan();
  if(rcTargets.includes('barista')){if(content)content+='\n\n\n';content+=buildReceiptBarista();}
  if(!content)content='Pilih tujuan struk terlebih dahulu.';
  document.getElementById('receipt-content').textContent=content;
}
function checkout(){
  if(!orderItems.length){alert('Tambahkan menu terlebih dahulu!');return;}
  deductStock();
  rcTargets=[...printTargets];
  document.getElementById('rc-pel').classList.toggle('active',rcTargets.includes('pelanggan'));
  document.getElementById('rc-bar').classList.toggle('active',rcTargets.includes('barista'));
  showReceipt();
  openModal('modal-receipt');
  toast('✅ Transaksi berhasil!');
}
function deductStock(){
  orderItems.forEach(o=>{
    const r=reseps.find(r=>r.menuId===o.id);
    if(r)r.bahan.forEach(b=>{if(stocks[b.stockIdx])stocks[b.stockIdx].stock=Math.max(0,stocks[b.stockIdx].stock-b.qty*o.qty);});
  });
  const temp=[...orderItems];
  orderItems=[];
  renderOrder();
  if(currentRole==='admin'){renderStok();}
  return temp;
}
function printReceipt(){window.print();toast('🖨️ Mencetak struk...');}

// STOK
function renderStok(){
  const body=document.getElementById('stok-body');
  body.innerHTML=stocks.map((s,i)=>{
    const low=s.stock<=s.minStock;
    return`<tr>
      <td style="font-weight:600">${s.name}</td>
      <td style="color:var(--text2)">${s.cat}</td>
      <td style="font-weight:600;color:${low?'var(--red)':'inherit'}">${s.stock.toLocaleString('id-ID')}</td>
      <td>${s.unit}</td>
      <td>${fmt(s.price)}</td>
      <td>${s.minStock.toLocaleString('id-ID')} ${s.unit}</td>
      <td><span class="${low?'badge-low':'badge-ok'}">${low?'⚠️ Hampir Habis':'✅ Aman'}</span></td>
      <td><button class="btn btn-sm" onclick="editStock(${i})">Kelola</button></td>
    </tr>`;}).join('');
  refreshStokSelects();
}
function refreshStokSelects(){
  ['sin-item','sout-item'].forEach(id=>{
    const el=document.getElementById(id);
    if(el)el.innerHTML=stocks.map((s,i)=>`<option value="${i}">${s.name} (${s.stock} ${s.unit})</option>`).join('');
  });
}
function filterStock(q){
  document.querySelectorAll('#stok-body tr').forEach(r=>{
    r.style.display=r.textContent.toLowerCase().includes(q.toLowerCase())?'':'none';
  });
}
function editStock(i){
  document.getElementById('se-idx').value=i;
  document.getElementById('se-name').value=stocks[i].name;
  document.getElementById('se-price').value=stocks[i].price;
  document.getElementById('se-min').value=stocks[i].minStock;
  openModal('modal-stok-edit');
}
function saveStockEdit(){
  const i=+document.getElementById('se-idx').value;
  stocks[i].name=document.getElementById('se-name').value;
  stocks[i].price=+document.getElementById('se-price').value;
  stocks[i].minStock=+document.getElementById('se-min').value;
  closeModal('modal-stok-edit');
  renderStok();renderResep();renderMenuGrid();
  toast('✅ Bahan berhasil diperbarui');
}
function addStock(){
  const name=document.getElementById('sa-name').value.trim();
  if(!name){alert('Nama bahan wajib diisi!');return;}
  stocks.push({
    name,cat:document.getElementById('sa-cat').value,
    stock:+document.getElementById('sa-stock').value||0,
    unit:document.getElementById('sa-unit').value||'pcs',
    minStock:+document.getElementById('sa-min').value||10,
    price:+document.getElementById('sa-price').value||0,
  });
  ['sa-name','sa-unit','sa-stock','sa-min','sa-price'].forEach(id=>document.getElementById(id).value='');
  closeModal('modal-stok-add');renderStok();
  toast('✅ Bahan baru ditambahkan');
}
function stockIn(){
  const i=+document.getElementById('sin-item').value;
  const q=+document.getElementById('sin-qty').value;
  const p=+document.getElementById('sin-price').value;
  if(q<=0){alert('Jumlah harus lebih dari 0!');return;}
  stocks[i].stock+=q;
  if(p>0)stocks[i].price=p;
  document.getElementById('sin-qty').value='';
  document.getElementById('sin-price').value='';
  closeModal('modal-stok-in');renderStok();renderResep();
  toast('✅ Stok bertambah: +'+q+' '+stocks[i].unit);
}
function stockOut(){
  const i=+document.getElementById('sout-item').value;
  const q=+document.getElementById('sout-qty').value;
  if(q<=0){alert('Jumlah harus lebih dari 0!');return;}
  if(q>stocks[i].stock){alert('Stok tidak cukup!');return;}
  stocks[i].stock-=q;
  document.getElementById('sout-qty').value='';
  closeModal('modal-stok-out');renderStok();
  toast('✅ Stok berkurang: -'+q+' '+stocks[i].unit);
}

// PENGELUARAN
function renderExpenses(){
  document.getElementById('expense-body').innerHTML=expenses.map(e=>`
    <tr><td>${e.date}</td><td>${e.desc}</td><td>${e.cat}</td><td style="color:var(--red);font-weight:600">${fmt(e.amount)}</td></tr>`).join('');
}
function addExpense(){
  const desc=document.getElementById('exp-desc').value.trim();
  const amount=+document.getElementById('exp-amount').value;
  if(!desc||!amount){alert('Isi keterangan dan jumlah!');return;}
  expenses.unshift({
    date:document.getElementById('exp-date').value,
    desc,cat:document.getElementById('exp-cat').value,amount
  });
  renderExpenses();
  document.getElementById('exp-desc').value='';
  document.getElementById('exp-amount').value='';
  toast('✅ Pengeluaran dicatat');
}

// ABSENSI
function renderAbsen(){
  const cards=document.getElementById('absen-cards');
  cards.innerHTML=karyawan.map((k,i)=>`
    <div class="clock-card">
      <div style="width:44px;height:44px;border-radius:50%;background:var(--brand-light);display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700;color:var(--brand);margin:0 auto 8px">${k.name[0]}</div>
      <div class="clock-name">${k.name}</div>
      <div class="clock-role">${k.role} · Rp ${k.gajiPerJam.toLocaleString('id-ID')}/jam</div>
      ${k.clockedIn
        ?`<button class="btn-clock-out" onclick="clockOut(${i})">🔴 Clock Out</button><div class="clock-info">Masuk pukul ${k.clockIn}</div>`
        :`<button class="btn-clock-in" onclick="clockIn(${i})">🟢 Clock In</button>`}
      <div style="font-size:11px;color:var(--text2);margin-top:6px">Total: ${k.totalJam.toFixed(1)} jam</div>
    </div>`).join('');
  document.getElementById('salary-summary').innerHTML=karyawan.map(k=>`
    <div class="salary-row">
      <div><span style="font-weight:600">${k.name}</span> <span style="color:var(--text2);font-size:12px">— ${k.totalJam.toFixed(1)} jam × Rp ${k.gajiPerJam.toLocaleString('id-ID')}</span></div>
      <span style="font-weight:700;color:var(--brand)">${fmt(k.totalJam*k.gajiPerJam)}</span>
    </div>`).join('');
  document.getElementById('absen-log').innerHTML=absenLogs.slice().reverse().map(l=>`
    <tr><td style="font-weight:600">${l.name}</td><td>${l.date}</td><td>${l.in}</td><td>${l.out||'–'}</td><td>${l.durasi||'–'}</td></tr>`).join('')||'<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:1rem">Belum ada log absensi</td></tr>';
}
function clockIn(i){
  const now=new Date();
  karyawan[i].clockedIn=true;
  karyawan[i].clockIn=now.toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'});
  karyawan[i].clockInTime=now;
  absenLogs.push({name:karyawan[i].name,date:now.toLocaleDateString('id-ID'),in:karyawan[i].clockIn,out:null,durasi:null,idx:i});
  renderAbsen();toast('🟢 '+karyawan[i].name+' Clock In');
}
function clockOut(i){
  const now=new Date();
  const dur=(now-karyawan[i].clockInTime)/3600000;
  karyawan[i].totalJam+=dur;
  karyawan[i].clockedIn=false;
  const log=absenLogs.filter(l=>l.idx===i&&!l.out).pop();
  if(log){log.out=now.toLocaleTimeString('id-ID',{hour:'2-digit',minute:'2-digit'});log.durasi=dur.toFixed(1)+' jam';}
  renderAbsen();toast('🔴 '+karyawan[i].name+' Clock Out ('+dur.toFixed(1)+' jam)');
}

// RESEP & HPP
function calcHPP(bahan){
  return bahan.reduce((a,b)=>a+(stocks[b.stockIdx]?stocks[b.stockIdx].price*b.qty:0),0);
}
function renderResep(){
  document.getElementById('recipe-grid').innerHTML=reseps.map(r=>{
    const menu=menus.find(m=>m.id===r.menuId);
    if(!menu)return'';
    const hpp=calcHPP(r.bahan);
    const profit=menu.price-hpp;
    const margin=menu.price>0?Math.round(profit/menu.price*100):0;
    return`<div class="recipe-card">
      <div class="recipe-name">${menu.emoji} ${menu.name}</div>
      <div class="recipe-price">Harga Jual: ${fmt(menu.price)}</div>
      <div style="margin:0.75rem 0">
        ${r.bahan.map(b=>stocks[b.stockIdx]?`<div class="ing-row"><span>${stocks[b.stockIdx].name}</span><span style="color:var(--text2)">${b.qty} ${stocks[b.stockIdx].unit} × ${fmt(stocks[b.stockIdx].price)} = <strong>${fmt(stocks[b.stockIdx].price*b.qty)}</strong></span></div>`:'').join('')}
      </div>
      <div class="hpp-summary">
        <div class="hpp-item"><div class="hpp-label">HPP</div><div class="hpp-val hpp-cost">${fmt(hpp)}</div></div>
        <div class="hpp-item"><div class="hpp-label">Profit</div><div class="hpp-val hpp-profit">${fmt(profit)}</div></div>
        <div class="hpp-item"><div class="hpp-label">Margin</div><div class="hpp-val hpp-profit">${margin}%</div></div>
      </div>
    </div>`;}).join('')||'<div style="color:var(--text3);padding:1rem">Belum ada resep</div>';
  refreshResepMenuSelect();
}
function refreshResepMenuSelect(){
  const el=document.getElementById('ra-menu');
  if(el)el.innerHTML=menus.map(m=>`<option value="${m.id}">${m.emoji} ${m.name}</option>`).join('');
}
function addBahanField(){
  bahanFieldCount++;
  const div=document.createElement('div');
  div.id='ra-bahan-'+bahanFieldCount;
  div.style.marginBottom='0.75rem';
  div.innerHTML=`<label class="form-label">Bahan ${bahanFieldCount}</label>
    <div style="display:flex;gap:8px;align-items:center">
      <select class="form-input" style="flex:1" id="ra-b-${bahanFieldCount}">${stocks.map((s,i)=>`<option value="${i}">${s.name}</option>`).join('')}</select>
      <input class="form-input" type="number" style="width:80px" id="ra-q-${bahanFieldCount}" placeholder="qty">
      <span style="color:var(--text2);font-size:12px" id="ra-u-${bahanFieldCount}"></span>
      <button class="btn btn-sm btn-red" onclick="document.getElementById('ra-bahan-${bahanFieldCount}').remove()">✕</button>
    </div>`;
  document.getElementById('ra-bahan-list').appendChild(div);
}
function saveResep(){
  const menuId=+document.getElementById('ra-menu').value;
  const bahan=[];
  document.getElementById('ra-bahan-list').querySelectorAll('[id^="ra-b-"]').forEach(sel=>{
    const num=sel.id.split('-').pop();
    const qty=+document.getElementById('ra-q-'+num).value;
    if(qty>0)bahan.push({stockIdx:+sel.value,qty});
  });
  if(!bahan.length){alert('Tambahkan minimal 1 bahan!');return;}
  const ex=reseps.findIndex(r=>r.menuId===menuId);
  if(ex>=0)reseps[ex].bahan=bahan;else reseps.push({menuId,bahan});
  document.getElementById('ra-bahan-list').innerHTML='';
  bahanFieldCount=0;
  closeModal('modal-resep-add');
  renderResep();renderMenuGrid();
  toast('✅ Resep berhasil disimpan');
}

// PENGATURAN MENU
function renderSettings(){
  document.getElementById('settings-grid').innerHTML=menus.map((m,i)=>`
    <div class="setting-card">
      <div class="setting-header">
        <div class="setting-name">${m.emoji} ${m.name}</div>
        <span class="badge ${m.cat==='kopi'?'badge-publik':m.cat==='makanan'?'badge-member':'badge-online'}">${m.cat}</span>
      </div>
      <div class="edit-field"><label>Nama Menu</label><input type="text" value="${m.name}" onchange="menus[${i}].name=this.value;renderMenuGrid();"></div>
      <div class="edit-field"><label>Harga Jual (Rp)</label><input type="number" value="${m.price}" onchange="menus[${i}].price=+this.value;renderResep();renderMenuGrid();"></div>
      <div class="edit-field"><label>Emoji / Ikon</label><input type="text" value="${m.emoji}" onchange="menus[${i}].emoji=this.value;renderMenuGrid();renderResep();renderSettings();"></div>
      <div class="edit-field"><label>Kategori</label>
        <select onchange="menus[${i}].cat=this.value;renderMenuGrid();renderSettings()">
          <option value="kopi" ${m.cat==='kopi'?'selected':''}>Kopi</option>
          <option value="non-kopi" ${m.cat==='non-kopi'?'selected':''}>Non-Kopi</option>
          <option value="makanan" ${m.cat==='makanan'?'selected':''}>Makanan</option>
        </select>
      </div>
      <div style="margin-top:8px;display:flex;gap:6px">
        <button class="btn btn-sm btn-red" onclick="deleteMenu(${i})">🗑 Hapus Menu</button>
      </div>
    </div>`).join('');
  refreshResepMenuSelect();
}
function openAddMenu(){
  document.getElementById('modal-menu-title').textContent='➕ Tambah Menu Baru';
  document.getElementById('ma-idx').value='';
  ['ma-name','ma-price','ma-emoji'].forEach(id=>document.getElementById(id).value='');
  openModal('modal-menu-add');
}
function saveMenu(){
  const name=document.getElementById('ma-name').value.trim();
  const price=+document.getElementById('ma-price').value;
  if(!name||!price){alert('Nama dan harga wajib diisi!');return;}
  const obj={id:Date.now(),name,cat:document.getElementById('ma-cat').value,price,emoji:document.getElementById('ma-emoji').value||'☕'};
  const idx=document.getElementById('ma-idx').value;
  if(idx!=='')menus[+idx]={...menus[+idx],...obj,id:menus[+idx].id};
  else menus.push(obj);
  closeModal('modal-menu-add');
  renderMenuGrid();renderSettings();renderResep();
  toast('✅ Menu berhasil disimpan');
}
function deleteMenu(i){
  if(!confirm('Hapus menu "'+menus[i].name+'"? Resepnya juga akan terhapus.'))return;
  const id=menus[i].id;
  menus.splice(i,1);
  const ri=reseps.findIndex(r=>r.menuId===id);
  if(ri>=0)reseps.splice(ri,1);
  renderMenuGrid();renderSettings();renderResep();
  toast('🗑 Menu dihapus');
}

// MODAL HELPERS
function openModal(id){
  document.getElementById(id).classList.add('open');
  if(id==='modal-resep-add'){refreshResepMenuSelect();}
  if(id==='modal-stok-in'||id==='modal-stok-out'){refreshStokSelects();}
}
function closeModal(id){document.getElementById(id).classList.remove('open');}
document.querySelectorAll('.modal-overlay').forEach(m=>{
  m.addEventListener('click',function(e){if(e.target===this)this.classList.remove('open');});
});
</script>
</body>
</html>
