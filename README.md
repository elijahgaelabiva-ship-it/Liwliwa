<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
<meta name="mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<title>Liwliwa Beach House</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent;}
body{font-family:'Nunito',system-ui,sans-serif;background:#f0f9ff;min-height:100vh;overscroll-behavior:none;}
button{font-family:'Nunito',system-ui,sans-serif;cursor:pointer;}
input{font-family:'Nunito',system-ui,sans-serif;}
#app{max-width:430px;margin:0 auto;min-height:100vh;position:relative;padding-bottom:100px;}
.header{background:linear-gradient(135deg,#0ea5e9 0%,#0369a1 60%,#075985 100%);border-radius:0 0 28px 28px;padding-bottom:20px;position:relative;overflow:hidden;}
.header-wave{position:absolute;bottom:0;left:0;right:0;height:40px;background:rgba(255,255,255,0.08);border-radius:60% 60% 0 0;}
.header-content{padding:52px 20px 0;position:relative;}
.header-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:18px;}
.header-sub{color:rgba(255,255,255,0.8);font-size:13px;font-weight:600;margin-bottom:2px;}
.header-title{color:#fff;font-size:28px;font-weight:900;letter-spacing:-0.5px;}
.header-right{display:flex;gap:8px;align-items:center;}
.icon-btn{background:rgba(255,255,255,0.2);border:none;border-radius:12px;width:42px;height:42px;display:flex;align-items:center;justify-content:center;font-size:18px;}
.sync-dot{width:8px;height:8px;border-radius:50%;background:#22c55e;position:absolute;top:8px;right:8px;}
.sync-dot.offline{background:#ef4444;}
.stats-row{display:flex;gap:10px;margin-bottom:4px;}
.stat-card{flex:1;border-radius:14px;padding:10px 8px;text-align:center;}
.stat-num{font-size:22px;font-weight:900;line-height:1.1;}
.stat-label{font-size:10px;color:#475569;font-weight:700;margin-top:2px;}
.toggle-row{display:flex;gap:10px;padding:16px 20px 0;}
.toggle-btn{flex:1;padding:10px 0;border-radius:12px;border:1.5px solid #cbd5e1;background:#fff;font-size:14px;font-weight:700;color:#64748b;}
.toggle-btn.active{background:#0ea5e9;color:#fff;border-color:#0ea5e9;}
.month-nav{display:flex;align-items:center;justify-content:space-between;padding:14px 20px 8px;}
.nav-btn{background:#fff;border:1.5px solid #cbd5e1;border-radius:10px;width:38px;height:38px;font-size:22px;color:#0ea5e9;font-weight:900;display:flex;align-items:center;justify-content:center;}
.month-title{font-size:17px;font-weight:800;color:#0f172a;}
.cal-wrap{padding:0 12px;}
.day-headers{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin-bottom:4px;}
.day-head{text-align:center;font-size:11px;font-weight:700;color:#94a3b8;padding:4px 0;}
.grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;}
.day-cell{border:1.5px solid #e2e8f0;border-radius:10px;padding:6px 4px;min-height:56px;background:#fff;display:flex;flex-direction:column;align-items:center;gap:1px;width:100%;}
.day-num{font-size:14px;font-weight:600;color:#475569;}
.day-status{font-size:10px;font-weight:700;line-height:1;}
.day-guest{font-size:9px;color:#64748b;margin-top:1px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:44px;}
.list-wrap{padding:4px 16px;}
.list-card{width:100%;display:flex;background:#fff;border-radius:14px;margin-bottom:10px;border:1.5px solid #e2e8f0;overflow:hidden;text-align:left;}
.list-stripe{width:5px;flex-shrink:0;}
.list-body{flex:1;padding:12px 14px;}
.list-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;}
.list-guest{font-size:15px;font-weight:800;color:#0f172a;}
.list-badge{font-size:11px;font-weight:700;padding:2px 8px;border-radius:8px;}
.list-meta{font-size:12px;color:#64748b;font-weight:600;}
.list-note{font-size:11px;color:#94a3b8;margin-top:3px;font-style:italic;}
.empty{text-align:center;color:#94a3b8;padding:40px 0;font-size:16px;}
.fab{position:fixed;bottom:28px;right:20px;width:58px;height:58px;border-radius:18px;background:linear-gradient(135deg,#0ea5e9,#0369a1);border:none;color:#fff;font-size:28px;font-weight:300;box-shadow:0 4px 20px rgba(14,165,233,0.5);display:flex;align-items:center;justify-content:center;z-index:50;}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,0.45);z-index:100;display:flex;align-items:flex-end;}
.overlay.hidden{display:none;}
.sheet{background:#fff;border-radius:24px 24px 0 0;width:100%;padding:16px 24px 36px;max-height:85vh;overflow-y:auto;}
.sheet-handle{width:40px;height:4px;background:#cbd5e1;border-radius:2px;margin:0 auto 20px;}
.sheet-title{font-size:18px;font-weight:900;color:#0f172a;margin-bottom:16px;text-align:center;}
.detail-status{border-radius:12px;padding:8px 16px;font-weight:800;font-size:15px;margin-bottom:16px;text-align:center;}
.detail-row{display:flex;align-items:flex-start;gap:12px;margin-bottom:14px;}
.detail-icon{font-size:20px;margin-top:2px;}
.detail-label{font-size:11px;color:#94a3b8;font-weight:700;margin-bottom:1px;}
.detail-val{font-size:15px;font-weight:700;color:#0f172a;}
.avail-badge{text-align:center;font-size:36px;margin-bottom:8px;}
.avail-text{text-align:center;color:#64748b;font-size:14px;margin-bottom:20px;}
.add-btn{width:100%;padding:14px 0;border-radius:14px;background:linear-gradient(135deg,#0ea5e9,#0369a1);color:#fff;border:none;font-size:15px;font-weight:800;margin-bottom:10px;}
.delete-btn{width:100%;padding:14px 0;border-radius:14px;background:#fee2e2;color:#ef4444;border:1.5px solid #fca5a5;font-size:15px;font-weight:800;margin-bottom:10px;margin-top:6px;}
.close-btn{width:100%;padding:12px 0;border-radius:14px;background:#f1f5f9;color:#64748b;border:none;font-size:14px;font-weight:700;}
.form-label{font-size:12px;font-weight:700;color:#64748b;margin-bottom:6px;}
.form-value{font-size:15px;font-weight:800;color:#0f172a;margin-bottom:16px;}
.form-group{margin-bottom:14px;}
.form-input{width:100%;border:1.5px solid #e2e8f0;border-radius:12px;padding:12px 14px;font-size:15px;outline:none;color:#0f172a;}
.status-picker{display:flex;gap:10px;}
.status-opt{flex:1;padding:10px 0;border-radius:12px;font-size:13px;font-weight:800;border:2px solid;}
.filter-opt{width:100%;display:block;padding:14px 18px;border-radius:12px;border:1.5px solid #e2e8f0;font-size:15px;font-weight:700;margin-bottom:10px;text-align:left;background:#f8fafc;color:#475569;}
.filter-opt.active{background:#e0f2fe;color:#0284c7;border-color:#0ea5e9;}
.toast{position:fixed;bottom:100px;left:50%;transform:translateX(-50%);background:#0f172a;color:#fff;padding:12px 24px;border-radius:14px;font-size:14px;font-weight:700;z-index:200;white-space:nowrap;box-shadow:0 4px 20px rgba(0,0,0,0.3);opacity:0;transition:opacity 0.3s;pointer-events:none;}
.toast.show{opacity:1;}
</style>
</head>
