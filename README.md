<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ait Dada | التسوق والماكلة السريعة</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <!-- مكتبة قراءة كود بار بالكاميرا (نسخة مستقرة وسريعة) -->
  <script src="https://cdn.jsdelivr.net/npm/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    :root {
      --primary: #0f766e;
      --primary-dark: #115e59;
      --accent: #f59e0b;
      --food-color: #dc2626;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --radius: 14px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Cairo', sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 40px; }

    /* الهيدر */
    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    }
    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1100px;
      margin: 0 auto 12px;
      gap: 8px;
      flex-wrap: wrap;
    }
    .brand { font-size: 1.25rem; font-weight: 800; display: flex; align-items: center; gap: 6px; letter-spacing: 0.5px; }
    .header-actions { display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
    .btn-sm {
      border: none;
      padding: 7px 10px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.8rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      text-decoration: none;
      position: relative;
    }
    .btn-quick { background: var(--accent); color: #1e293b; }
    .btn-complaint { background: #fee2e2; color: #b91c1c; }
    .btn-header-cart {
      background: #0f172a;
      color: #fff;
      border: 1.5px solid var(--accent);
      transition: transform 0.2s ease, background 0.2s;
    }
    .btn-header-cart.bump {
      animation: cartBump 0.35s ease;
    }
    @keyframes cartBump {
      0% { transform: scale(1); }
      40% { transform: scale(1.14); background: #0f766e; }
      100% { transform: scale(1); }
    }
    .cart-header-badge {
      background: var(--accent);
      color: #0f172a;
      font-weight: 800;
      font-size: 0.72rem;
      min-width: 20px;
      height: 20px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0 5px;
    }
    .btn-admin { background: rgba(255,255,255,0.22); color: #fff; border: 1px solid rgba(255,255,255,0.35); }
    .notif-badge {
      background: #ef4444;
      color: #fff;
      font-size: 0.7rem;
      font-weight: 800;
      min-width: 18px;
      height: 18px;
      border-radius: 999px;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 0 5px;
    }
    .notif-badge.show { display: inline-flex; }

    /* القائمة الرئيسية + قائمة الماكلة */
    .main-nav {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      max-width: 1100px;
      margin: 0 auto;
    }
    .nav-tab {
      border: 2px solid rgba(255,255,255,0.25);
      background: rgba(255,255,255,0.1);
      color: #fff;
      padding: 10px 6px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.9rem;
      cursor: pointer;
    }
    .nav-tab.active-store { background: #fff; color: var(--primary-dark); border-color: #fff; }
    .nav-tab.active-food { background: var(--food-color); color: #fff; border-color: #fff; }

    .container { max-width: 1100px; margin: 0 auto; padding: 14px; }

    /* بانر الإشهار باللوغو */
    .logo-promo-banner {
      background: #ffffff;
      border: 2px solid #22c55e;
      border-radius: 16px;
      padding: 12px 16px;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      box-shadow: 0 4px 14px rgba(15, 118, 110, 0.1);
    }
    .logo-promo-img {
      width: 78px;
      height: 78px;
      object-fit: contain;
      border-radius: 12px;
      background: #fff;
      flex-shrink: 0;
    }
    .logo-promo-text { flex: 1; }
    .logo-promo-title { font-size: 1.05rem; font-weight: 800; color: #15803d; }
    .logo-promo-sub { font-size: 0.84rem; color: #475569; margin-top: 2px; font-weight: 600; }

    /* الأقسام الفرعية */
    .categories { display: flex; gap: 8px; overflow-x: auto; padding: 6px 2px 12px; scrollbar-width: none; }
    .categories::-webkit-scrollbar { display: none; }
    .cat-btn {
      flex: 0 0 auto;
      background: #fff;
      border: 1.5px solid #e2e8f0;
      color: var(--text);
      padding: 8px 15px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
    }
    .cat-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .food-mode .cat-btn.active { background: var(--food-color); border-color: var(--food-color); }

    /* شريط البحث + زر كود بار */
    .search-row {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }
    .search-box {
      flex: 1;
      padding: 11px 14px;
      border: 1.5px solid #cbd5e1;
      border-radius: 12px;
      font-size: 0.94rem;
      outline: none;
      background: #fff;
    }
    .search-box:focus { border-color: var(--primary); }
    .btn-scan-search {
      background: #0f172a;
      color: #fff;
      border: none;
      padding: 0 14px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 0.86rem;
      cursor: pointer;
      white-space: nowrap;
    }

    /* شبكة المنتوجات */
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; }
    .card {
      background: var(--card);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      display: flex;
      flex-direction: column;
      border: 1px solid #e2e8f0;
      position: relative;
    }
    .card-img-wrap { width: 100%; height: 145px; background: #f1f5f9; position: relative; overflow: hidden; }
    .card-img-wrap img { width: 100%; height: 100%; object-fit: cover; }
    .badge { position: absolute; top: 8px; right: 8px; background: rgba(15, 23, 42, 0.78); color: #fff; font-size: 0.7rem; padding: 3px 8px; border-radius: 8px; font-weight: 700; }
    .barcode-tag { font-size: 0.72rem; color: #64748b; margin-top: 2px; font-family: monospace; }
    .card-body { padding: 10px; display: flex; flex-direction: column; flex: 1; justify-content: space-between; gap: 8px; }
    .card-title { font-weight: 700; font-size: 0.92rem; line-height: 1.35; }
    .card-price { font-weight: 800; color: var(--primary); font-size: 1.05rem; }
    .food-mode .card-price { color: var(--food-color); }
    .btn-add { width: 100%; border: none; background: var(--primary); color: #fff; padding: 9px; border-radius: 10px; font-weight: 700; cursor: pointer; transition: transform 0.12s; }
    .btn-add:active { transform: scale(0.96); }
    .food-mode .btn-add { background: var(--food-color); }
    .btn-edit-prod {
      width: 100%;
      border: 1.5px dashed var(--accent);
      background: #fffbeb;
      color: #92400e;
      padding: 6px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.8rem;
      cursor: pointer;
      margin-top: 5px;
    }

    /* شريط الإبلاغ عن مشكل أسفل الصفحة */
    .report-footer-box {
      margin-top: 24px;
      background: #fff;
      border: 1.5px solid #fecaca;
      border-radius: 14px;
      padding: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .complaint-card {
      background: #fef2f2;
      border: 1.5px solid #fecaca;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 8px;
      font-size: 0.82rem;
      line-height: 1.6;
    }
    .complaint-card.unread {
      border-color: #dc2626;
      box-shadow: 0 0 0 2px rgba(220, 38, 38, 0.12);
    }
    .complaint-actions {
      display: flex;
      gap: 6px;
      margin-top: 8px;
      flex-wrap: wrap;
    }

    /* صندوق طلبات فتح محل جديد */
    .store-req-card {
      background: #eff6ff;
      border: 1.5px solid #93c5fd;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 8px;
      font-size: 0.82rem;
      line-height: 1.6;
    }
    .store-req-card.unread {
      border-color: #2563eb;
      box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.12);
    }
    .btn-req-toggle {
      width: 100%;
      background: #1d4ed8;
      color: #fff;
      border: none;
      padding: 10px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 0.86rem;
      cursor: pointer;
      margin-bottom: 12px;
    }
    .code-badge-box {
      background: #dcfce7;
      border: 1.5px dashed #16a34a;
      color: #166534;
      padding: 6px 10px;
      border-radius: 8px;
      font-weight: 800;
      font-size: 0.86rem;
      margin-top: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }

    /* حركة طيران المنتوج للسلة */
    .fly-dot {
      position: fixed;
      z-index: 9999;
      background: var(--accent);
      color: #0f172a;
      font-weight: 800;
      font-size: 0.85rem;
      padding: 4px 10px;
      border-radius: 999px;
      pointer-events: none;
      box-shadow: 0 4px 12px rgba(0,0,0,0.25);
      transition: all 0.55s cubic-bezier(0.2, 0.8, 0.2, 1);
    }

    /* النوافذ المنبثقة */
    .modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.7);
      z-index: 200;
      justify-content: center;
      align-items: flex-end;
      padding: 10px;
    }
    .modal.open { display: flex; }
    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 540px;
      max-height: 92vh;
      overflow-y: auto;
      border-radius: 18px;
      padding: 18px;
    }

    /* نافذة الإشهار اليومي المنبثقة فوق الصفحة الرئيسية */
    #dailyAdModal {
      align-items: center;
      z-index: 280;
    }
    #dailyAdModal .modal-box {
      max-width: 420px;
      padding: 0;
      overflow: hidden;
      border: 2.5px solid var(--accent);
      box-shadow: 0 20px 45px rgba(0,0,0,0.35);
      animation: popIn 0.28s ease;
    }
    @keyframes popIn {
      from { transform: scale(0.88); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
    .daily-ad-top {
      position: relative;
      width: 100%;
      height: 220px;
      background: #0f172a;
    }
    .daily-ad-top img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    .daily-ad-close {
      position: absolute;
      top: 10px;
      left: 10px;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: none;
      background: rgba(15, 23, 42, 0.82);
      color: #fff;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
    }
    .daily-ad-tag {
      position: absolute;
      top: 10px;
      right: 10px;
      background: var(--accent);
      color: #0f172a;
      font-weight: 800;
      font-size: 0.8rem;
      padding: 4px 10px;
      border-radius: 999px;
    }
    .daily-ad-body {
      padding: 16px;
      text-align: center;
    }
    .daily-ad-title {
      font-size: 1.15rem;
      font-weight: 800;
      color: #0f766e;
      margin-bottom: 4px;
    }
    .daily-ad-sub {
      font-size: 0.86rem;
      color: #475569;
      margin-bottom: 10px;
    }
    .daily-ad-prod-name {
      font-size: 1rem;
      font-weight: 800;
      color: #1e293b;
    }
    .daily-ad-price {
      font-size: 1.35rem;
      font-weight: 800;
      color: #dc2626;
      margin: 6px 0 14px;
    }
    .daily-ad-dismiss {
      width: 100%;
      background: #f1f5f9;
      color: #475569;
      border: none;
      padding: 10px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
      margin-top: 8px;
    }

    /* صندوق التحكم في الإشهار اليومي داخل لوحة المالك */
    .ad-settings-box {
      background: #fffbeb;
      border: 1.5px solid #f59e0b;
      border-radius: 12px;
      padding: 11px 12px;
      margin-bottom: 14px;
    }
    .ad-settings-box h4 {
      font-size: 0.88rem;
      color: #92400e;
      margin-bottom: 8px;
    }
    .ad-mode-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 10px;
    }
    .ad-mode-tab {
      padding: 7px 6px;
      border: 1.5px solid #f59e0b;
      background: #fff;
      color: #92400e;
      border-radius: 9px;
      font-weight: 700;
      font-size: 0.78rem;
      cursor: pointer;
    }
    .ad-mode-tab.active {
      background: #d97706;
      color: #fff;
      border-color: #d97706;
    }

    /* صندوق الأرقام المسموحة لفتح محل جديد داخل لوحة المالك */
    .invites-box {
      background: #eff6ff;
      border: 1.5px solid #93c5fd;
      border-radius: 12px;
      padding: 11px 12px;
      margin-bottom: 14px;
    }
    .invites-box h4 {
      font-size: 0.88rem;
      color: #1d4ed8;
      margin-bottom: 8px;
    }
    .invite-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #fff;
      border: 1px solid #bfdbfe;
      color: #1e3a8a;
      font-size: 0.78rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      margin: 0 0 6px 6px;
    }
    .invite-del-btn {
      border: none;
      background: #fee2e2;
      color: #b91c1c;
      border-radius: 50%;
      width: 18px;
      height: 18px;
      font-size: 0.7rem;
      font-weight: 800;
      cursor: pointer;
      line-height: 1;
    }

    /* درج السلة ينفتح من اليمين */
    #cartModal {
      justify-content: flex-start;
      align-items: stretch;
      padding: 0;
    }
    #cartModal .modal-box {
      max-width: 390px;
      width: 90%;
      max-height: 100vh;
      height: 100vh;
      border-radius: 18px 0 0 18px;
      animation: slideFromRight 0.25s ease;
    }
    @keyframes slideFromRight {
      from { transform: translateX(100%); }
      to { transform: translateX(0); }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #e2e8f0;
      padding-bottom: 10px;
      margin-bottom: 14px;
    }
    .close-btn { background: #f1f5f9; border: none; width: 34px; height: 34px; border-radius: 50%; font-size: 1.1rem; cursor: pointer; font-weight: 800; }

    .cart-item { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #f1f5f9; gap: 10px; }
    .qty-controls { display: flex; align-items: center; gap: 8px; }
    .qty-btn { width: 28px; height: 28px; border: 1px solid #cbd5e1; background: #f8fafc; border-radius: 8px; font-weight: 800; cursor: pointer; }

    .form-group { margin-bottom: 11px; }
    .form-group label { display: block; font-weight: 700; font-size: 0.86rem; margin-bottom: 4px; }
    .form-control { width: 100%; padding: 10px; border: 1.5px solid #cbd5e1; border-radius: 10px; font-size: 0.92rem; }
    .btn-whatsapp { width: 100%; background: #16a34a; color: #fff; border: none; padding: 12px; border-radius: 12px; font-size: 0.98rem; font-weight: 800; cursor: pointer; }
    .btn-change-pin-link {
      width: 100%;
      background: #f1f5f9;
      color: #0369a1;
      border: 1.5px solid #bae6fd;
      padding: 9px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.86rem;
      cursor: pointer;
      margin-top: 8px;
    }
    .order-error {
      display: none;
      background: #fee2e2;
      border: 1.5px solid #ef4444;
      color: #b91c1c;
      padding: 9px 12px;
      border-radius: 10px;
      font-size: 0.84rem;
      font-weight: 700;
      margin-bottom: 10px;
    }

    /* شريط الاشتراك 200 درهم */
    .sub-box {
      background: #fef3c7;
      border: 1.5px solid #f59e0b;
      color: #92400e;
      padding: 10px 12px;
      border-radius: 12px;
      font-size: 0.84rem;
      font-weight: 700;
      margin-bottom: 12px;
      line-height: 1.55;
    }

    /* صندوق التحكم في أرقام الواتساب داخل لوحة المالك */
    .wa-settings-box {
      background: #f0fdf4;
      border: 1.5px solid #86efac;
      border-radius: 12px;
      padding: 11px 12px;
      margin-bottom: 14px;
    }
    .wa-settings-box h4 {
      font-size: 0.88rem;
      color: #166534;
      margin-bottom: 8px;
    }
    .wa-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 8px;
    }

    /* نتائج محرك البحث داخل الطلب السريع */
    .quick-search-results {
      max-height: 190px;
      overflow-y: auto;
      border: 1.5px solid #e2e8f0;
      border-radius: 12px;
      background: #f8fafc;
      margin-bottom: 10px;
      padding: 6px;
    }
    .quick-res-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: #fff;
      padding: 7px 9px;
      border-radius: 10px;
      margin-bottom: 6px;
      border: 1px solid #e2e8f0;
    }
    .quick-res-item:last-child { margin-bottom: 0; }
    .quick-res-item img { width: 42px; height: 42px; border-radius: 8px; object-fit: cover; flex-shrink: 0; }
    .quick-res-info { flex: 1; min-width: 0; }
    .quick-res-name { font-weight: 700; font-size: 0.84rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .quick-res-price { font-size: 0.78rem; font-weight: 800; color: var(--primary); }
    .quick-summary-box {
      background: #f0fdfa;
      border: 1.5px solid #5eead4;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 12px;
      font-size: 0.86rem;
    }
    .quick-summary-row { display: flex; justify-content: space-between; margin-bottom: 4px; }
    .quick-summary-total {
      display: flex;
      justify-content: space-between;
      font-weight: 800;
      font-size: 1rem;
      color: #0f766e;
      border-top: 1px dashed #99f6e4;
      padding-top: 6px;
      margin-top: 6px;
    }

    /* تبويبات بوابة لوحة التحكم */
    .gate-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 14px; }
    .gate-tabs.owner-unlocked { grid-template-columns: 1fr 1fr 1fr; }
    .gate-tab { padding: 8px 4px; border: 1.5px solid #cbd5e1; background: #f8fafc; border-radius: 10px; font-weight: 700; font-size: 0.78rem; cursor: pointer; }
    .gate-tab.active { background: #0f766e; color: #fff; border-color: #0f766e; }
    .gate-pane { display: none; }
    .gate-pane.active { display: block; }

    /* لوحة التحكم */
    .account-bar {
      background: #f0fdfa;
      border: 1.5px solid #5eead4;
      padding: 10px 12px;
      border-radius: 12px;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .vendor-card {
      background: #fffbeb;
      border: 1.5px solid #fde68a;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 8px;
      font-size: 0.82rem;
      line-height: 1.6;
    }
    .vendor-card.stopped {
      background: #fef2f2;
      border-color: #fecaca;
    }
    .vendor-status-badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 800;
      margin-right: 4px;
    }
    .status-active { background: #dcfce7; color: #166534; }
    .status-stopped { background: #fee2e2; color: #b91c1c; }
    .vendor-actions {
      display: flex;
      gap: 6px;
      margin-top: 8px;
      flex-wrap: wrap;
    }
    .vendor-prods-box {
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px dashed #d97706;
    }
    .vendor-prod-mini {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #fff;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      padding: 6px 8px;
      margin-top: 6px;
    }
    .vendor-prod-mini img {
      width: 38px;
      height: 38px;
      border-radius: 7px;
      object-fit: cover;
      flex-shrink: 0;
    }
    .owner-pill {
      display: inline-block;
      background: #e0f2fe;
      color: #0369a1;
      font-size: 0.7rem;
      font-weight: 800;
      padding: 1px 7px;
      border-radius: 999px;
      margin-top: 2px;
    }
    .admin-prod-row {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 9px;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      margin-bottom: 8px;
      background: #f8fafc;
    }
    .admin-prod-row img { width: 50px; height: 50px; border-radius: 8px; object-fit: cover; flex-shrink: 0; }
    .admin-prod-info { flex: 1; min-width: 0; }
    .admin-prod-name { font-weight: 700; font-size: 0.86rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .price-quick-input { width: 68px; padding: 5px; border: 1.5px solid #0f766e; border-radius: 8px; font-weight: 800; text-align: center; }

    .preview-img { width: 100%; max-height: 150px; object-fit: cover; border-radius: 10px; margin-top: 8px; border: 1px solid #cbd5e1; display: none; }
    .preview-img.show { display: block; }

    /* كاميرا قارئ كود بار */
    #barcodeReader {
      width: 100%;
      min-height: 250px;
      background: #0f172a;
      border-radius: 12px;
      overflow: hidden;
      margin-bottom: 10px;
    }
    .scanner-status {
      text-align: center;
      font-size: 0.85rem;
      font-weight: 700;
      padding: 8px;
      border-radius: 10px;
      margin-bottom: 10px;
      background: #f1f5f9;
      color: #1e293b;
    }
    .btn-camera-photo {
      display: block;
      width: 100%;
      text-align: center;
      background: #fef3c7;
      color: #92400e;
      border: 1.5px solid #f59e0b;
      padding: 11px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.9rem;
      cursor: pointer;
    }

    /* إشعار سريع */
    .toast {
      position: fixed;
      top: 18px;
      left: 50%;
      transform: translateX(-50%);
      background: #0f172a;
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.86rem;
      z-index: 999;
      display: none;
      box-shadow: 0 6px 20px rgba(0,0,0,0.25);
    }
    .toast.show { display: block; }
  </style>
</head>
<body>

  <div id="toast" class="toast"></div>

  <!-- نافذة الإشهار اليومي المنبثقة فوق الصفحة الرئيسية -->
  <div id="dailyAdModal" class="modal">
    <div class="modal-box">
      <div class="daily-ad-top">
        <img id="dailyAdImg" src="" alt="إشهار اليوم">
        <span class="daily-ad-tag">🔥 إشهار اليوم</span>
        <button type="button" class="daily-ad-close" onclick="closeModal('dailyAdModal')" title="إغلاق">✕</button>
      </div>
      <div class="daily-ad-body">
        <div id="dailyAdTitle" class="daily-ad-title"></div>
        <div id="dailyAdSubtitle" class="daily-ad-sub"></div>
        <div id="dailyAdProdName" class="daily-ad-prod-name"></div>
        <div id="dailyAdProdPrice" class="daily-ad-price"></div>
        <button type="button" class="btn-whatsapp" style="background:#0f766e;" onclick="buyDailyAdProduct()">🛒 أضف للسلة وتقدّى دابا</button>
        <button type="button" class="daily-ad-dismiss" onclick="closeModal('dailyAdModal')">إغلاق الإشهار</button>
      </div>
    </div>
  </div>

  <header>
    <div class="header-top">
      <div class="brand">🛒 Ait Dada</div>
      <div class="header-actions">
        <button type="button" class="btn-sm btn-quick" onclick="openQuickOrderModal()">⚡ طلب سريع</button>
        <button type="button" class="btn-sm btn-complaint" onclick="openComplaintModal()">⚠️ شكاية</button>
        <button type="button" id="sideCartBtn" class="btn-sm btn-header-cart" onclick="openModal('cartModal')">
          🛒 السلة <span id="cartCount" class="cart-header-badge">0</span>
        </button>
        <button type="button" class="btn-sm btn-admin" onclick="openAdminGate()">
          ⚙️ لوحة التحكم
          <span id="ownerInboxBadge" class="notif-badge">0</span>
        </button>
      </div>
    </div>

    <nav class="main-nav">
      <button type="button" id="tab-store" class="nav-tab active-store" onclick="switchSection('store')">🏪 القائمة الرئيسية</button>
      <button type="button" id="tab-food" class="nav-tab" onclick="switchSection('food')">🍔 قائمة الماكلة</button>
    </nav>
  </header>

  <main class="container" id="mainContainer">
    <div class="logo-promo-banner">
      <img class="logo-promo-img" src="1000361508.jpg" alt="لوغو Ait Dada" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 200 200%22><rect width=%22200%22 height=%22200%22 fill=%22%23ffffff%22/><path d=%22M100 20 L35 175 L68 175 L82 138 L118 138 L132 175 L165 175 Z M90 112 L100 82 L110 112 Z%22 fill=%22%2316a34a%22/><path d=%22M52 145 Q110 120 142 82 Q148 108 118 132 Q80 155 42 162 Z%22 fill=%22%2384cc16%22/></svg>';">
      <div class="logo-promo-text">
        <div class="logo-promo-title">Ait Dada — مرحباً بكم!</div>
        <div class="logo-promo-sub">أجود المواد الغذائية، مواد التنظيف، التجميل، والماكلة السريعة حتى لباب الدار.</div>
      </div>
    </div>

    <div id="categoriesBar" class="categories"></div>

    <div class="search-row">
      <input type="text" id="searchInput" class="search-box" placeholder="🔍 قلّب بالاسم أو كود بار..." oninput="renderProducts()">
      <button type="button" class="btn-scan-search" onclick="startBarcodeScanner('search')">📷 كود بار</button>
    </div>

    <div id="productsGrid" class="grid"></div>

    <div class="report-footer-box">
      <div>
        <strong style="color:#b91c1c; font-size:0.95rem;">⚠️ عندك شي مشكل أو ملاحظة؟</strong>
        <div style="font-size:0.82rem; color:#64748b;">فالتطبيق، التوصيل، مول المحل، أو السلعة — بلغنا مباشرة باش نحلّوه ليك.</div>
      </div>
      <button type="button" class="btn-sm" style="background:#dc2626; color:#fff; padding:9px 14px;" onclick="openComplaintModal()">📝 كتابة شكاية / مشكل</button>
    </div>
  </main>

  <!-- نافذة السلة -->
  <div id="cartModal" class="modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🛒 سلة المنتوجات</h3>
        <button type="button" class="close-btn" onclick="closeModal('cartModal')">✕</button>
      </div>
      <div id="cartItemsList"></div>
      <div style="display:flex; justify-content:space-between; font-size:1.1rem; font-weight:800; margin:14px 0; padding:10px; background:#f8fafc; border-radius:10px;">
        <span>المجموع الكلي:</span>
        <span id="cartTotalModal" style="color:#0f766e;">0 درهم</span>
      </div>

      <div class="form-group">
        <label>الاسم الكامل <span style="color:#dc2626;">*</span>:</label>
        <input type="text" id="custName" class="form-control" placeholder="مثلاً: محمد أمين" required>
      </div>

      <div id="cartOrderError" class="order-error"></div>
      <button type="button" class="btn-whatsapp" onclick="sendCartToWhatsApp()">📲 إرسال الطلب لصاحب المتجر عبر واتساب</button>
    </div>
  </div>

  <!-- نافذة الطلب السريع -->
  <div id="quickModal" class="modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>⚡ الطلب السريع</h3>
        <button type="button" class="close-btn" onclick="closeModal('quickModal')">✕</button>
      </div>

      <div class="form-group">
        <label>🔍 قلّب على المنتوجات وزيدهم مباشرة لطلبك:</label>
        <input type="text" id="quickSearchInput" class="form-control" placeholder="اكتب اسم المنتوج (مثلاً: طاكوس، زيت، عصير، جافيل)..." oninput="renderQuickSearchResults()">
      </div>
      <div id="quickSearchResults" class="quick-search-results"></div>
      <div id="quickSelectedList" style="margin-bottom:10px;"></div>

      <div class="quick-summary-box">
        <div class="quick-summary-row">
          <span>مجموع المنتوجات:</span>
          <strong id="quickSubtotal">0 درهم</strong>
        </div>
        <div class="quick-summary-row" style="color:#92400e;">
          <span>🚚 التوصيل السريع (Livraison):</span>
          <strong>+ 10 دراهم</strong>
        </div>
        <div class="quick-summary-total">
          <span>المجموع مع التوصيل:</span>
          <span id="quickGrandTotal">10 درهم</span>
        </div>
      </div>

      <div class="form-group">
        <label>الاسم ديالك <span style="color:#dc2626;">*</span>:</label>
        <input type="text" id="quickName" class="form-control" placeholder="الاسم الكامل" required>
      </div>

      <div id="quickOrderError" class="order-error"></div>
      <button type="button" class="btn-whatsapp" onclick="sendQuickToWhatsApp()">📲 إرسال الطلب لصاحب المتجر (+10 دراهم توصيل)</button>
    </div>
  </div>

  <!-- نافذة الإبلاغ عن مشكل / شكاية -->
  <div id="complaintModal" class="modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>⚠️ الإبلاغ عن مشكل / شكاية</h3>
        <button type="button" class="close-btn" onclick="closeModal('complaintModal')">✕</button>
      </div>

      <div class="form-group">
        <label>نوع المشكل <span style="color:#dc2626;">*</span>:</label>
        <select id="compType" class="form-control">
          <option value="مشكل في التطبيق / الموقع">📱 مشكل في التطبيق / الموقع</option>
          <option value="مشكل في التوصيل (Livraison)">🚚 مشكل في التوصيل (Livraison)</option>
          <option value="مشكل مع مول المحل">🏪 مشكل مع مول المحل</option>
          <option value="مشكل في السلعة / المنتوج">📦 مشكل في السلعة / المنتوج</option>
        </select>
      </div>

      <div class="form-group">
        <label>الاسم ديالك <span style="color:#dc2626;">*</span>:</label>
        <input type="text" id="compName" class="form-control" placeholder="اكتب اسمك الكامل" required>
      </div>

      <div class="form-group">
        <label>رقم الهاتف ديالك (ضروري باش يتواصل معاك المالك) <span style="color:#dc2626;">*</span>:</label>
        <input type="tel" id="compPhone" class="form-control" placeholder="06XXXXXXXX" required>
      </div>

      <div class="form-group">
        <label>اشرح لينا المشكل بالتفصيل <span style="color:#dc2626;">*</span>:</label>
        <textarea id="compMsg" rows="4" class="form-control" placeholder="كتب هنا شنو وقع بالضبط..." required></textarea>
      </div>

      <div id="compError" class="order-error"></div>
      <button type="button" class="btn-whatsapp" style="background:#dc2626;" onclick="sendComplaint()">📩 إرسال الشكاية لحساب المالك</button>
    </div>
  </div>

  <!-- نافذة بوابة لوحة التحكم -->
  <div id="pinModal" class="modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🔐 دخول لوحة التحكم</h3>
        <button type="button" class="close-btn" onclick="closeModal('pinModal')">✕</button>
      </div>

      <div id="gateTabsBar" class="gate-tabs">
        <button type="button" id="gtab-admin" class="gate-tab" style="display:none;" onclick="switchGateTab('admin')">👑 المدير</button>
        <button type="button" id="gtab-vlogin" class="gate-tab active" onclick="switchGateTab('vlogin')">🔑 دخول محل</button>
        <button type="button" id="gtab-vreg" class="gate-tab" onclick="switchGateTab('vreg')">🏪 محل جديد</button>
      </div>

      <div id="gpane-admin" class="gate-pane">
        <div class="form-group">
          <label>أدخل الرمز السري ديال المالك (الافتراضي: 1234):</label>
          <input type="password" id="pinInput" class="form-control" placeholder="1234" inputmode="numeric">
        </div>
        <div id="pinError" style="color:#dc2626; font-weight:700; font-size:0.86rem; margin-bottom:10px; display:none;">❌ الرمز السري غير صحيح!</div>
        <button type="button" class="btn-whatsapp" style="background:#0f766e;" onclick="verifyAdminPin()">دخول للوحة التحكم</button>
        <button type="button" class="btn-change-pin-link" onclick="openChangePinModal('admin')">🔑 تغيير كلمة سر المالك</button>
      </div>

      <div id="gpane-vlogin" class="gate-pane active">
        <div class="form-group">
          <label>رقم الهاتف (النمرة):</label>
          <input type="tel" id="vLoginPhone" class="form-control" placeholder="06XXXXXXXX" oninput="checkOwnerPhoneUnlock(this.value)">
        </div>
        <div class="form-group">
          <label>الرمز السري ديال المحل:</label>
          <input type="password" id="vLoginPin" class="form-control" placeholder="الرمز السري" inputmode="numeric">
        </div>
        <div id="vLoginError" style="color:#dc2626; font-weight:700; font-size:0.86rem; margin-bottom:10px; display:none;"></div>
        <button type="button" class="btn-whatsapp" style="background:#0f766e;" onclick="loginVendor()">دخول لمحلي</button>
        <button type="button" class="btn-change-pin-link" onclick="openChangePinModal('vendor')">🔑 تغيير كلمة سر المحل</button>
      </div>

      <div id="gpane-vreg" class="gate-pane">
        <div class="sub-box">
          🔐 <strong>فتح محل جديد يتطلب رقم/كود موافقة من المالك</strong> (اشتراك 200 درهم).<br>
          التسجيل وطلب الكود كيوصلو <strong>نيشان لحساب المالك في لوحة التحكم</strong> بلا واتساب ولا توصيل.
        </div>

        <button type="button" class="btn-req-toggle" onclick="toggleStoreRequestForm()">📩 ما عندكش كود؟ طلب كود من المالك</button>

        <div id="storeRequestFormBox" style="display:none; background:#eff6ff; border:1.5px solid #93c5fd; border-radius:12px; padding:10px; margin-bottom:12px;">
          <div style="font-size:0.84rem; font-weight:800; color:#1e3a8a; margin-bottom:8px;">📝 أرسل طلبك لحساب المالك باش يصيفط ليك الكود:</div>
          <div class="form-group">
            <label>الاسم الكامل / اسم المحل <span style="color:#dc2626;">*</span>:</label>
            <input type="text" id="reqName" class="form-control" placeholder="مثلاً: كريم - سناك النور">
          </div>
          <div class="form-group">
            <label>رقم الهاتف ديالك <span style="color:#dc2626;">*</span>:</label>
            <input type="tel" id="reqPhone" class="form-control" placeholder="06XXXXXXXX">
          </div>
          <div class="form-group">
            <label>النشاط التجاري <span style="color:#dc2626;">*</span>:</label>
            <input type="text" id="reqActivity" class="form-control" placeholder="مثلاً: مواد غذائية، سناك، تجميل...">
          </div>
          <div class="form-group">
            <label>موقع المحل <span style="color:#dc2626;">*</span>:</label>
            <input type="text" id="reqLocation" class="form-control" placeholder="الحي، الشارع، المدينة...">
          </div>
          <div id="reqError" class="order-error"></div>
          <button type="button" class="btn-whatsapp" style="background:#1d4ed8;" onclick="sendStoreRequestToOwner()">📩 إرسال الطلب لحساب المالك</button>
        </div>

        <div class="form-group">
          <label>الرقم / الكود اللي عطاك المالك <span style="color:#dc2626;">*</span>:</label>
          <input type="text" id="vRegInviteCode" class="form-control" placeholder="أدخل الرقم أو الكود المسموح من المالك" required>
        </div>
        <div class="form-group">
          <label>الاسم (اسم صاحب المحل أو المتجر):</label>
          <input type="text" id="vRegName" class="form-control" placeholder="مثلاً: كريم - سناك النور">
        </div>
        <div class="form-group">
          <label>النمرة (رقم الهاتف / الواتساب ديال مالك المتجر):</label>
          <input type="tel" id="vRegPhone" class="form-control" placeholder="06XXXXXXXX">
        </div>
        <div class="form-group">
          <label>النشاط التجاري اللي كيدير المحل:</label>
          <input type="text" id="vRegActivity" class="form-control" placeholder="مثلاً: طاكوس وعواصر، مواد غذائية...">
        </div>
        <div class="form-group">
          <label>موقع المحل (فين كاين المحل):</label>
          <input type="text" id="vRegLocation" class="form-control" placeholder="الحي، الشارع، المدينة...">
        </div>
        <div class="form-group">
          <label>رمز سري خاص بالمحل (باش يدخل بيه ديما):</label>
          <input type="password" id="vRegPin" class="form-control" placeholder="مثلاً: 5566" inputmode="numeric">
        </div>
        <div id="vRegError" style="color:#dc2626; font-weight:700; font-size:0.86rem; margin-bottom:10px; display:none;"></div>
        <button type="button" class="btn-whatsapp" style="background:#d97706;" onclick="registerVendor()">✅ تسجيل المحل وإرسال الطلب للمالك (200 درهم)</button>
        <button type="button" class="btn-change-pin-link" onclick="openChangePinModal('vendor')">🔑 تغيير كلمة سر محل مسجل</button>
      </div>
    </div>
  </div>

  <!-- نافذة لوحة التحكم الرئيسية -->
  <div id="adminModal" class="modal">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="adminPanelTitle">⚙️ لوحة تحكم المتجر</h3>
        <button type="button" class="close-btn" onclick="closeModal('adminModal')">✕</button>
      </div>

      <div class="account-bar">
        <div>
          <strong id="accName" style="color:#0f766e; font-size:0.9rem;"></strong>
          <div id="accMeta" style="font-size:0.76rem; color:#475569;"></div>
        </div>
        <div style="display:flex; gap:6px; flex-wrap:wrap;">
          <button type="button" class="btn-sm" style="background:#dcfce7; color:#166534;" onclick="syncFromCloud(true)">🔄 مزامنة</button>
          <button type="button" class="btn-sm" style="background:#e0f2fe; color:#0369a1;" onclick="openChangePinModal()">🔑 تغيير كلمة السر</button>
          <button type="button" class="btn-sm" style="background:#fee2e2; color:#b91c1c;" onclick="logoutAccount()">🚪 خروج</button>
        </div>
      </div>

      <div id="storeRequestsAdminSection" style="display:none; margin-bottom:14px;">
        <h4 style="font-size:0.88rem; color:#1d4ed8; margin-bottom:8px;">📩 طلبات وتسجيلات المحلات الجديدة في حساب المالك (<span id="storeRequestsCount">0</span>):</h4>
        <div id="storeRequestsAdminList"></div>
      </div>

      <div id="invitesSettingsSection" class="invites-box" style="display:none;">
        <h4>🎟️ الأرقام المسموحة لفتح محل جديد (اللي غتعطي للزبون):</h4>
        <div style="display:flex; gap:6px; margin-bottom:8px;">
          <input type="text" id="newInviteCodeInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="مثلاً: 06XXXXXXXX أو كود خاص...">
          <button type="button" class="btn-sm" style="background:#1d4ed8; color:#fff; padding:0 12px; white-space:nowrap;" onclick="addAllowedInviteCode()">➕ إضافة</button>
        </div>
        <div id="allowedInvitesList"></div>
      </div>

      <div id="dailyAdSettingsSection" class="ad-settings-box" style="display:none;">
        <h4>📢 الإشهار اليومي (كيطلع فوق الصفحة للزبناء):</h4>
        <div class="form-group" style="display:flex; align-items:center; gap:8px; margin-bottom:8px;">
          <input type="checkbox" id="adEnabledInput" style="width:18px; height:18px; cursor:pointer;">
          <label for="adEnabledInput" style="margin:0; cursor:pointer;">تفعيل الإشهار اليومي للزبناء</label>
        </div>

        <div class="ad-mode-tabs">
          <button type="button" id="adTabExisting" class="ad-mode-tab active" onclick="switchAdMode('existing')">📦 اختيار منتوج موجود</button>
          <button type="button" id="adTabNew" class="ad-mode-tab" onclick="switchAdMode('new')">➕ منتوج جديد للإشهار</button>
        </div>

        <div id="adModeExisting" class="form-group" style="margin-bottom:8px;">
          <label style="font-size:0.8rem;">اختر المنتوج اللي بغيتي دير ليه إشهار:</label>
          <select id="adProductSelect" class="form-control" style="padding:8px; font-size:0.86rem;"></select>
        </div>

        <div id="adModeNew" style="display:none; background:#fff; border:1px solid #fde68a; border-radius:10px; padding:10px; margin-bottom:8px;">
          <div class="wa-grid">
            <div>
              <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">اسم المنتوج الجديد *:</label>
              <input type="text" id="adNewProdName" class="form-control" style="padding:8px; font-size:0.84rem;" placeholder="مثلاً: عرض زيت + دقيق">
            </div>
            <div>
              <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">الثمن (درهم) *:</label>
              <input type="number" id="adNewProdPrice" class="form-control" style="padding:8px; font-size:0.84rem;" placeholder="مثلاً: 50">
            </div>
          </div>
          <div class="wa-grid">
            <div>
              <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">القسم الرئيسي:</label>
              <select id="adNewProdSection" class="form-control" style="padding:7px; font-size:0.82rem;" onchange="populateAdNewCategories()">
                <option value="store">القائمة الرئيسية (المتجر)</option>
                <option value="food">قائمة الماكلة والطعام</option>
              </select>
            </div>
            <div>
              <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">التصنيف الفرعي:</label>
              <select id="adNewProdCategory" class="form-control" style="padding:7px; font-size:0.82rem;"></select>
            </div>
          </div>
          <div class="form-group" style="margin-bottom:6px;">
            <label style="font-size:0.78rem;">📷 صورة المنتوج من الهاتف:</label>
            <input type="file" id="adNewProdImageFile" accept="image/*" class="form-control" style="padding:6px; font-size:0.8rem;" onchange="handleAdImageUpload(event)">
          </div>
          <div class="form-group" style="margin-bottom:0;">
            <input type="text" id="adNewProdImageUrl" class="form-control" style="padding:7px; font-size:0.82rem;" placeholder="أو رابط الصورة (URL)..." oninput="previewAdNewImage(this.value)">
            <img id="adNewImgPreview" class="preview-img" src="" alt="معاينة" style="max-height:110px;">
          </div>
        </div>

        <div class="wa-grid">
          <div>
            <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">عنوان الإشهار:</label>
            <input type="text" id="adTitleInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="🔥 همزة اليوم!">
          </div>
          <div>
            <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">وصف قصير:</label>
            <input type="text" id="adSubtitleInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="عرض خاص ومحدود">
          </div>
        </div>
        <div style="display:flex; gap:8px;">
          <button type="button" class="btn-whatsapp" style="background:#d97706; padding:9px; font-size:0.86rem;" onclick="saveDailyAdSettings()">💾 حفظ ونشر الإشهار اليومي</button>
          <button type="button" class="btn-sm" style="background:#0f172a; color:#fff; padding:0 12px; white-space:nowrap;" onclick="previewDailyAd()">👁️ معاينة</button>
        </div>
      </div>

      <div id="waSettingsSection" class="wa-settings-box" style="display:none;">
        <h4>📞 أرقام واتساب استقبال الطلبات (للمنتوجات الرئيسية):</h4>
        <div class="wa-grid">
          <div>
            <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">🏪 رقم المتجر الرئيسي:</label>
            <input type="tel" id="waStoreInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="0720651500">
          </div>
          <div>
            <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">🍔 رقم قائمة الماكلة:</label>
            <input type="tel" id="waFoodInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="0656756062">
          </div>
        </div>
        <div style="margin-bottom:8px;">
          <label style="font-size:0.78rem; font-weight:700; display:block; margin-bottom:3px;">🥛 رقم مول المحلبة:</label>
          <input type="tel" id="waMahlabaInput" class="form-control" style="padding:8px; font-size:0.86rem;" placeholder="06XXXXXXXX">
        </div>
        <button type="button" class="btn-whatsapp" style="padding:9px; font-size:0.86rem;" onclick="saveWhatsAppNumbers()">💾 حفظ أرقام الواتساب</button>
      </div>

      <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-bottom:12px;">
        <button type="button" class="btn-whatsapp" style="background:#0f766e; font-size:0.88rem; padding:10px;" onclick="openProductEditor()">➕ إضافة منتوج</button>
        <button type="button" class="btn-whatsapp" style="background:#1d4ed8; font-size:0.88rem; padding:10px;" onclick="downloadUpdatedSite()">💾 تحميل الملف المحدث</button>
      </div>

      <div id="complaintsAdminSection" style="display:none; margin-bottom:14px;">
        <h4 style="font-size:0.88rem; color:#b91c1c; margin-bottom:8px;">📩 صندوق شكايات الزبناء الخاص بالمالك (<span id="complaintsCount">0</span>):</h4>
        <div id="complaintsAdminList"></div>
      </div>

      <div id="vendorsSection" style="display:none; margin-bottom:14px;">
        <h4 style="font-size:0.88rem; color:#92400e; margin-bottom:8px;">🏪 المحلات والمشاريع المشاركة (<span id="vendorsCount">0</span>) — الاشتراك: 200 درهم:</h4>
        <div id="vendorsListBox"></div>
      </div>

      <p id="adminHint" style="font-size:0.82rem; color:#64748b; margin-bottom:8px;">تقدر تبدّل الثمن مباشرة فالمربع، أو تضغط "تعديل" لتغيير الصورة من الهاتف أو مسح كود بار:</p>
      <div id="adminProductsList"></div>
    </div>
  </div>

  <!-- نافذة تغيير كلمة السر -->
  <div id="changePinModal" class="modal" style="z-index:260;">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="changePinTitle">🔑 تغيير كلمة السر</h3>
        <button type="button" class="close-btn" onclick="closeModal('changePinModal')">✕</button>
      </div>
      <div id="changePinPhoneGroup" class="form-group" style="display:none;">
        <label>رقم هاتف المحل (النمرة):</label>
        <input type="tel" id="changePinPhoneInput" class="form-control" placeholder="06XXXXXXXX">
      </div>
      <div class="form-group">
        <label>كلمة السر الحالية:</label>
        <input type="password" id="oldPinInput" class="form-control" placeholder="أدخل كلمة السر الحالية" inputmode="numeric">
      </div>
      <div class="form-group">
        <label>كلمة السر الجديدة (اللي غتعقل عليها):</label>
        <input type="password" id="newPinInput" class="form-control" placeholder="أدخل كلمة السر الجديدة" inputmode="numeric">
      </div>
      <div class="form-group">
        <label>تأكيد كلمة السر الجديدة:</label>
        <input type="password" id="confirmPinInput" class="form-control" placeholder="عاود كتب كلمة السر الجديدة" inputmode="numeric">
      </div>
      <div id="changePinError" style="color:#dc2626; font-weight:700; font-size:0.86rem; margin-bottom:10px; display:none;"></div>
      <button type="button" class="btn-whatsapp" style="background:#0f766e;" onclick="saveNewPin()">💾 حفظ كلمة السر الجديدة</button>
    </div>
  </div>

  <!-- نافذة تعديل/إضافة المنتوج -->
  <div id="editorModal" class="modal" style="z-index:250;">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="editorTitle">تعديل المنتوج والصورة</h3>
        <button type="button" class="close-btn" onclick="closeModal('editorModal')">✕</button>
      </div>
      <input type="hidden" id="editId">

      <div class="form-group">
        <label>📊 كود بار المنتوج (Barcode):</label>
        <div style="display:flex; gap:6px;">
          <input type="text" id="editBarcode" class="form-control" placeholder="امسح أو اكتب كود بار...">
          <button type="button" class="btn-sm" style="background:#0f172a; color:#fff; padding:0 12px; white-space:nowrap;" onclick="startBarcodeScanner('editor')">📷 مسح</button>
        </div>
      </div>

      <div class="form-group">
        <label>اسم المنتوج:</label>
        <input type="text" id="editName" class="form-control" placeholder="اسم المنتوج">
      </div>
      <div class="form-group">
        <label>الثمن (بالدرهم):</label>
        <input type="number" id="editPrice" class="form-control" placeholder="مثلاً: 25">
      </div>
      <div class="form-group">
        <label>القسم الرئيسي:</label>
        <select id="editSection" class="form-control" onchange="populateEditorCategories()">
          <option value="store">القائمة الرئيسية (المتجر)</option>
          <option value="food">قائمة الماكلة والطعام</option>
        </select>
      </div>
      <div class="form-group">
        <label>التصنيف الفرعي:</label>
        <select id="editCategory" class="form-control"></select>
      </div>
      <div class="form-group">
        <label>📷 تحميل الصورة من الهاتف مباشرة:</label>
        <input type="file" id="editImageFile" accept="image/*" class="form-control" onchange="handleImageUpload(event)">
      </div>
      <div class="form-group">
        <label>أو رابط الصورة (URL):</label>
        <input type="text" id="editImageUrl" class="form-control" placeholder="https://..." oninput="previewImage(this.value)">
        <img id="editImgPreview" class="preview-img" src="" alt="معاينة الصورة">
      </div>

      <div style="display:flex; gap:8px;">
        <button type="button" class="btn-whatsapp" style="background:#0f766e;" onclick="saveProduct()">💾 حفظ التغييرات</button>
        <button type="button" id="btnDeleteProd" class="btn-whatsapp" style="background:#dc2626; width:auto; padding:12px 16px;" onclick="deleteProduct()">🗑️</button>
      </div>
    </div>
  </div>

  <!-- نافذة كاميرا قارئ كود بار -->
  <div id="scannerModal" class="modal" style="z-index:300;">
    <div class="modal-box">
      <div class="modal-header">
        <h3>📷 مسح كود بار بالكاميرا</h3>
        <button type="button" class="close-btn" onclick="stopBarcodeScanner()">✕</button>
      </div>
      <div id="scannerStatus" class="scanner-status">⏳ جاري تشغيل الكاميرا...</div>
      <div id="barcodeReader"></div>
      <label class="btn-camera-photo">
        📸 افتح كاميرا الهاتف وصوّر كود بار مباشرة
        <input type="file" id="barcodePhotoInput" accept="image/*" capture="environment" style="display:none;" onchange="scanBarcodeFromPhoto(event)">
      </label>
    </div>
  </div>

  <!-- البيانات المدمجة -->
  <script id="allowed-invites-data" type="application/json">[]</script>
  <script id="store-requests-data" type="application/json">[]</script>
  <script id="daily-ad-data" type="application/json">{"enabled":true,"productId":7,"title":"🔥 همزة اليوم!","subtitle":"عرض خاص ومحدود لزبناء Ait Dada"}</script>
  <script id="whatsapp-config-data" type="application/json">{"store":"212720651500","food":"212656756062","mahlaba":"212656756062"}</script>
  <script id="admin-pin-data" type="application/json">"1234"</script>
  <script id="complaints-data" type="application/json">[]</script>
  <script id="vendors-data" type="application/json">[]</script>
  <script id="products-data" type="application/json">
  [
    {"id":1,"barcode":"611100000001","section":"store","category":"المواد الغذائية","name":"زيت المائدة 2 لتر","price":38,"img":"https://images.unsplash.com/photo-1474979266404-7eaacbcd87c5?w=400"},
    {"id":2,"barcode":"611100000002","section":"store","category":"المواد الغذائية","name":"دقيق ممتاز 5 كلغ","price":45,"img":"https://images.unsplash.com/photo-1574323347407-f5e1ad6d020b?w=400"},
    {"id":3,"barcode":"611100000003","section":"store","category":"مواد التنظيف","name":"سائل تنظيف الأرضيات 2 لتر","price":22,"img":"https://images.unsplash.com/photo-1585421514738-01798e348b17?w=400"},
    {"id":4,"barcode":"611100000004","section":"store","category":"مواد التنظيف","name":"مسحوق الغسيل 3 كلغ","price":55,"img":"https://images.unsplash.com/photo-1610557892470-55d9e80c0bce?w=400"},
    {"id":5,"barcode":"611100000005","section":"store","category":"مواد التجميل","name":"شامبو طبيعي للشعر","price":35,"img":"https://images.unsplash.com/photo-1556228720-195a672e8a03?w=400"},
    {"id":6,"barcode":"611100000006","section":"store","category":"مواد التجميل","name":"كريم مرطب للوجه واليدين","price":40,"img":"https://images.unsplash.com/photo-1608248597279-f99d160bfcbc?w=400"},
    {"id":7,"barcode":"","section":"food","category":"طاكوس","name":"طاكوس ميكست كبير","price":35,"img":"https://images.unsplash.com/photo-1626700051175-6818013e1d4f?w=400"},
    {"id":8,"barcode":"","section":"food","category":"ساندويتش","name":"ساندويتش دجاج مشوي","price":25,"img":"https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=400"},
    {"id":9,"barcode":"","section":"food","category":"محلبة","name":"رايب بلدي + مسمن","price":15,"img":"https://images.unsplash.com/photo-1550583724-b2692b85b150?w=400"},
    {"id":10,"barcode":"","section":"food","category":"عواصر وعصير","name":"عصير لافوكا بالفواكه الجافة","price":20,"img":"https://images.unsplash.com/photo-1623065422902-30a2d299bbe4?w=400"},
    {"id":11,"barcode":"","section":"food","category":"عواصر وعصير","name":"عصير البرتقال طبيعي","price":12,"img":"https://images.unsplash.com/photo-1613478223719-2ab802602423?w=400"},
    {"id":12,"barcode":"","section":"food","category":"فواكه جافة","name":"لوز وكركاع مشكل 500غ","price":65,"img":"https://images.unsplash.com/photo-1599599810769-bcde5a160d32?w=400"}
  ]
  </script>

  <script>
    const OWNER_UNLOCK_PHONE = "0641816185";
    let whatsappStoreNumber = "212720651500";
    let whatsappFoodNumber = "212656756062";
    let whatsappMahlabaNumber = "212656756062";
    const QUICK_DELIVERY_FEE = 10;
    const VENDOR_SUBSCRIPTION_FEE = 200;
    let adminPin = "1234";
    let changePinMode = "admin";
    let adMode = "existing";

    // إعدادات الربط السحابي (بدّلهم بمعلومات مشروعك في Supabase)
    const CLOUD_URL = "https://YOUR_PROJECT_ID.supabase.co";
    const CLOUD_ANON_KEY = "YOUR_ANON_KEY";
    const CLOUD_ENABLED = CLOUD_URL.includes("supabase.co") && !CLOUD_ANON_KEY.includes("YOUR_");

    async function cloudRequest(table, method = "GET", body = null, query = "") {
      if (!CLOUD_ENABLED) return null;
      const res = await fetch(`${CLOUD_URL}/rest/v1/${table}${query}`, {
        method,
        headers: {
          "apikey": CLOUD_ANON_KEY,
          "Authorization": `Bearer ${CLOUD_ANON_KEY}`,
          "Content-Type": "application/json",
          "Prefer": method === "POST" ? "resolution=merge-duplicates,return=representation" : "return=representation"
        },
        body: body ? JSON.stringify(body) : null
      });
      if (!res.ok) throw new Error(`${table}: ${res.status}`);
      const txt = await res.text();
      return txt ? JSON.parse(txt) : null;
    }

    async function syncFromCloud(notify = false) {
      if (!CLOUD_ENABLED) {
        if (notify) showToast("ℹ️ السحابة مازال ما مضبوطاش (بدّل CLOUD_URL وCLOUD_ANON_KEY)");
        return;
      }
      try {
        const [remoteProducts, remoteComplaints, remoteRequests] = await Promise.all([
          cloudRequest("products", "GET", null, "?select=*&order=id.asc"),
          cloudRequest("complaints", "GET", null, "?select=*&order=id.desc"),
          cloudRequest("store_requests", "GET", null, "?select=*&order=id.desc")
        ]);
        if (Array.isArray(remoteProducts) && remoteProducts.length) {
          products = remoteProducts.map(p => ({ ...p, ownerId: p.owner_id || p.ownerId || "main" }));
        }
        if (Array.isArray(remoteComplaints)) complaints = remoteComplaints;
        if (Array.isArray(remoteRequests)) storeRequests = remoteRequests;
        saveProductsToLocal();
        renderProducts();
        updateOwnerInboxBadge();
        if (currentUser && currentUser.role === "admin") {
          renderComplaintsForAdmin();
          renderStoreRequestsForAdmin();
          renderAdminList();
          populateAdProductSelect();
        }
        if (notify) showToast("✅ تمت المزامنة مع السحابة");
      } catch (e) {
        if (notify) showToast("⚠️ تعذر الاتصال بالسحابة، تم الإبقاء على النسخة المحلية");
      }
    }

    async function pushComplaintToCloud(complaintObj) {
      if (!CLOUD_ENABLED) return;
      try { await cloudRequest("complaints", "POST", complaintObj); } catch (e) {}
    }

    async function pushStoreRequestToCloud(reqObj) {
      if (!CLOUD_ENABLED) return;
      try { await cloudRequest("store_requests", "POST", reqObj); } catch (e) {}
    }

    async function upsertProductToCloud(prod) {
      if (!CLOUD_ENABLED) return;
      try {
        await cloudRequest("products", "POST", {
          id: prod.id,
          owner_id: prod.ownerId || "main",
          barcode: prod.barcode || "",
          section: prod.section,
          category: prod.category,
          name: prod.name,
          price: prod.price,
          img: prod.img || ""
        });
      } catch (e) {}
    }

    async function deleteProductFromCloud(id) {
      if (!CLOUD_ENABLED) return;
      try { await cloudRequest("products", "DELETE", null, `?id=eq.${id}`); } catch (e) {}
    }

    let dailyAd = {
      enabled: true,
      productId: 7,
      title: "🔥 همزة اليوم!",
      subtitle: "عرض خاص ومحدود لزبناء Ait Dada"
    };

    let allowedInvites = [];
    let storeRequests = [];
    let products = [];
    let vendors = [];
    let complaints = [];
    let cart = [];
    let quickCart = [];
    let currentSection = "store";
    let currentCategory = "الكل";
    let currentUser = null;
    let html5QrCode = null;
    let isScannerRunning = false;
    let scanTarget = "search";

    const CATEGORIES_MAP = {
      store: ["الكل", "المواد الغذائية", "مواد التنظيف", "مواد التجميل"],
      food: ["الكل", "طاكوس", "ساندويتش", "محلبة", "عواصر وعصير", "فواكه جافة"]
    };

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2600);
    }

    function normalizeInviteCode(val) {
      return String(val || "").trim().replace(/\s+/g, "");
    }

    function formatWhatsAppNumber(raw) {
      let digits = String(raw || "").replace(/\D/g, "");
      if (digits.startsWith("00")) digits = digits.slice(2);
      if (digits.startsWith("0") && digits.length === 10) {
        digits = "212" + digits.slice(1);
      }
      return digits;
    }

    function displayLocalPhone(num) {
      const d = String(num || "").replace(/\D/g, "");
      if (d.startsWith("212") && d.length === 12) return "0" + d.slice(3);
      return d;
    }

    function getProductOwnerTarget(item) {
      const ownerId = item.ownerId || "main";
      if (ownerId !== "main") {
        const vendor = vendors.find(v => v.id === ownerId);
        const vendorWa = vendor ? formatWhatsAppNumber(vendor.whatsapp || vendor.phone) : "";
        if (vendorWa && vendorWa.length >= 9) {
          return {
            key: "vendor:" + vendor.id,
            phone: vendorWa,
            ownerName: vendor.name || "مالك المتجر"
          };
        }
      }

      if (item.category === "محلبة") {
        return {
          key: "main:mahlaba",
          phone: whatsappMahlabaNumber || whatsappFoodNumber,
          ownerName: "المحلبة"
        };
      }
      if (item.section === "food") {
        return {
          key: "main:food",
          phone: whatsappFoodNumber,
          ownerName: "قسم الماكلة"
        };
      }
      return {
        key: "main:store",
        phone: whatsappStoreNumber,
        ownerName: "المتجر الرئيسي"
      };
    }

    function initProducts() {
      try {
        const savedInv = localStorage.getItem("aitdada_allowed_invites_v3");
        if (savedInv) allowedInvites = JSON.parse(savedInv);
        else allowedInvites = JSON.parse(document.getElementById("allowed-invites-data").textContent) || [];
      } catch (e) {}
      if (!Array.isArray(allowedInvites)) allowedInvites = [];

      try {
        const savedReq = localStorage.getItem("aitdada_store_requests_v3");
        if (savedReq) storeRequests = JSON.parse(savedReq);
        else storeRequests = JSON.parse(document.getElementById("store-requests-data").textContent) || [];
      } catch (e) {}
      if (!Array.isArray(storeRequests)) storeRequests = [];

      try {
        const savedAd = localStorage.getItem("aitdada_daily_ad_v3");
        if (savedAd) dailyAd = { ...dailyAd, ...JSON.parse(savedAd) };
        else dailyAd = { ...dailyAd, ...JSON.parse(document.getElementById("daily-ad-data").textContent) };
      } catch (e) {}

      try {
        const savedWa = localStorage.getItem("aitdada_wa_config_v3");
        const parsedWa = savedWa ? JSON.parse(savedWa) : JSON.parse(document.getElementById("whatsapp-config-data").textContent);
        if (parsedWa.store) whatsappStoreNumber = parsedWa.store;
        if (parsedWa.food) whatsappFoodNumber = parsedWa.food;
        if (parsedWa.mahlaba) whatsappMahlabaNumber = parsedWa.mahlaba;
      } catch (e) {}

      try {
        const savedPin = localStorage.getItem("aitdada_admin_pin_v3");
        adminPin = savedPin || JSON.parse(document.getElementById("admin-pin-data").textContent) || "1234";
      } catch (e) {}

      try {
        const saved = localStorage.getItem("aitdada_products_v3");
        if (saved) products = JSON.parse(saved);
      } catch (e) {}
      if (!Array.isArray(products) || !products.length) {
        products = JSON.parse(document.getElementById("products-data").textContent);
      }
      products = products.map(p => ({ ...p, ownerId: p.ownerId || "main" }));

      try {
        const savedV = localStorage.getItem("aitdada_vendors_v3");
        if (savedV) vendors = JSON.parse(savedV);
      } catch (e) {}
      if (!Array.isArray(vendors)) {
        vendors = JSON.parse(document.getElementById("vendors-data").textContent);
      }
      vendors = vendors.map(v => ({
        ...v,
        whatsapp: formatWhatsAppNumber(v.whatsapp || v.phone),
        active: typeof v.active === "boolean" ? v.active : true,
        subscriptionFee: v.subscriptionFee || VENDOR_SUBSCRIPTION_FEE
      }));

      try {
        const savedC = localStorage.getItem("aitdada_complaints_v3");
        if (savedC) complaints = JSON.parse(savedC);
        else complaints = JSON.parse(document.getElementById("complaints-data").textContent) || [];
      } catch (e) {}
      if (!Array.isArray(complaints)) complaints = [];
      updateOwnerInboxBadge();
    }

    function saveProductsToLocal() {
      try {
        localStorage.setItem("aitdada_allowed_invites_v3", JSON.stringify(allowedInvites));
        localStorage.setItem("aitdada_store_requests_v3", JSON.stringify(storeRequests));
        localStorage.setItem("aitdada_products_v3", JSON.stringify(products));
        localStorage.setItem("aitdada_vendors_v3", JSON.stringify(vendors));
        localStorage.setItem("aitdada_complaints_v3", JSON.stringify(complaints));
        localStorage.setItem("aitdada_admin_pin_v3", adminPin);
        localStorage.setItem("aitdada_daily_ad_v3", JSON.stringify(dailyAd));
        localStorage.setItem("aitdada_wa_config_v3", JSON.stringify({
          store: whatsappStoreNumber,
          food: whatsappFoodNumber,
          mahlaba: whatsappMahlabaNumber
        }));
      } catch (e) {}
    }

    function toggleStoreRequestForm() {
      const box = document.getElementById("storeRequestFormBox");
      box.style.display = box.style.display === "none" ? "block" : "none";
      document.getElementById("reqError").style.display = "none";
    }

    function sendStoreRequestToOwner() {
      const name = document.getElementById("reqName").value.trim();
      const phone = document.getElementById("reqPhone").value.trim();
      const activity = document.getElementById("reqActivity").value.trim();
      const location = document.getElementById("reqLocation").value.trim();
      const errEl = document.getElementById("reqError");
      errEl.style.display = "none";

      if (!name || !phone || !activity || !location) {
        errEl.textContent = "⚠️ المرجو ملء جميع الخانات باش يوصل طلبك للمالك.";
        errEl.style.display = "block";
        return;
      }

      const reqObj = {
        id: Date.now(),
        type: "طلب كود",
        name, phone, activity, location,
        code: null, unread: true,
        date: new Date().toLocaleString("ar-MA")
      };
      storeRequests.unshift(reqObj);
      saveProductsToLocal();
      pushStoreRequestToCloud(reqObj);
      updateOwnerInboxBadge();

      document.getElementById("reqName").value = "";
      document.getElementById("reqPhone").value = "";
      document.getElementById("reqActivity").value = "";
      document.getElementById("reqLocation").value = "";
      document.getElementById("storeRequestFormBox").style.display = "none";
      showToast("✅ وصل طلبك مباشرة لحساب المالك! غادي يصيفط ليك الكود قريباً.");
    }

    function generateCodeForRequest(reqId) {
      if (!currentUser || currentUser.role !== "admin") return;
      const idx = storeRequests.findIndex(r => r.id === reqId);
      if (idx === -1) return;

      const req = storeRequests[idx];
      const randomCode = req.code || ("AIT-" + Math.floor(1000 + Math.random() * 9000));
      req.code = randomCode;
      req.unread = false;
      if (!allowedInvites.includes(randomCode)) allowedInvites.push(randomCode);

      saveProductsToLocal();
      pushStoreRequestToCloud(req);
      updateOwnerInboxBadge();
      renderAllowedInvites();
      renderStoreRequestsForAdmin();
      showToast("✅ تم توليد الكود وإضافته: " + randomCode);
    }

    function activateVendorFromRequest(vendorId, reqId) {
      if (!currentUser || currentUser.role !== "admin") return;
      const vIdx = vendors.findIndex(v => v.id === vendorId);
      if (vIdx !== -1) {
        vendors[vIdx].active = true;
      }
      const rIdx = storeRequests.findIndex(r => r.id === reqId);
      if (rIdx !== -1) {
        storeRequests[rIdx].unread = false;
        storeRequests[rIdx].activated = true;
        pushStoreRequestToCloud(storeRequests[rIdx]);
      }
      saveProductsToLocal();
      updateOwnerInboxBadge();
      renderVendorsForAdmin();
      renderStoreRequestsForAdmin();
      renderProducts();
      showToast("✅ تم تفعيل المحل الجديد من لوحة التحكم!");
    }

    function copyRequestCode(code) {
      if (navigator.clipboard) {
        navigator.clipboard.writeText(code).then(() => showToast("📋 تم نسخ الكود: " + code));
      } else {
        showToast("الكود هو: " + code);
      }
    }

    function deleteStoreRequest(reqId) {
      storeRequests = storeRequests.filter(r => r.id !== reqId);
      saveProductsToLocal();
      updateOwnerInboxBadge();
      renderStoreRequestsForAdmin();
      showToast("🗑️ تم حذف الطلب");
    }

    function renderStoreRequestsForAdmin() {
      const countEl = document.getElementById("storeRequestsCount");
      const box = document.getElementById("storeRequestsAdminList");
      if (!countEl || !box) return;
      countEl.textContent = storeRequests.length;
      if (!storeRequests.length) {
        box.innerHTML = `<p style="font-size:0.78rem; color:#64748b;">لا توجد طلبات أو تسجيلات محلات جديدة حالياً.</p>`;
        return;
      }
      box.innerHTML = storeRequests.map(r => {
        const isRegistration = r.type === "تسجيل محل جديد";
        const typeBadge = isRegistration
          ? `<span style="background:#d97706;color:#fff;font-size:0.68rem;padding:1px 7px;border-radius:999px;margin-right:4px;">🏪 تسجيل محل جديد (200 درهم)</span>`
          : `<span style="background:#0369a1;color:#fff;font-size:0.68rem;padding:1px 7px;border-radius:999px;margin-right:4px;">🎟️ طلب كود</span>`;

        return `
          <div class="store-req-card ${r.unread ? 'unread' : ''}">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
              <strong style="color:#1e3a8a;">${r.name} ${typeBadge} ${r.unread ? '<span style="background:#2563eb;color:#fff;font-size:0.68rem;padding:1px 6px;border-radius:999px;">جديد</span>' : ''}</strong>
              <button type="button" class="btn-sm" style="background:#fee2e2; color:#b91c1c; padding:3px 8px;" onclick="deleteStoreRequest(${r.id})">🗑️</button>
            </div>
            <div>📞 ${r.phone} • 📦 ${r.activity}</div>
            <div>📍 ${r.location}</div>
            <div style="font-size:0.7rem; color:#64748b; margin-top:2px;">🕒 ${r.date}</div>
            ${r.code ? `
              <div class="code-badge-box">
                <span>🎟️ الكود: <strong>${r.code}</strong></span>
                <button type="button" class="btn-sm" style="background:#16a34a; color:#fff; padding:4px 8px;" onclick="copyRequestCode('${r.code}')">📋 نسخ</button>
              </div>
            ` : ''}
            <div class="complaint-actions">
              ${isRegistration && r.vendorId && !r.activated ? `
                <button type="button" class="btn-sm" style="background:#16a34a; color:#fff;" onclick="activateVendorFromRequest('${r.vendorId}', ${r.id})">✅ تفعيل المحل دابا</button>
              ` : ''}
              ${!r.code ? `
                <button type="button" class="btn-sm" style="background:#1d4ed8; color:#fff;" onclick="generateCodeForRequest(${r.id})">🎟️ توليد كود</button>
              ` : ''}
            </div>
          </div>
        `;
      }).join("");
    }

    function addAllowedInviteCode() {
      if (!currentUser || currentUser.role !== "admin") return;
      const code = normalizeInviteCode(document.getElementById("newInviteCodeInput").value);
      if (!code) return showToast("⚠️ أدخل الرقم أو الكود أولاً");
      if (allowedInvites.includes(code)) return showToast("⚠️ هاد الرقم راه مضاف من قبل");
      allowedInvites.push(code);
      document.getElementById("newInviteCodeInput").value = "";
      saveProductsToLocal();
      renderAllowedInvites();
      showToast("✅ تمت إضافة الرقم المسموح: " + code);
    }

    function deleteAllowedInviteCode(code) {
      if (!currentUser || currentUser.role !== "admin") return;
      allowedInvites = allowedInvites.filter(c => c !== code);
      saveProductsToLocal();
      renderAllowedInvites();
      showToast("🗑️ تم حذف الرقم المسموح");
    }

    function renderAllowedInvites() {
      const box = document.getElementById("allowedInvitesList");
      if (!box) return;
      if (!allowedInvites.length) {
        box.innerHTML = `<p style="font-size:0.78rem; color:#64748b;">مازال ما ضفتي حتى رقم.</p>`;
        return;
      }
      box.innerHTML = allowedInvites.map(code => `
        <span class="invite-chip">
          🎫 ${code}
          <button type="button" class="invite-del-btn" onclick="deleteAllowedInviteCode('${code}')" title="حذف">✕</button>
        </span>
      `).join("");
    }

    function switchAdMode(mode) {
      adMode = mode;
      document.getElementById("adTabExisting").classList.toggle("active", mode === "existing");
      document.getElementById("adTabNew").classList.toggle("active", mode === "new");
      document.getElementById("adModeExisting").style.display = mode === "existing" ? "block" : "none";
      document.getElementById("adModeNew").style.display = mode === "new" ? "block" : "none";
    }

    function populateAdNewCategories() {
      const sec = document.getElementById("adNewProdSection").value;
      const cats = CATEGORIES_MAP[sec].filter(c => c !== "الكل");
      document.getElementById("adNewProdCategory").innerHTML = cats.map(c => `<option value="${c}">${c}</option>`).join("");
    }

    function previewAdNewImage(url) {
      const img = document.getElementById("adNewImgPreview");
      if (url) { img.src = url; img.classList.add("show"); }
      else { img.src = ""; img.classList.remove("show"); }
    }

    function handleAdImageUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(evt) {
        const img = new Image();
        img.onload = function() {
          const canvas = document.createElement("canvas");
          const maxW = 500;
          const scale = Math.min(1, maxW / img.width);
          canvas.width = img.width * scale;
          canvas.height = img.height * scale;
          canvas.getContext("2d").drawImage(img, 0, 0, canvas.width, canvas.height);
          const dataUrl = canvas.toDataURL("image/jpeg", 0.75);
          document.getElementById("adNewProdImageUrl").value = dataUrl;
          previewAdNewImage(dataUrl);
          showToast("📷 تم تحميل صورة الإشهار بنجاح");
        };
        img.src = evt.target.result;
      };
      reader.readAsDataURL(file);
    }

    function showDailyAdPopup(force = false) {
      if (!force && !dailyAd.enabled) return;
      const prod = products.find(p => p.id === Number(dailyAd.productId));
      if (!prod) return;
      if (!force && !isProductVisibleToCustomers(prod)) return;
      document.getElementById("dailyAdImg").src = prod.img || "https://via.placeholder.com/400x250?text=صورة";
      document.getElementById("dailyAdTitle").textContent = dailyAd.title || "🔥 همزة اليوم!";
      document.getElementById("dailyAdSubtitle").textContent = dailyAd.subtitle || "";
      document.getElementById("dailyAdProdName").textContent = prod.name;
      document.getElementById("dailyAdProdPrice").textContent = prod.price + " درهم";
      openModal("dailyAdModal");
    }

    function buyDailyAdProduct() {
      const prod = products.find(p => p.id === Number(dailyAd.productId));
      if (!prod) return;
      addToCart(prod.id);
      closeModal("dailyAdModal");
      openModal("cartModal");
    }

    function populateAdProductSelect() {
      const sel = document.getElementById("adProductSelect");
      if (!sel) return;
      sel.innerHTML = products.map(p => `<option value="${p.id}" ${p.id === Number(dailyAd.productId) ? 'selected' : ''}>${p.name} (${p.price} درهم)</option>`).join("");
    }

    function saveDailyAdSettings() {
      if (!currentUser || currentUser.role !== "admin") return false;
      dailyAd.enabled = document.getElementById("adEnabledInput").checked;
      dailyAd.title = document.getElementById("adTitleInput").value.trim() || "🔥 همزة اليوم!";
      dailyAd.subtitle = document.getElementById("adSubtitleInput").value.trim();

      if (adMode === "new") {
        const name = document.getElementById("adNewProdName").value.trim();
        const price = parseFloat(document.getElementById("adNewProdPrice").value);
        const section = document.getElementById("adNewProdSection").value;
        const category = document.getElementById("adNewProdCategory").value;
        const img = document.getElementById("adNewProdImageUrl").value.trim();
        if (!name || isNaN(price)) return showToast("⚠️ أدخل اسم المنتوج الجديد والثمن أولاً"), false;

        const newId = products.length ? Math.max(...products.map(p => p.id)) + 1 : 1;
        const newProd = { id: newId, ownerId: "main", barcode: "", name, price, section, category, img };
        products.push(newProd);
        dailyAd.productId = newId;
        document.getElementById("adNewProdName").value = "";
        document.getElementById("adNewProdPrice").value = "";
        document.getElementById("adNewProdImageFile").value = "";
        document.getElementById("adNewProdImageUrl").value = "";
        previewAdNewImage("");
        saveProductsToLocal();
        upsertProductToCloud(newProd);
        populateAdProductSelect();
        renderProducts();
        renderAdminList();
        switchAdMode("existing");
        showToast("✅ تزاد المنتوج لصفحتك وتنشر كإشهار يومي!");
        return true;
      } else {
        dailyAd.productId = Number(document.getElementById("adProductSelect").value);
        saveProductsToLocal();
        showToast("✅ تم حفظ إعدادات الإشهار اليومي!");
        return true;
      }
    }

    function previewDailyAd() {
      if (saveDailyAdSettings()) showDailyAdPopup(true);
    }

    function updateOwnerInboxBadge() {
      const badge = document.getElementById("ownerInboxBadge");
      if (!badge) return;
      if (!currentUser || currentUser.role !== "admin") return badge.classList.remove("show");
      const totalUnread = complaints.filter(c => c.unread !== false).length + storeRequests.filter(r => r.unread !== false).length;
      if (totalUnread > 0) {
        badge.textContent = totalUnread;
        badge.classList.add("show");
      } else {
        badge.classList.remove("show");
      }
    }

    function openComplaintModal() {
      document.getElementById("compName").value = "";
      document.getElementById("compPhone").value = "";
      document.getElementById("compMsg").value = "";
      document.getElementById("compError").style.display = "none";
      openModal("complaintModal");
    }

    function sendComplaint() {
      const type = document.getElementById("compType").value;
      const name = document.getElementById("compName").value.trim();
      const phone = document.getElementById("compPhone").value.trim();
      const message = document.getElementById("compMsg").value.trim();
      const errEl = document.getElementById("compError");
      errEl.style.display = "none";

      if (!name || !phone || !message) {
        errEl.textContent = "⚠️ ضروري تكتب الاسم، رقم الهاتف، وتشرح المشكل قبل الإرسال.";
        errEl.style.display = "block";
        return;
      }

      const compObj = { id: Date.now(), type, name, phone, message, unread: true, date: new Date().toLocaleString("ar-MA") };
      complaints.unshift(compObj);
      saveProductsToLocal();
      pushComplaintToCloud(compObj);
      updateOwnerInboxBadge();
      closeModal("complaintModal");
      showToast("✅ وصلات شكايتك مباشرة لحساب المالك، غادي يتواصل معاك قريباً!");
    }

    function renderComplaintsForAdmin() {
      document.getElementById("complaintsCount").textContent = complaints.length;
      const box = document.getElementById("complaintsAdminList");
      if (!complaints.length) {
        box.innerHTML = `<p style="font-size:0.78rem; color:#64748b;">لا توجد أي شكايات حالياً.</p>`;
        return;
      }
      box.innerHTML = complaints.map(c => {
        const waCustomer = formatWhatsAppNumber(c.phone);
        const replyText = encodeURIComponent(`السلام عليكم ${c.name}، معاك مالك Ait Dada بخصوص الشكاية ديالك (${c.type}) باش نحلّو المشكل معاك.`);
        return `
          <div class="complaint-card ${c.unread ? 'unread' : ''}">
            <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
              <strong style="color:#b91c1c;">📌 ${c.type} ${c.unread ? '<span style="background:#dc2626;color:#fff;font-size:0.68rem;padding:1px 6px;border-radius:999px;">جديد</span>' : ''}</strong>
              <button type="button" class="btn-sm" style="background:#fee2e2; color:#b91c1c; padding:3px 8px;" onclick="deleteComplaint(${c.id})">🗑️ حذف</button>
            </div>
            <div>👤 <strong>${c.name}</strong> ${c.phone ? `• 📞 ${c.phone}` : ''}</div>
            <div style="margin-top:4px; color:#1e293b;">${c.message}</div>
            <div style="font-size:0.7rem; color:#64748b; margin-top:3px;">🕒 ${c.date}</div>
            ${c.phone ? `
              <div class="complaint-actions">
                <a class="btn-sm" style="background:#16a34a; color:#fff;" href="https://wa.me/${waCustomer}?text=${replyText}" target="_blank">📲 تواصل فواتساب</a>
                <a class="btn-sm" style="background:#0369a1; color:#fff;" href="tel:${c.phone}">📞 اتصال</a>
              </div>
            ` : ''}
          </div>
        `;
      }).join("");
    }

    function deleteComplaint(id) {
      complaints = complaints.filter(c => c.id !== id);
      saveProductsToLocal();
      updateOwnerInboxBadge();
      renderComplaintsForAdmin();
      showToast("🗑️ تم حذف الشكاية");
    }

    function saveWhatsAppNumbers() {
      if (!currentUser || currentUser.role !== "admin") return;
      const storeVal = formatWhatsAppNumber(document.getElementById("waStoreInput").value);
      const foodVal = formatWhatsAppNumber(document.getElementById("waFoodInput").value);
      const mahlabaVal = formatWhatsAppNumber(document.getElementById("waMahlabaInput").value);
      if (storeVal.length < 9 || foodVal.length < 9 || mahlabaVal.length < 9) return showToast("⚠️ أدخل أرقام هاتف صحيحة");

      whatsappStoreNumber = storeVal;
      whatsappFoodNumber = foodVal;
      whatsappMahlabaNumber = mahlabaVal;
      currentUser.phone = displayLocalPhone(whatsappStoreNumber);
      document.getElementById("accMeta").textContent = "📞 " + currentUser.phone + " • " + currentUser.activity + " • 📍 " + currentUser.location;
      saveProductsToLocal();
      showToast("✅ تم حفظ أرقام الواتساب بنجاح!");
    }

    function getOwnerName(ownerId) {
      if (!ownerId || ownerId === "main") return "Ait Dada (المالك)";
      const v = vendors.find(x => x.id === ownerId);
      return v ? v.name : "محل مشارك";
    }

    function isProductVisibleToCustomers(p) {
      if (!p.ownerId || p.ownerId === "main") return true;
      const v = vendors.find(x => x.id === p.ownerId);
      return v ? v.active === true : true;
    }

    function canManageProduct(p) {
      if (!currentUser) return false;
      if (currentUser.role === "admin") return true;
      return p.ownerId === currentUser.id;
    }

    function switchSection(sec) {
      currentSection = sec;
      currentCategory = "الكل";
      document.getElementById("tab-store").className = "nav-tab" + (sec === "store" ? " active-store" : "");
      document.getElementById("tab-food").className = "nav-tab" + (sec === "food" ? " active-food" : "");
      document.getElementById("mainContainer").className = "container" + (sec === "food" ? " food-mode" : "");
      renderCategories();
      renderProducts();
    }

    function renderCategories() {
      document.getElementById("categoriesBar").innerHTML = CATEGORIES_MAP[currentSection].map(cat => `
        <button type="button" class="cat-btn ${cat === currentCategory ? 'active' : ''}" onclick="selectCategory('${cat}')">${cat}</button>
      `).join("");
    }

    function selectCategory(cat) {
      currentCategory = cat;
      renderCategories();
      renderProducts();
    }

    function renderProducts() {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const filtered = products.filter(p => {
        if (!isProductVisibleToCustomers(p)) return false;
        const matchSec = q ? true : p.section === currentSection;
        const matchCat = q ? true : (currentCategory === "الكل" || p.category === currentCategory);
        const matchQ = !q || p.name.toLowerCase().includes(q) || p.category.toLowerCase().includes(q) || (p.barcode && p.barcode.toLowerCase().includes(q));
        return matchSec && matchCat && matchQ;
      });

      const grid = document.getElementById("productsGrid");
      if (!filtered.length) {
        grid.innerHTML = `<p style="grid-column:1/-1; text-align:center; padding:30px; color:#64748b;">لا توجد منتوجات مطابقة.</p>`;
        return;
      }

      grid.innerHTML = filtered.map(p => `
        <div class="card">
          <div class="card-img-wrap">
            <img src="${p.img || 'https://via.placeholder.com/300x200?text=صورة'}" alt="${p.name}">
            <span class="badge">${p.category}</span>
          </div>
          <div class="card-body">
            <div>
              <div class="card-title">${p.name}</div>
              ${p.barcode ? `<div class="barcode-tag">📊 ${p.barcode}</div>` : ''}
              <div class="card-price">${p.price} درهم</div>
            </div>
            <div>
              <button type="button" class="btn-add" onclick="addToCart(${p.id}, event)">➕ أضف للسلة</button>
              ${canManageProduct(p) ? `<button type="button" class="btn-edit-prod" onclick="openProductEditor(${p.id})">✏️ تعديل / تغيير الصورة</button>` : ''}
            </div>
          </div>
        </div>
      `).join("");
    }

    function openQuickOrderModal() {
      document.getElementById("quickSearchInput").value = "";
      document.getElementById("quickOrderError").style.display = "none";
      renderQuickSearchResults();
      renderQuickSelectedList();
      openModal("quickModal");
    }

    function renderQuickSearchResults() {
      const q = document.getElementById("quickSearchInput").value.trim().toLowerCase();
      const box = document.getElementById("quickSearchResults");
      const matches = products.filter(p => isProductVisibleToCustomers(p) && (!q || p.name.toLowerCase().includes(q) || p.category.toLowerCase().includes(q) || (p.barcode && p.barcode.toLowerCase().includes(q))));
      if (!matches.length) return box.innerHTML = `<p style="text-align:center; color:#64748b; padding:12px; font-size:0.84rem;">ما لقيناش هاد المنتوج.</p>`;
      box.innerHTML = matches.map(p => `
        <div class="quick-res-item">
          <img src="${p.img || 'https://via.placeholder.com/60'}" alt="">
          <div class="quick-res-info">
            <div class="quick-res-name">${p.name}</div>
            <div class="quick-res-price">${p.price} درهم • ${p.category}</div>
          </div>
          <button type="button" class="btn-sm" style="background:#0f766e; color:#fff;" onclick="addToQuickCart(${p.id})">➕ أضف</button>
        </div>
      `).join("");
    }

    function addToQuickCart(id) {
      const prod = products.find(p => p.id === id);
      if (!prod) return;
      const existing = quickCart.find(i => i.id === id);
      if (existing) existing.qty++;
      else quickCart.push({ ...prod, qty: 1 });
      renderQuickSelectedList();
      showToast("✅ تزاد للطلب السريع: " + prod.name);
    }

    function changeQuickQty(id, delta) {
      const item = quickCart.find(i => i.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) quickCart = quickCart.filter(i => i.id !== id);
      renderQuickSelectedList();
    }

    function renderQuickSelectedList() {
      const listEl = document.getElementById("quickSelectedList");
      const subtotal = quickCart.reduce((s, i) => s + (i.price * i.qty), 0);
      document.getElementById("quickSubtotal").textContent = subtotal + " درهم";
      document.getElementById("quickGrandTotal").textContent = (subtotal + QUICK_DELIVERY_FEE) + " درهم";
      if (!quickCart.length) return listEl.innerHTML = "";
      listEl.innerHTML = `
        <div style="font-weight:800; font-size:0.84rem; margin-bottom:4px; color:#0f766e;">📦 المنتوجات المختارة:</div>
        ${quickCart.map(i => `
          <div class="cart-item" style="padding:7px 0;">
            <div>
              <strong style="font-size:0.86rem;">${i.name}</strong>
              <div style="font-size:0.78rem; color:#64748b;">${i.price} درهم × ${i.qty} = ${i.price * i.qty} درهم</div>
            </div>
            <div class="qty-controls">
              <button type="button" class="qty-btn" onclick="changeQuickQty(${i.id}, -1)">-</button>
              <strong>${i.qty}</strong>
              <button type="button" class="qty-btn" onclick="changeQuickQty(${i.id}, 1)">+</button>
            </div>
          </div>
        `).join("")}
      `;
    }

    function setScannerStatus(msg, isError = false) {
      const el = document.getElementById("scannerStatus");
      el.textContent = msg;
      el.style.background = isError ? "#fee2e2" : "#dcfce7";
      el.style.color = isError ? "#991b1b" : "#166534";
    }

    function onBarcodeSuccess(decodedText) {
      if (navigator.vibrate) navigator.vibrate(100);
      stopBarcodeScanner();
      if (scanTarget === "editor") {
        document.getElementById("editBarcode").value = decodedText;
        showToast("✅ تم التقاط كود بار: " + decodedText);
      } else {
        document.getElementById("searchInput").value = decodedText;
        renderProducts();
        showToast("🔍 نتيجة كود بار: " + decodedText);
      }
    }

    async function startBarcodeScanner(target) {
      scanTarget = target;
      document.getElementById("barcodePhotoInput").value = "";
      openModal("scannerModal");
      setScannerStatus("⏳ جاري فتح الكاميرا...");
      if (typeof Html5Qrcode === "undefined") return setScannerStatus("⚠️ تأكد من الاتصال بالإنترنت.", true);
      if (!window.isSecureContext && location.hostname !== "localhost" && location.hostname !== "127.0.0.1") {
        return setScannerStatus("⚠️ البث المباشر للكاميرا يحتاج HTTPS. استعمل زر التصوير 📸", true);
      }
      setTimeout(async () => {
        try {
          if (html5QrCode && isScannerRunning) { await html5QrCode.stop(); isScannerRunning = false; }
          document.getElementById("barcodeReader").innerHTML = "";
          html5QrCode = new Html5Qrcode("barcodeReader");
          const config = { fps: 10, qrbox: { width: 250, height: 140 }, aspectRatio: 1.333 };
          try {
            await html5QrCode.start({ facingMode: "environment" }, config, onBarcodeSuccess, () => {});
            isScannerRunning = true;
            setScannerStatus("✅ الكاميرا شغالة — وجّهها نحو كود بار المنتوج");
          } catch (err1) {
            const cameras = await Html5Qrcode.getCameras();
            const backCam = cameras.find(c => /back|rear|environment/i.test(c.label)) || cameras[cameras.length - 1];
            await html5QrCode.start(backCam.id, config, onBarcodeSuccess, () => {});
            isScannerRunning = true;
            setScannerStatus("✅ الكاميرا شغالة — وجّهها نحو كود بار المنتوج");
          }
        } catch (err) {
          setScannerStatus("⚠️ تعذر فتح البث المباشر، استعمل زر التصوير 📸", true);
        }
      }, 250);
    }

    async function stopBarcodeScanner() {
      closeModal("scannerModal");
      if (html5QrCode && isScannerRunning) {
        try { await html5QrCode.stop(); html5QrCode.clear(); } catch (e) {}
        isScannerRunning = false;
      }
    }

    async function scanBarcodeFromPhoto(e) {
      const file = e.target.files[0];
      if (!file || typeof Html5Qrcode === "undefined") return;
      setScannerStatus("⏳ جاري قراءة كود بار من الصورة...");
      try {
        const tempScanner = new Html5Qrcode("barcodeReader");
        const decodedText = await tempScanner.scanFile(file, true);
        onBarcodeSuccess(decodedText);
      } catch (err) {
        setScannerStatus("❌ لم يتم العثور على كود بار واضح في الصورة.", true);
      }
    }

    function flyToSideCart(ev) {
      const cartBtn = document.getElementById("sideCartBtn");
      if (ev && ev.currentTarget && cartBtn) {
        const start = ev.currentTarget.getBoundingClientRect();
        const end = cartBtn.getBoundingClientRect();
        const dot = document.createElement("div");
        dot.className = "fly-dot";
        dot.textContent = "+1 🛒";
        dot.style.left = (start.left + start.width / 2 - 20) + "px";
        dot.style.top = start.top + "px";
        document.body.appendChild(dot);
        requestAnimationFrame(() => {
          dot.style.left = (end.left + end.width / 2 - 12) + "px";
          dot.style.top = (end.top + end.height / 2 - 12) + "px";
          dot.style.opacity = "0.2";
          dot.style.transform = "scale(0.5)";
        });
        setTimeout(() => dot.remove(), 580);
      }
      if (cartBtn) {
        cartBtn.classList.remove("bump");
        void cartBtn.offsetWidth;
        cartBtn.classList.add("bump");
      }
    }

    function addToCart(id, ev) {
      const prod = products.find(p => p.id === id);
      if (!prod) return;
      const existing = cart.find(i => i.id === id);
      if (existing) existing.qty++;
      else cart.push({ ...prod, qty: 1 });
      updateCartUI();
      flyToSideCart(ev);
      showToast("✅ طلع للسلة: " + prod.name);
    }

    function changeQty(id, delta) {
      const item = cart.find(i => i.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) cart = cart.filter(i => i.id !== id);
      updateCartUI();
    }

    function updateCartUI() {
      const count = cart.reduce((s, i) => s + i.qty, 0);
      const total = cart.reduce((s, i) => s + (i.price * i.qty), 0);
      document.getElementById("cartCount").textContent = count;
      document.getElementById("cartTotalModal").textContent = total + " درهم";
      const list = document.getElementById("cartItemsList");
      if (!cart.length) return list.innerHTML = `<p style="text-align:center; color:#64748b; padding:16px;">السلة فارغة حالياً.</p>`;
      list.innerHTML = cart.map(i => `
        <div class="cart-item">
          <div>
            <strong>${i.name}</strong>
            <div style="font-size:0.84rem; color:#64748b;">${i.price} درهم × ${i.qty} = ${i.price * i.qty} درهم</div>
          </div>
          <div class="qty-controls">
            <button type="button" class="qty-btn" onclick="changeQty(${i.id}, -1)">-</button>
            <strong>${i.qty}</strong>
            <button type="button" class="qty-btn" onclick="changeQty(${i.id}, 1)">+</button>
          </div>
        </div>
      `).join("");
    }

    function sendCartToWhatsApp() {
      const errEl = document.getElementById("cartOrderError");
      errEl.style.display = "none";

      if (!cart.length) {
        errEl.textContent = "⚠️ السلة فارغة! أضف منتوجات أولاً.";
        errEl.style.display = "block";
        return;
      }

      const name = document.getElementById("custName").value.trim();
      if (!name) {
        errEl.textContent = "⛔ ممنوع إرسال الطلب! ضروري تكتب الاسم الكامل ديالك.";
        errEl.style.display = "block";
        document.getElementById("custName").focus();
        return;
      }

      const groups = new Map();
      cart.forEach(item => {
        const target = getProductOwnerTarget(item);
        if (!groups.has(target.key)) {
          groups.set(target.key, { ...target, items: [] });
        }
        groups.get(target.key).items.push(item);
      });

      const groupList = Array.from(groups.values());
      groupList.forEach((grp, idx) => {
        const subtotal = grp.items.reduce((s, i) => s + (i.price * i.qty), 0);
        let msg = `السلام عليكم (${grp.ownerName})، طلب جديد من الموقع 🛒\n👤 الاسم: ${name}\n\n📦 *المنتوجات المطلوبة:*\n`;
        grp.items.forEach(i => { msg += `- ${i.name} (×${i.qty}) = ${i.price * i.qty} درهم\n`; });
        msg += `\n💰 *المجموع: ${subtotal} درهم*`;
        const url = `https://wa.me/${grp.phone}?text=${encodeURIComponent(msg)}`;
        setTimeout(() => window.open(url, "_blank"), idx * 500);
      });

      if (groupList.length > 1) {
        showToast(`📲 تم تجهيز ${groupList.length} رسائل واتساب حسب مالك كل متجر`);
      } else {
        showToast(`📲 تم توجيه الطلب لصاحب المتجر: ${groupList[0].ownerName}`);
      }
    }

    function sendQuickToWhatsApp() {
      const errEl = document.getElementById("quickOrderError");
      errEl.style.display = "none";

      if (!quickCart.length) {
        errEl.textContent = "⛔ ضروري تختار منتوجات من البحث أولاً.";
        errEl.style.display = "block";
        return;
      }

      const name = document.getElementById("quickName").value.trim();
      if (!name) {
        errEl.textContent = "⛔ ممنوع إرسال الطلب! ضروري تكتب الاسم الكامل ديالك.";
        errEl.style.display = "block";
        document.getElementById("quickName").focus();
        return;
      }

      const groups = new Map();
      quickCart.forEach(item => {
        const target = getProductOwnerTarget(item);
        if (!groups.has(target.key)) {
          groups.set(target.key, { ...target, items: [] });
        }
        groups.get(target.key).items.push(item);
      });

      const groupList = Array.from(groups.values());
      groupList.forEach((grp, idx) => {
        const subtotal = grp.items.reduce((s, i) => s + (i.price * i.qty), 0);
        const grandTotal = subtotal + QUICK_DELIVERY_FEE;
        let msg = `⚡ *طلب سريع من الموقع (${grp.ownerName})*\n👤 الاسم: ${name}\n\n📦 *المنتوجات:*\n`;
        grp.items.forEach(i => { msg += `- ${i.name} (×${i.qty}) = ${i.price * i.qty} درهم\n`; });
        msg += `\n🚚 *التوصيل السريع (Livraison): ${QUICK_DELIVERY_FEE} دراهم*\n💰 *المجموع الكلي مع التوصيل: ${grandTotal} درهم*`;
        const url = `https://wa.me/${grp.phone}?text=${encodeURIComponent(msg)}`;
        setTimeout(() => window.open(url, "_blank"), idx * 500);
      });

      if (groupList.length > 1) {
        showToast(`📲 تم تجهيز ${groupList.length} رسائل واتساب حسب مالك كل متجر`);
      } else {
        showToast(`📲 تم توجيه الطلب السريع لصاحب المتجر: ${groupList[0].ownerName}`);
      }
    }

    function switchGateTab(tab) {
      ["admin", "vlogin", "vreg"].forEach(t => {
        document.getElementById("gtab-" + t).classList.toggle("active", t === tab);
        document.getElementById("gpane-" + t).classList.toggle("active", t === tab);
      });
      document.getElementById("pinError").style.display = "none";
      document.getElementById("vLoginError").style.display = "none";
      document.getElementById("vRegError").style.display = "none";
    }

    function checkOwnerPhoneUnlock(val) {
      const cleaned = String(val || "").replace(/\D/g, "");
      const adminTab = document.getElementById("gtab-admin");
      const tabsBar = document.getElementById("gateTabsBar");
      if (cleaned === OWNER_UNLOCK_PHONE) {
        adminTab.style.display = "block";
        tabsBar.classList.add("owner-unlocked");
        switchGateTab("admin");
        document.getElementById("pinInput").focus();
      } else {
        adminTab.style.display = "none";
        tabsBar.classList.remove("owner-unlocked");
      }
    }

    function openAdminGate() {
      if (currentUser) return openControlPanel();
      document.getElementById("pinInput").value = "";
      document.getElementById("vLoginPhone").value = "";
      document.getElementById("vLoginPin").value = "";
      document.getElementById("vRegInviteCode").value = "";
      document.getElementById("gtab-admin").style.display = "none";
      document.getElementById("gateTabsBar").classList.remove("owner-unlocked");
      switchGateTab("vlogin");
      openModal("pinModal");
    }

    function verifyAdminPin() {
      if (document.getElementById("pinInput").value.trim() === adminPin) {
        currentUser = {
          id: "main", role: "admin", name: "Ait Dada (المدير)",
          phone: displayLocalPhone(whatsappStoreNumber), activity: "جميع الأقسام", location: "المتجر الرئيسي"
        };
        closeModal("pinModal");
        updateOwnerInboxBadge();
        renderProducts();
        openControlPanel();
        syncFromCloud(false);
        showToast("✅ تم فتح لوحة التحكم");
      } else {
        document.getElementById("pinError").style.display = "block";
      }
    }

    function registerVendor() {
      const inviteCode = normalizeInviteCode(document.getElementById("vRegInviteCode").value);
      const name = document.getElementById("vRegName").value.trim();
      const phone = document.getElementById("vRegPhone").value.trim();
      const activity = document.getElementById("vRegActivity").value.trim();
      const location = document.getElementById("vRegLocation").value.trim();
      const pin = document.getElementById("vRegPin").value.trim();
      const errEl = document.getElementById("vRegError");

      if (!inviteCode || !allowedInvites.includes(inviteCode)) {
        errEl.textContent = "⛔ ممنوع فتح محل جديد! خاصك الرقم/الكود اللي عطاه ليك المالك باش تدخل.";
        errEl.style.display = "block";
        return;
      }
      if (!name || !phone || !activity || !location || !pin) {
        errEl.textContent = "⚠️ المرجو ملء جميع الخانات.";
        errEl.style.display = "block";
        return;
      }
      if (vendors.some(v => v.phone === phone)) {
        errEl.textContent = "⚠️ هاد النمرة مسجلة من قبل!";
        errEl.style.display = "block";
        return;
      }

      const vendorWa = formatWhatsAppNumber(phone);
      const vendorId = "v_" + Date.now();
      const newVendor = {
        id: vendorId,
        role: "vendor",
        name, phone, whatsapp: vendorWa,
        activity, location, pin, inviteCode,
        active: false, subscriptionFee: VENDOR_SUBSCRIPTION_FEE
      };
      vendors.push(newVendor);
      allowedInvites = allowedInvites.filter(c => c !== inviteCode);

      const reqObj = {
        id: Date.now() + 1,
        vendorId,
        type: "تسجيل محل جديد",
        name,
        phone,
        activity,
        location,
        code: inviteCode,
        activated: false,
        unread: true,
        date: new Date().toLocaleString("ar-MA")
      };
      storeRequests.unshift(reqObj);

      saveProductsToLocal();
      pushStoreRequestToCloud(reqObj);
      updateOwnerInboxBadge();

      document.getElementById("vRegInviteCode").value = "";
      document.getElementById("vRegName").value = "";
      document.getElementById("vRegPhone").value = "";
      document.getElementById("vRegActivity").value = "";
      document.getElementById("vRegLocation").value = "";
      document.getElementById("vRegPin").value = "";
      errEl.style.display = "none";

      closeModal("pinModal");
      showToast("✅ تم إرسال تسجيل المحل مباشرة لحساب المالك في لوحة التحكم (اشتراك 200 درهم)");
    }

    function loginVendor() {
      const phone = document.getElementById("vLoginPhone").value.trim();
      const pin = document.getElementById("vLoginPin").value.trim();
      const errEl = document.getElementById("vLoginError");

      if (phone.replace(/\D/g, "") === OWNER_UNLOCK_PHONE && pin === adminPin) {
        document.getElementById("pinInput").value = pin;
        verifyAdminPin();
        return;
      }
      const found = vendors.find(v => v.phone === phone && v.pin === pin);
      if (!found) {
        errEl.textContent = "❌ النمرة أو الرمز السري غير صحيح!";
        errEl.style.display = "block";
        return;
      }
      if (!found.active) {
        errEl.textContent = "⛔ حساب محلك متوقف أو مازال في انتظار التفعيل من طرف المالك (اشتراك 200 درهم).";
        errEl.style.display = "block";
        return;
      }
      currentUser = { ...found, role: "vendor" };
      closeModal("pinModal");
      updateOwnerInboxBadge();
      renderProducts();
      openControlPanel();
      showToast("✅ مرحباً بك: " + found.name);
    }

    function toggleVendorStatus(vendorId) {
      if (!currentUser || currentUser.role !== "admin") return;
      const idx = vendors.findIndex(v => v.id === vendorId);
      if (idx === -1) return;
      vendors[idx].active = !vendors[idx].active;
      saveProductsToLocal();
      renderVendorsForAdmin();
      renderProducts();
      showToast(vendors[idx].active ? "✅ تم تفعيل المحل" : "⏸️ تم توقيف المحل");
    }

    function deleteVendor(vendorId) {
      if (!currentUser || currentUser.role !== "admin") return;
      const vendor = vendors.find(v => v.id === vendorId);
      if (!vendor) return;

      const keptCount = products.filter(p => p.ownerId === vendorId).length;
      if (!confirm(`واش متأكد بغيتي تمسح المتجر "${vendor.name}"؟\nالمنتوجات ديالو (${keptCount}) غادي يبقاو كيما هما ويتحوّلو لحساب المالك.`)) {
        return;
      }

      products = products.map(p => p.ownerId === vendorId ? { ...p, ownerId: "main" } : p);
      vendors = vendors.filter(v => v.id !== vendorId);

      saveProductsToLocal();
      products.filter(p => p.ownerId === "main").forEach(p => upsertProductToCloud(p));
      renderVendorsForAdmin();
      renderAdminList();
      renderProducts();
      populateAdProductSelect();
      showToast(`🗑️ تم حذف المتجر "${vendor.name}" وبقاو ${keptCount} منتوج كيما هما`);
    }

    function renderVendorsForAdmin() {
      document.getElementById("vendorsCount").textContent = vendors.length;
      const vBox = document.getElementById("vendorsListBox");
      if (!vendors.length) return vBox.innerHTML = `<p style="font-size:0.78rem; color:#64748b;">مازال ما تسجل حتى محل مشارك.</p>`;

      vBox.innerHTML = vendors.map(v => {
        const vProds = products.filter(p => p.ownerId === v.id);
        const prodsHtml = vProds.length ? vProds.map(p => `
          <div class="vendor-prod-mini">
            <img src="${p.img || 'https://via.placeholder.com/60'}" alt="">
            <div class="admin-prod-info">
              <div class="admin-prod-name">${p.name}</div>
              <div style="font-size:0.72rem; color:#64748b;">${p.category}</div>
            </div>
            <input type="number" class="price-quick-input" value="${p.price}" onchange="quickUpdatePrice(${p.id}, this.value)">
            <button type="button" class="btn-sm" style="background:#f59e0b; color:#0f172a; padding:5px 8px;" onclick="openProductEditor(${p.id})">✏️ تعديل</button>
          </div>
        `).join("") : `<div style="font-size:0.76rem; color:#64748b; margin-top:4px;">مازال ما حط حتى منتوج.</div>`;

        return `
          <div class="vendor-card ${v.active ? '' : 'stopped'}">
            <div>
              <strong>🏪 ${v.name}</strong>
              <span class="vendor-status-badge ${v.active ? 'status-active' : 'status-stopped'}">${v.active ? '✅ خدام (مفعّل)' : '⛔ متوقف'}</span>
            </div>
            <div>📞 واتساب الطلبات: ${v.phone} | 💰 الاشتراك: ${v.subscriptionFee || VENDOR_SUBSCRIPTION_FEE} درهم</div>
            <div>النشاط: ${v.activity} | 📍 ${v.location}</div>
            <div class="vendor-actions">
              <button type="button" class="btn-sm" style="background:${v.active ? '#dc2626' : '#16a34a'}; color:#fff;" onclick="toggleVendorStatus('${v.id}')">${v.active ? '⏸️ توقيف المحل' : '▶️ تفعيل (خليه يخدم)'}</button>
              <button type="button" class="btn-sm" style="background:#7f1d1d; color:#fff;" onclick="deleteVendor('${v.id}')">🗑️ حذف المتجر (إبقاء المنتوجات)</button>
            </div>
            <div class="vendor-prods-box">
              <strong style="font-size:0.78rem; color:#0f766e;">📦 المنتوجات اللي حط هاد المحل (${vProds.length}):</strong>
              ${prodsHtml}
            </div>
          </div>
        `;
      }).join("");
    }

    function openChangePinModal(forcedMode = null) {
      changePinMode = forcedMode || (currentUser ? currentUser.role : "admin");
      const phoneGroup = document.getElementById("changePinPhoneGroup");
      const titleEl = document.getElementById("changePinTitle");
      if (changePinMode === "vendor" && !currentUser) {
        phoneGroup.style.display = "block";
        document.getElementById("changePinPhoneInput").value = document.getElementById("vLoginPhone").value.trim();
        titleEl.textContent = "🔑 تغيير كلمة سر المحل";
      } else {
        phoneGroup.style.display = "none";
        titleEl.textContent = changePinMode === "admin" ? "🔑 تغيير كلمة سر المالك" : "🔑 تغيير كلمة سر المحل";
      }
      document.getElementById("oldPinInput").value = "";
      document.getElementById("newPinInput").value = "";
      document.getElementById("confirmPinInput").value = "";
      document.getElementById("changePinError").style.display = "none";
      openModal("changePinModal");
    }

    function saveNewPin() {
      const oldPin = document.getElementById("oldPinInput").value.trim();
      const newPin = document.getElementById("newPinInput").value.trim();
      const confirmPin = document.getElementById("confirmPinInput").value.trim();
      const errEl = document.getElementById("changePinError");
      if (!oldPin || !newPin || !confirmPin) return errEl.textContent = "⚠️ المرجو ملء جميع الخانات.", errEl.style.display = "block";
      if (newPin !== confirmPin) return errEl.textContent = "⚠️ كلمة السر الجديدة وتأكيدها غير متطابقين.", errEl.style.display = "block";

      if (changePinMode === "admin") {
        if (oldPin !== adminPin) return errEl.textContent = "❌ كلمة السر الحالية غير صحيحة!", errEl.style.display = "block";
        adminPin = newPin;
      } else {
        let idx = currentUser && currentUser.role === "vendor"
          ? vendors.findIndex(v => v.id === currentUser.id)
          : vendors.findIndex(v => v.phone === document.getElementById("changePinPhoneInput").value.trim());
        if (idx === -1 || vendors[idx].pin !== oldPin) return errEl.textContent = "❌ رقم الهاتف أو كلمة السر الحالية غير صحيحة!", errEl.style.display = "block";
        vendors[idx].pin = newPin;
        if (currentUser && currentUser.id === vendors[idx].id) currentUser.pin = newPin;
      }
      saveProductsToLocal();
      closeModal("changePinModal");
      showToast("✅ تم تغيير كلمة السر بنجاح!");
    }

    function logoutAccount() {
      currentUser = null;
      closeModal("adminModal");
      updateOwnerInboxBadge();
      renderProducts();
      showToast("🚪 تم تسجيل الخروج");
    }

    function openControlPanel() {
      document.getElementById("adminPanelTitle").textContent = currentUser.role === "admin" ? "⚙️ لوحة تحكم المتجر" : "🏪 متجر: " + currentUser.name;
      document.getElementById("accName").textContent = (currentUser.role === "admin" ? "👑 " : "🏪 ") + currentUser.name;
      document.getElementById("accMeta").textContent = "📞 " + currentUser.phone + " • " + currentUser.activity + " • 📍 " + currentUser.location;

      const isAdmin = currentUser.role === "admin";
      ["storeRequestsAdminSection", "invitesSettingsSection", "dailyAdSettingsSection", "waSettingsSection", "complaintsAdminSection", "vendorsSection"].forEach(id => {
        document.getElementById(id).style.display = isAdmin ? "block" : "none";
      });

      if (isAdmin) {
        renderStoreRequestsForAdmin();
        renderAllowedInvites();
        document.getElementById("adEnabledInput").checked = dailyAd.enabled;
        document.getElementById("adTitleInput").value = dailyAd.title || "";
        document.getElementById("adSubtitleInput").value = dailyAd.subtitle || "";
        populateAdProductSelect();
        populateAdNewCategories();
        switchAdMode("existing");
        document.getElementById("waStoreInput").value = displayLocalPhone(whatsappStoreNumber);
        document.getElementById("waFoodInput").value = displayLocalPhone(whatsappFoodNumber);
        document.getElementById("waMahlabaInput").value = displayLocalPhone(whatsappMahlabaNumber);
        renderComplaintsForAdmin();
        updateOwnerInboxBadge();
        renderVendorsForAdmin();
        document.getElementById("adminHint").textContent = "جميع المنتوجات (ديالك وديال المحلات المشاركة):";
      } else {
        document.getElementById("adminHint").textContent = "كتتحكم غير فالبرودويات ديالك اللي حطيتي:";
      }
      renderAdminList();
      openModal("adminModal");
    }

    function renderAdminList() {
      const list = currentUser.role === "admin" ? products : products.filter(p => p.ownerId === currentUser.id);
      const box = document.getElementById("adminProductsList");
      if (!list.length) return box.innerHTML = `<p style="text-align:center; color:#64748b; padding:18px; font-size:0.86rem;">مازال ما حطيتي حتى برودوي.</p>`;
      box.innerHTML = list.map(p => `
        <div class="admin-prod-row">
          <img src="${p.img || 'https://via.placeholder.com/60'}" alt="">
          <div class="admin-prod-info">
            <div class="admin-prod-name">${p.name}</div>
            <div style="font-size:0.74rem; color:#64748b;">${p.category} ${p.barcode ? '| ' + p.barcode : ''}</div>
            ${currentUser.role === "admin" ? `<div class="owner-pill">🏪 ${getOwnerName(p.ownerId)}</div>` : ''}
          </div>
          <input type="number" class="price-quick-input" value="${p.price}" onchange="quickUpdatePrice(${p.id}, this.value)">
          <button type="button" class="btn-sm" style="background:#f59e0b; color:#0f172a;" onclick="openProductEditor(${p.id})">✏️ تعديل</button>
        </div>
      `).join("");
    }

    function quickUpdatePrice(id, val) {
      const price = parseFloat(val);
      if (isNaN(price) || price < 0) return;
      const p = products.find(x => x.id === id);
      if (p && canManageProduct(p)) {
        p.price = price;
        saveProductsToLocal();
        upsertProductToCloud(p);
        renderProducts();
        renderAdminList();
        if (currentUser && currentUser.role === "admin") { renderVendorsForAdmin(); populateAdProductSelect(); }
        showToast("✅ تم تحديث الثمن إلى " + price + " درهم");
      }
    }

    function populateEditorCategories(selectedCat) {
      const sec = document.getElementById("editSection").value;
      const cats = CATEGORIES_MAP[sec].filter(c => c !== "الكل");
      document.getElementById("editCategory").innerHTML = cats.map(c => `<option value="${c}" ${c === selectedCat ? 'selected' : ''}>${c}</option>`).join("");
    }

    function openProductEditor(id = null) {
      if (!currentUser) return;
      document.getElementById("editImageFile").value = "";
      if (id) {
        const p = products.find(x => x.id === id);
        if (!p || !canManageProduct(p)) return showToast("⛔ هاد البرودوي ماشي ديالك");
        document.getElementById("editorTitle").textContent = "تعديل المنتوج والصورة";
        document.getElementById("editId").value = p.id;
        document.getElementById("editBarcode").value = p.barcode || "";
        document.getElementById("editName").value = p.name;
        document.getElementById("editPrice").value = p.price;
        document.getElementById("editSection").value = p.section;
        populateEditorCategories(p.category);
        document.getElementById("editImageUrl").value = p.img || "";
        previewImage(p.img || "");
        document.getElementById("btnDeleteProd").style.display = "inline-block";
      } else {
        document.getElementById("editorTitle").textContent = "إضافة منتوج جديد";
        document.getElementById("editId").value = "";
        document.getElementById("editBarcode").value = "";
        document.getElementById("editName").value = "";
        document.getElementById("editPrice").value = "";
        document.getElementById("editSection").value = currentSection;
        populateEditorCategories();
        document.getElementById("editImageUrl").value = "";
        previewImage("");
        document.getElementById("btnDeleteProd").style.display = "none";
      }
      openModal("editorModal");
    }

    function previewImage(url) {
      const img = document.getElementById("editImgPreview");
      if (url) { img.src = url; img.classList.add("show"); }
      else { img.src = ""; img.classList.remove("show"); }
    }

    function handleImageUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(evt) {
        const img = new Image();
        img.onload = function() {
          const canvas = document.createElement("canvas");
          const maxW = 500;
          const scale = Math.min(1, maxW / img.width);
          canvas.width = img.width * scale;
          canvas.height = img.height * scale;
          canvas.getContext("2d").drawImage(img, 0, 0, canvas.width, canvas.height);
          const dataUrl = canvas.toDataURL("image/jpeg", 0.75);
          document.getElementById("editImageUrl").value = dataUrl;
          previewImage(dataUrl);
          showToast("📷 تم تحميل الصورة من الهاتف بنجاح");
        };
        img.src = evt.target.result;
      };
      reader.readAsDataURL(file);
    }

    function saveProduct() {
      if (!currentUser) return;
      const idVal = document.getElementById("editId").value;
      const barcode = document.getElementById("editBarcode").value.trim();
      const name = document.getElementById("editName").value.trim();
      const price = parseFloat(document.getElementById("editPrice").value);
      const section = document.getElementById("editSection").value;
      const category = document.getElementById("editCategory").value;
      const img = document.getElementById("editImageUrl").value.trim();
      if (!name || isNaN(price)) return showToast("⚠️ أدخل اسم المنتوج والثمن");

      let savedProd = null;
      if (idVal) {
        const idx = products.findIndex(p => p.id === Number(idVal));
        if (idx > -1 && canManageProduct(products[idx])) {
          products[idx] = { ...products[idx], barcode, name, price, section, category, img };
          savedProd = products[idx];
        }
      } else {
        const newId = products.length ? Math.max(...products.map(p => p.id)) + 1 : 1;
        savedProd = { id: newId, ownerId: currentUser.id, barcode, name, price, section, category, img };
        products.push(savedProd);
      }
      saveProductsToLocal();
      if (savedProd) upsertProductToCloud(savedProd);
      closeModal("editorModal");
      renderProducts();
      renderAdminList();
      if (currentUser.role === "admin") { renderVendorsForAdmin(); populateAdProductSelect(); }
      showToast("✅ تم حفظ المنتوج ونشره في الصفحة");
    }

    function deleteProduct() {
      const idVal = Number(document.getElementById("editId").value);
      const target = products.find(p => p.id === idVal);
      if (!target || !canManageProduct(target)) return;
      products = products.filter(p => p.id !== idVal);
      saveProductsToLocal();
      deleteProductFromCloud(idVal);
      closeModal("editorModal");
      renderProducts();
      renderAdminList();
      if (currentUser && currentUser.role === "admin") { renderVendorsForAdmin(); populateAdProductSelect(); }
      showToast("🗑️ تم حذف المنتوج");
    }

    function downloadUpdatedSite() {
      const clone = document.documentElement.cloneNode(true);
      clone.querySelector("#allowed-invites-data").textContent = JSON.stringify(allowedInvites);
      clone.querySelector("#store-requests-data").textContent = "\n" + JSON.stringify(storeRequests, null, 2) + "\n";
      clone.querySelector("#daily-ad-data").textContent = JSON.stringify(dailyAd);
      clone.querySelector("#whatsapp-config-data").textContent = JSON.stringify({ store: whatsappStoreNumber, food: whatsappFoodNumber, mahlaba: whatsappMahlabaNumber });
      clone.querySelector("#admin-pin-data").textContent = JSON.stringify(adminPin);
      clone.querySelector("#complaints-data").textContent = "\n" + JSON.stringify(complaints, null, 2) + "\n";
      clone.querySelector("#products-data").textContent = "\n" + JSON.stringify(products, null, 2) + "\n";
      clone.querySelector("#vendors-data").textContent = "\n" + JSON.stringify(vendors, null, 2) + "\n";
      clone.querySelectorAll(".modal").forEach(m => m.classList.remove("open"));
      clone.querySelector("#ownerInboxBadge").classList.remove("show");
      ["productsGrid", "adminProductsList", "vendorsListBox", "complaintsAdminList", "storeRequestsAdminList", "allowedInvitesList", "quickSearchResults", "quickSelectedList"].forEach(id => {
        const el = clone.querySelector("#" + id);
        if (el) el.innerHTML = "";
      });
      clone.querySelector("#toast").classList.remove("show");
      const blob = new Blob(["<!DOCTYPE html>\n" + clone.outerHTML], { type: "text/html;charset=utf-8" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "index.html";
      a.click();
      showToast("⬇️ تم تحميل ملف index.html المحدث");
    }

    function openModal(id) { document.getElementById(id).classList.add("open"); }
    function closeModal(id) { document.getElementById(id).classList.remove("open"); }

    initProducts();
    renderCategories();
    renderProducts();
    updateCartUI();
    syncFromCloud(false);
    setTimeout(() => showDailyAdPopup(false), 500);
  </script>
</body>
</html>
