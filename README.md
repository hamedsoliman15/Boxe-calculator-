<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>حاسبة البوكسات</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="بوكسات">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#0a0a0f">
<meta name="description" content="حاسبة تكلفة تصنيع البوكسات الورقية">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='100' fill='%230a0a0f'/%3E%3Ctext x='256' y='360' text-anchor='middle' font-size='300'%3E%F0%9F%93%A6%3C/text%3E%3C/svg%3E">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='100' fill='%230a0a0f'/%3E%3Ctext x='256' y='360' text-anchor='middle' font-size='300'%3E%F0%9F%93%A6%3C/text%3E%3C/svg%3E">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=Tajawal:wght@300;400;500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #111118;
    --surface2: #18181f;
    --surface3: #1e1e28;
    --border: #2a2a38;
    --accent: #f0a500;
    --accent2: #ff6b35;
    --accent3: #00d4aa;
    --text: #e8e8f0;
    --text2: #9090a8;
    --text3: #5a5a72;
    --success: #00d4aa;
    --danger: #ff4466;
    --glow: rgba(240,165,0,0.15);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
    background-image: 
      radial-gradient(ellipse 60% 40% at 80% 10%, rgba(240,165,0,0.06) 0%, transparent 60%),
      radial-gradient(ellipse 40% 50% at 10% 80%, rgba(0,212,170,0.05) 0%, transparent 60%),
      repeating-linear-gradient(0deg, transparent, transparent 60px, rgba(255,255,255,0.01) 60px, rgba(255,255,255,0.01) 61px),
      repeating-linear-gradient(90deg, transparent, transparent 60px, rgba(255,255,255,0.01) 60px, rgba(255,255,255,0.01) 61px);
  }

  /* HEADER */
  header {
    padding: 40px 60px 30px;
    position: relative;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 20px;
  }

  .logo-icon {
    width: 52px; height: 52px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    box-shadow: 0 8px 32px rgba(240,165,0,0.3);
    flex-shrink: 0;
  }

  .header-text h1 {
    font-size: 26px; font-weight: 900;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    letter-spacing: -0.5px;
  }

  .header-text p { font-size: 13px; color: var(--text2); font-weight: 300; }

  .header-badge {
    margin-right: auto;
    background: rgba(0,212,170,0.1);
    border: 1px solid rgba(0,212,170,0.3);
    color: var(--accent3);
    padding: 6px 16px; border-radius: 20px;
    font-size: 12px; font-weight: 600;
  }

  /* LAYOUT */
  .app {
    display: grid;
    grid-template-columns: 1fr 380px;
    gap: 0;
    min-height: calc(100vh - 120px);
  }

  .left-panel {
    padding: 40px 60px;
    border-left: 1px solid var(--border);
    overflow-y: auto;
  }

  .right-panel {
    padding: 40px 40px;
    background: var(--surface);
    position: sticky;
    top: 0;
    height: calc(100vh - 120px);
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 0;
  }

  /* SECTION CARDS */
  .section {
    margin-bottom: 28px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    overflow: hidden;
    transition: border-color 0.2s;
  }
  .section:hover { border-color: rgba(240,165,0,0.3); }

  .section-header {
    padding: 16px 22px;
    display: flex; align-items: center; gap: 12px;
    background: var(--surface2);
    border-bottom: 1px solid var(--border);
  }

  .section-icon {
    width: 34px; height: 34px;
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 16px;
  }

  .section-title { font-size: 14px; font-weight: 700; }
  .section-subtitle { font-size: 11px; color: var(--text3); margin-top: 1px; }

  .section-body { padding: 20px 22px; }

  /* INPUTS */
  .field-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 12px;
  }

  .field-row.triple { grid-template-columns: 1fr 1fr 1fr; }
  .field-row.single { grid-template-columns: 1fr; }

  .field {
    display: flex; flex-direction: column; gap: 5px;
  }

  .field label {
    font-size: 11px; color: var(--text2); font-weight: 600;
    text-transform: uppercase; letter-spacing: 0.5px;
  }

  .field input, .field select {
    background: var(--surface3);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 10px 14px;
    border-radius: 8px;
    font-family: 'Cairo', sans-serif;
    font-size: 14px;
    font-weight: 600;
    transition: border-color 0.2s, box-shadow 0.2s;
    width: 100%;
    direction: ltr;
    text-align: right;
  }

  .field input:focus, .field select:focus {
    outline: none;
    border-color: var(--accent);
    box-shadow: 0 0 0 3px rgba(240,165,0,0.1);
  }

  .field input::placeholder { color: var(--text3); font-weight: 400; }

  .unit-tag {
    font-size: 10px; color: var(--accent); font-weight: 700;
    background: rgba(240,165,0,0.1);
    padding: 2px 6px; border-radius: 4px;
    display: inline-block; margin-top: 2px;
  }

  /* TOGGLE SWITCHES */
  .toggle-group {
    display: flex; gap: 8px; margin-bottom: 12px;
  }

  .toggle-btn {
    flex: 1;
    padding: 10px;
    border: 1px solid var(--border);
    background: var(--surface3);
    color: var(--text2);
    border-radius: 8px;
    font-family: 'Cairo', sans-serif;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    text-align: center;
  }

  .toggle-btn.active {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #000;
    border-color: transparent;
    box-shadow: 0 4px 16px rgba(240,165,0,0.3);
  }

  .toggle-btn:hover:not(.active) { border-color: var(--accent); color: var(--accent); }

  /* CHECKBOX STYLE */
  .check-field {
    display: flex; align-items: center; gap: 10px;
    padding: 10px 14px;
    background: var(--surface3);
    border: 1px solid var(--border);
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s;
    margin-bottom: 8px;
  }
  .check-field:hover { border-color: var(--accent); }
  .check-field input[type=checkbox] { display: none; }
  .check-box {
    width: 18px; height: 18px;
    border: 2px solid var(--border);
    border-radius: 4px;
    flex-shrink: 0;
    transition: all 0.2s;
    display: flex; align-items: center; justify-content: center;
    font-size: 11px;
  }
  .check-field.checked .check-box {
    background: var(--accent);
    border-color: var(--accent);
    color: #000;
  }
  .check-label { font-size: 13px; font-weight: 600; color: var(--text); }

  /* DIVIDER */
  .divider {
    height: 1px; background: var(--border); margin: 16px 0;
  }

  /* ========== RIGHT PANEL - RESULTS ========== */
  .result-title {
    font-size: 13px; font-weight: 900; color: var(--text2);
    text-transform: uppercase; letter-spacing: 1px;
    margin-bottom: 20px;
  }

  .cost-breakdown {
    flex: 1;
    display: flex; flex-direction: column; gap: 6px;
    margin-bottom: 20px;
  }

  .cost-item {
    display: flex; align-items: center;
    padding: 10px 14px;
    border-radius: 8px;
    background: var(--surface2);
    border: 1px solid var(--border);
    transition: all 0.15s;
    gap: 10px;
  }

  .cost-item.zero { opacity: 0.4; }

  .cost-dot {
    width: 8px; height: 8px; border-radius: 50%;
    flex-shrink: 0;
  }

  .cost-item-name { font-size: 12px; color: var(--text2); flex: 1; }
  .cost-item-value { font-size: 13px; font-weight: 700; color: var(--text); white-space: nowrap; }

  /* TOTAL BOX */
  .total-box {
    background: linear-gradient(135deg, rgba(240,165,0,0.12), rgba(255,107,53,0.08));
    border: 1px solid rgba(240,165,0,0.4);
    border-radius: 16px;
    padding: 20px;
    margin-bottom: 16px;
  }

  .total-label { font-size: 11px; color: var(--accent); font-weight: 700; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; }

  .total-amount {
    font-size: 38px; font-weight: 900;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    line-height: 1;
    margin-bottom: 4px;
  }

  .total-currency { font-size: 14px; color: var(--text2); }

  .total-per-piece {
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid rgba(240,165,0,0.2);
    display: flex; justify-content: space-between;
  }

  .per-piece-label { font-size: 11px; color: var(--text3); }
  .per-piece-value { font-size: 15px; font-weight: 700; color: var(--accent3); }

  /* MARGIN CALCULATOR */
  .margin-section {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    margin-bottom: 16px;
  }

  .margin-label { font-size: 11px; color: var(--text2); font-weight: 700; margin-bottom: 10px; }

  .margin-row {
    display: flex; gap: 8px; align-items: center; margin-bottom: 8px;
  }

  .margin-row input {
    background: var(--surface3);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 8px 12px;
    border-radius: 6px;
    font-family: 'Cairo', sans-serif;
    font-size: 13px; font-weight: 600;
    width: 80px;
    direction: ltr; text-align: center;
  }

  .margin-row input:focus { outline: none; border-color: var(--accent3); }

  .margin-result {
    display: flex; justify-content: space-between; align-items: center;
    margin-top: 4px;
  }

  .margin-price { font-size: 18px; font-weight: 800; color: var(--accent3); }
  .margin-profit { font-size: 11px; color: var(--text2); }

  /* EXPORT BTN */
  .export-btn {
    width: 100%;
    padding: 14px;
    border-radius: 10px;
    border: none;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #000;
    font-family: 'Cairo', sans-serif;
    font-size: 14px; font-weight: 800;
    cursor: pointer;
    transition: all 0.2s;
    display: flex; align-items: center; justify-content: center; gap: 8px;
  }

  .export-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 8px 24px rgba(240,165,0,0.35);
  }

  /* PAPER TYPE INFO */
  .paper-info-tag {
    font-size: 11px;
    background: rgba(0,212,170,0.1);
    border: 1px solid rgba(0,212,170,0.2);
    color: var(--accent3);
    padding: 3px 8px;
    border-radius: 5px;
    display: inline-block;
    margin-top: 4px;
  }

  /* DIMENSION VISUAL */
  .dim-visual {
    background: var(--surface3);
    border: 1px dashed var(--border);
    border-radius: 8px;
    padding: 12px;
    text-align: center;
    margin-top: 8px;
  }
  .dim-visual .box-rect {
    display: inline-block;
    position: relative;
  }

  /* Scroll */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

  /* Animation */
  @keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 20px rgba(240,165,0,0.1); }
    50% { box-shadow: 0 0 40px rgba(240,165,0,0.25); }
  }

  .total-box { animation: pulse-glow 3s ease-in-out infinite; }

  .updated { animation: flash 0.4s ease; }
  @keyframes flash {
    0% { background: rgba(240,165,0,0.15); }
    100% { background: transparent; }
  }

  /* Responsive */
  @media (max-width: 900px) {
    .app { grid-template-columns: 1fr; }
    .right-panel { 
      position: static; height: auto;
      order: -1; /* results panel on top on mobile */
      border-left: none;
      border-bottom: 1px solid var(--border);
    }
    header { padding: 16px 18px; }
    .header-text h1 { font-size: 18px; }
    .header-badge { display: none; }
    .left-panel { padding: 16px 14px; }
    .right-panel { padding: 16px 14px; }
    .field-row { grid-template-columns: 1fr 1fr; }
    .field-row.triple { grid-template-columns: 1fr 1fr; }
    .total-amount { font-size: 28px; }
    .section { margin-bottom: 14px; }
    .section-body { padding: 14px 14px; }
    .section-header { padding: 12px 14px; }
    /* bottom padding so install banner doesn't cover content */
    body { padding-bottom: 80px; }
  }

  @media (max-width: 480px) {
    .field-row { grid-template-columns: 1fr; }
    .field-row.triple { grid-template-columns: 1fr 1fr; }
    .toggle-btn { font-size: 11px; padding: 8px 4px; }
    .total-amount { font-size: 24px; }
  }

  /* INFO TOOLTIP */
  .info-hint {
    font-size: 11px;
    color: var(--text3);
    margin-top: 6px;
    padding: 6px 10px;
    background: rgba(255,255,255,0.03);
    border-radius: 5px;
    border-right: 2px solid var(--accent);
  }

  .highlight-field input { border-color: rgba(240,165,0,0.4); }

  .saram-tag {
    font-size: 10px; padding: 2px 7px; border-radius: 4px;
    font-weight: 700;
  }
  .tag-orange { background: rgba(255,107,53,0.12); color: var(--accent2); border: 1px solid rgba(255,107,53,0.2); }
  .tag-green { background: rgba(0,212,170,0.1); color: var(--accent3); border: 1px solid rgba(0,212,170,0.2); }
  .tag-gold { background: rgba(240,165,0,0.1); color: var(--accent); border: 1px solid rgba(240,165,0,0.2); }
</style>
</head>
<body>

<header>
  <div class="logo-icon">📦</div>
  <div class="header-text">
    <h1>حاسبة تكلفة البوكسات الورقية</h1>
    <p>احسب تكلفة التصنيع بدقة — ورق، طباعة، سلوفان، تكسير، تغرية، بصمة</p>
  </div>
  <div class="header-badge">🇸🇦 بالريال السعودي</div>
</header>

<div class="app">
  <!-- ===== LEFT PANEL ===== -->
  <div class="left-panel">

    <!-- QUANTITY -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(240,165,0,0.12)">🔢</div>
        <div>
          <div class="section-title">الكمية</div>
          <div class="section-subtitle">أدخل الكمية المطلوبة وعدد القطع من الشيت</div>
        </div>
      </div>
      <div class="section-body">
        <div class="field-row">
          <div class="field highlight-field">
            <label>الكمية المطلوبة</label>
            <input type="number" id="qty" value="1000" min="1" step="100">
            <span class="unit-tag">حبة</span>
          </div>
          <div class="field">
            <label>عدد القطع من الشيت الواحد</label>
            <input type="number" id="piecesPerSheet" value="4" min="1">
            <span class="unit-tag">قطعة/شيت</span>
          </div>
        </div>
      </div>
    </div>

    <!-- PAPER -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(0,212,170,0.1)">📄</div>
        <div>
          <div class="section-title">نوع الورق</div>
          <div class="section-subtitle">الشيت 70×100 سم — 100 شيت/رزمة</div>
        </div>
      </div>
      <div class="section-body">
        <div class="field-row">
          <div class="field">
            <label>نوع الورق</label>
            <select id="paperType">
              <option value="350">انفركوت 350 جرام</option>
              <option value="250">انفركوت 250 جرام</option>
              <option value="custom">سعر مخصص</option>
            </select>
          </div>
          <div class="field">
            <label>سعر الـ100 شيت (ريال)</label>
            <input type="number" id="paperPrice" value="110" min="0" step="5">
            <span class="unit-tag">ريال / 100 شيت</span>
          </div>
        </div>
        <div id="paperHint" class="info-hint">📌 انفركوت 350 جرام: 110 ريال / 100 شيت</div>
      </div>
    </div>

    <!-- PRINTING -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(255,107,53,0.1)">🖨️</div>
        <div>
          <div class="section-title">الطباعة</div>
          <div class="section-subtitle">سعر الطباعة + الباليت لكل 1000 حبة</div>
        </div>
      </div>
      <div class="section-body">
        <label class="section-subtitle" style="font-size:12px;color:var(--text2);font-weight:700;margin-bottom:8px;display:block">عدد وجوه الطباعة</label>
        <div class="toggle-group" id="printSides">
          <button class="toggle-btn active" data-val="0" onclick="setPrintSides(this)">بدون طباعة</button>
          <button class="toggle-btn" data-val="1" onclick="setPrintSides(this)">وجه واحد</button>
          <button class="toggle-btn" data-val="2" onclick="setPrintSides(this)">وجهين</button>
        </div>
        <div id="printFields">
          <div class="field-row triple">
            <div class="field">
              <label>سعر الـ1000 الأولى</label>
              <input type="number" id="print1000" value="300" min="0">
              <span class="unit-tag">ريال</span>
            </div>
            <div class="field">
              <label>سعر الباليت</label>
              <input type="number" id="printPallet" value="125" min="0">
              <span class="unit-tag">ريال</span>
            </div>
            <div class="field">
              <label>سعر كل 1000 إضافية</label>
              <input type="number" id="printExtra" value="100" min="0">
              <span class="unit-tag">ريال</span>
            </div>
          </div>
          <div class="info-hint">💡 عند الوجهين: سعر الـ1000 الأولى + الباليت يُضاعفان، والإضافي يُضاعف كذلك</div>
        </div>
      </div>
    </div>

    <!-- DIE CUT MOLD -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(240,165,0,0.1)">⚙️</div>
        <div>
          <div class="section-title">القالب (الديكت)</div>
          <div class="section-subtitle">15 ريال لكل سم² — أدخل مساحة القالب الفعلية</div>
        </div>
      </div>
      <div class="section-body">
        <div class="field-row triple">
          <div class="field highlight-field">
            <label>مساحة القالب الفعلية (سم²)</label>
            <input type="number" id="moldArea" value="20" min="0" step="0.5">
            <span class="unit-tag">سم²</span>
          </div>
          <div class="field">
            <label>سعر السم² (ريال)</label>
            <input type="number" id="moldPrice" value="15" min="0" step="0.5">
            <span class="unit-tag">ريال/سم²</span>
          </div>
          <div class="field">
            <label>تكلفة القالب الإجمالية</label>
            <input type="number" id="moldTotal" value="0" readonly style="opacity:0.7;cursor:not-allowed">
            <span class="unit-tag">ريال</span>
          </div>
        </div>
        <div class="info-hint">✏️ أنت تحدد مساحة القالب — بتتغير حسب شكل العلبة والأذن والكيبل. تكلفة القالب تُقسَّم على الكمية الكلية.</div>
      </div>
    </div>

    <!-- BREAKING -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(0,212,170,0.08)">✂️</div>
        <div>
          <div class="section-title">التكسير</div>
          <div class="section-subtitle">10 هللة للشيت الواحد</div>
        </div>
      </div>
      <div class="section-body">
        <div class="field-row">
          <div class="field">
            <label>سعر التكسير (هللة/شيت)</label>
            <input type="number" id="breakingPrice" value="10" min="0" step="1">
            <span class="unit-tag">هللة/شيت</span>
          </div>
          <div class="field">
            <label>عدد الشيتات المحسوبة</label>
            <input type="number" id="sheetsNeeded" value="0" readonly style="opacity:0.7;cursor:not-allowed">
            <span class="unit-tag">شيت</span>
          </div>
        </div>
      </div>
    </div>

    <!-- CELLOPHANE -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(255,107,53,0.08)">✨</div>
        <div>
          <div class="section-title">السلوفان (التغليف)</div>
          <div class="section-subtitle">450 ريال / 3000 متر — عرض 70 سم</div>
        </div>
      </div>
      <div class="section-body">
        <label class="section-subtitle" style="font-size:12px;color:var(--text2);font-weight:700;margin-bottom:8px;display:block">تغطية السلوفان</label>
        <div class="toggle-group" id="celloSides">
          <button class="toggle-btn active" data-val="0" onclick="setCelloSides(this)">بدون سلوفان</button>
          <button class="toggle-btn" data-val="1" onclick="setCelloSides(this)">وجه واحد</button>
          <button class="toggle-btn" data-val="2" onclick="setCelloSides(this)">وجهين</button>
        </div>
        <div class="field-row triple">
          <div class="field">
            <label>سعر الرول (ريال)</label>
            <input type="number" id="celloRollPrice" value="450" min="0">
            <span class="unit-tag">ريال</span>
          </div>
          <div class="field">
            <label>طول الرول (متر)</label>
            <input type="number" id="celloRollLength" value="3000" min="1">
            <span class="unit-tag">متر</span>
          </div>
          <div class="field">
            <label>عرض الرول (سم)</label>
            <input type="number" id="celloWidth" value="70" min="1">
            <span class="unit-tag">سم</span>
          </div>
        </div>
        <div class="info-hint">📐 يُحسب الاستهلاك بناءً على مساحة الشيت المغطى × عدد الوجوه</div>
      </div>
    </div>

    <!-- GLUING / TAGHRIYA -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(240,165,0,0.08)">💧</div>
        <div>
          <div class="section-title">التغرية (اللصق)</div>
          <div class="section-subtitle">70 ريال/1000 نقطة — كميات كبيرة: 50 ريال</div>
        </div>
      </div>
      <div class="section-body">
        <div id="gluingCheck" class="check-field" onclick="toggleGluing()">
          <input type="checkbox" id="gluingEnabled">
          <div class="check-box" id="gluingCheckBox">✓</div>
          <span class="check-label">تفعيل التغرية</span>
        </div>
        <div id="gluingFields" style="display:none">
          <div class="field-row triple">
            <div class="field">
              <label>عدد نقاط التغرية/حبة</label>
              <input type="number" id="gluingPoints" value="4" min="1">
              <span class="unit-tag">نقطة</span>
            </div>
            <div class="field">
              <label>سعر عادي (ريال/1000)</label>
              <input type="number" id="gluingNormal" value="70" min="0">
              <span class="unit-tag">ريال</span>
            </div>
            <div class="field">
              <label>سعر كميات كبيرة (ريال/1000)</label>
              <input type="number" id="gluingBulk" value="50" min="0">
              <span class="unit-tag">ريال</span>
            </div>
          </div>
          <div class="field-row single">
            <div class="field">
              <label>حد الكميات الكبيرة (نقطة)</label>
              <input type="number" id="gluingBulkThreshold" value="10000" min="1000" step="1000">
              <span class="unit-tag">نقطة</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- STAMP / BASMA -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(0,212,170,0.08)">🔖</div>
        <div>
          <div class="section-title">البصمة (الختم / الريليف)</div>
          <div class="section-subtitle">10 ريال/سم للقالب + 25 هللة/حبة تصنيع</div>
        </div>
      </div>
      <div class="section-body">
        <div id="stampCheck" class="check-field" onclick="toggleStamp()">
          <input type="checkbox" id="stampEnabled">
          <div class="check-box" id="stampCheckBox">✓</div>
          <span class="check-label">تفعيل البصمة</span>
        </div>
        <div id="stampFields" style="display:none">
          <div class="field-row triple">
            <div class="field">
              <label>طول البصمة (سم)</label>
              <input type="number" id="stampLen" value="10" min="0.1" step="0.5">
              <span class="unit-tag">سم</span>
            </div>
            <div class="field">
              <label>سعر قالب البصمة (ريال/سم)</label>
              <input type="number" id="stampMoldPrice" value="10" min="0" step="0.5">
              <span class="unit-tag">ريال/سم</span>
            </div>
            <div class="field">
              <label>تصنيع البصمة (هللة/حبة)</label>
              <input type="number" id="stampUnitPrice" value="25" min="0">
              <span class="unit-tag">هللة/حبة</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- EXTRA COSTS -->
    <div class="section">
      <div class="section-header">
        <div class="section-icon" style="background:rgba(255,255,255,0.04)">➕</div>
        <div>
          <div class="section-title">تكاليف إضافية</div>
          <div class="section-subtitle">شحن، مصاريف، هامش أمان...</div>
        </div>
      </div>
      <div class="section-body">
        <div class="field-row">
          <div class="field">
            <label>تكلفة إضافية ثابتة (ريال)</label>
            <input type="number" id="extraFixed" value="0" min="0">
            <span class="unit-tag">ريال</span>
          </div>
          <div class="field">
            <label>نسبة هامش أمان (%)</label>
            <input type="number" id="safetyMargin" value="0" min="0" max="100">
            <span class="unit-tag">%</span>
          </div>
        </div>
      </div>
    </div>

  </div><!-- end left panel -->

  <!-- ===== RIGHT PANEL ===== -->
  <div class="right-panel">
    <div class="result-title">📊 ملخص التكلفة</div>

    <div class="total-box">
      <div class="total-label">إجمالي تكلفة الطلبية</div>
      <div class="total-amount" id="totalCost">0.00</div>
      <div class="total-currency">ريال سعودي</div>
      <div class="total-per-piece">
        <span class="per-piece-label">تكلفة الحبة الواحدة</span>
        <span class="per-piece-value" id="costPerPiece">0.000 ريال</span>
      </div>
    </div>

    <div class="cost-breakdown" id="breakdown">
      <!-- filled by JS -->
    </div>

    <div class="divider"></div>

    <div class="margin-section">
      <div class="margin-label">💰 احسب سعر البيع</div>
      <div class="margin-row">
        <input type="number" id="profitMargin" value="30" min="0" max="500" step="5" oninput="calcMargin()">
        <span style="font-size:13px;color:var(--text2);font-weight:700">% هامش ربح</span>
      </div>
      <div class="margin-result">
        <div>
          <div class="margin-price" id="sellingPrice">0.000 ريال</div>
          <div class="margin-profit">سعر بيع الحبة الواحدة</div>
        </div>
        <div style="text-align:left">
          <div class="margin-price" id="totalSellingPrice" style="font-size:14px;color:var(--accent)">0.00</div>
          <div class="margin-profit">إجمالي سعر البيع</div>
        </div>
      </div>
    </div>

    <button class="export-btn" onclick="exportSummary()">
      📋 نسخ ملخص التكلفة
    </button>

  </div><!-- end right panel -->
</div>

<script>
// ============================
//  STATE
// ============================
let printSidesVal = 0;
let celloSidesVal = 0;
let gluingOn = false;
let stampOn  = false;

// ============================
//  INIT
// ============================
document.querySelectorAll('input, select').forEach(el => {
  el.addEventListener('input', calculate);
});
calculate();

// ============================
//  PAPER TYPE PRESETS
// ============================
document.getElementById('paperType').addEventListener('change', function() {
  const pp = document.getElementById('paperPrice');
  const hint = document.getElementById('paperHint');
  if (this.value === '350') {
    pp.value = 110;
    hint.textContent = '📌 انفركوت 350 جرام: 110 ريال / 100 شيت';
  } else if (this.value === '250') {
    pp.value = 90;
    hint.textContent = '📌 انفركوت 250 جرام: 90 ريال / 100 شيت';
  } else {
    hint.textContent = '✏️ أدخل السعر يدوياً';
  }
  calculate();
});

// ============================
//  TOGGLE FUNCTIONS
// ============================
function setPrintSides(btn) {
  document.querySelectorAll('#printSides .toggle-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  printSidesVal = parseInt(btn.dataset.val);
  document.getElementById('printFields').style.display = printSidesVal === 0 ? 'none' : 'block';
  calculate();
}

function setCelloSides(btn) {
  document.querySelectorAll('#celloSides .toggle-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  celloSidesVal = parseInt(btn.dataset.val);
  calculate();
}

function toggleGluing() {
  gluingOn = !gluingOn;
  const cb = document.getElementById('gluingCheck');
  const box = document.getElementById('gluingCheckBox');
  cb.classList.toggle('checked', gluingOn);
  document.getElementById('gluingFields').style.display = gluingOn ? 'block' : 'none';
  calculate();
}

function toggleStamp() {
  stampOn = !stampOn;
  const cb = document.getElementById('stampCheck');
  cb.classList.toggle('checked', stampOn);
  document.getElementById('stampFields').style.display = stampOn ? 'block' : 'none';
  calculate();
}

// ============================
//  MAIN CALCULATE
// ============================
function calculate() {
  const qty   = parseFloat(document.getElementById('qty').value) || 0;
  const pps   = parseFloat(document.getElementById('piecesPerSheet').value) || 1;

  // Sheets
  const sheetsNeeded = Math.ceil(qty / pps);
  document.getElementById('sheetsNeeded').value = sheetsNeeded;

  // ---- 1. PAPER COST ----
  const paperPrice100 = parseFloat(document.getElementById('paperPrice').value) || 0;
  const paperCost = (sheetsNeeded / 100) * paperPrice100;

  // ---- 2. PRINTING COST ----
  let printCost = 0;
  if (printSidesVal > 0) {
    const p1000   = parseFloat(document.getElementById('print1000').value) || 0;
    const pPallet = parseFloat(document.getElementById('printPallet').value) || 0;
    const pExtra  = parseFloat(document.getElementById('printExtra').value) || 0;
    const multiplier = printSidesVal; // 1 or 2 sides
    const base = (p1000 + pPallet) * multiplier;
    const extra = qty > 1000 ? Math.ceil((qty - 1000) / 1000) * pExtra * multiplier : 0;
    printCost = base + extra;
  }

  // ---- 3. MOLD (DIE CUT) COST ----
  const moldAreaCm2 = parseFloat(document.getElementById('moldArea').value) || 0;
  const moldPrice   = parseFloat(document.getElementById('moldPrice').value) || 0;
  const moldCost    = moldAreaCm2 * moldPrice;
  document.getElementById('moldTotal').value = moldCost.toFixed(2);

  // ---- 4. BREAKING / TAKSEER ----
  const breakingHalala = parseFloat(document.getElementById('breakingPrice').value) || 0;
  const breakingCost = (sheetsNeeded * breakingHalala) / 100; // halala to SAR

  // ---- 5. CELLOPHANE ----
  let celloCost = 0;
  if (celloSidesVal > 0) {
    const celloRollPrice  = parseFloat(document.getElementById('celloRollPrice').value) || 0;
    const celloRollLength = parseFloat(document.getElementById('celloRollLength').value) || 1;
    const celloWidthCm    = parseFloat(document.getElementById('celloWidth').value) || 70;
    const pricePerMeter   = celloRollPrice / celloRollLength; // ريال/متر
    // Each sheet is 70x100cm. The cello roll covers sheets by length.
    // Use a fixed 1 meter per sheet per side (standard for 70cm wide sheets)
    const sheetLengthM = 1; // 1 meter of cello per sheet (100cm sheet length)
    const totalCelloMeters = sheetsNeeded * sheetLengthM * celloSidesVal;
    celloCost = totalCelloMeters * pricePerMeter;
  }

  // ---- 6. GLUING / TAGHRIYA ----
  let gluingCost = 0;
  if (gluingOn) {
    const pts     = parseFloat(document.getElementById('gluingPoints').value) || 0;
    const gNormal = parseFloat(document.getElementById('gluingNormal').value) || 70;
    const gBulk   = parseFloat(document.getElementById('gluingBulk').value) || 50;
    const gThresh = parseFloat(document.getElementById('gluingBulkThreshold').value) || 10000;
    const totalPts = qty * pts;
    const pricePerK = totalPts >= gThresh ? gBulk : gNormal;
    gluingCost = (totalPts / 1000) * pricePerK;
  }

  // ---- 7. STAMP / BASMA ----
  let stampCost = 0;
  if (stampOn) {
    const sLen   = parseFloat(document.getElementById('stampLen').value) || 0;
    const sMold  = parseFloat(document.getElementById('stampMoldPrice').value) || 10;
    const sUnit  = parseFloat(document.getElementById('stampUnitPrice').value) || 25;
    const moldTotal = sLen * sMold;
    const mfgTotal  = (qty * sUnit) / 100; // halala to SAR
    stampCost = moldTotal + mfgTotal;
  }

  // ---- 8. EXTRAS ----
  const extraFixed = parseFloat(document.getElementById('extraFixed').value) || 0;
  const safetyPct  = parseFloat(document.getElementById('safetyMargin').value) || 0;

  // ---- TOTALS ----
  let subtotal = paperCost + printCost + moldCost + breakingCost + celloCost + gluingCost + stampCost + extraFixed;
  let safetyAmt = subtotal * (safetyPct / 100);
  let total = subtotal + safetyAmt;
  let costPerPiece = qty > 0 ? total / qty : 0;

  // ---- DISPLAY ----
  animateNumber('totalCost', total);
  document.getElementById('costPerPiece').textContent = costPerPiece.toFixed(3) + ' ريال';

  const items = [
    { name: 'تكلفة الورق', val: paperCost, color: '#00d4aa' },
    { name: 'الطباعة', val: printCost, color: '#f0a500' },
    { name: 'قالب الديكت', val: moldCost, color: '#ff6b35' },
    { name: 'التكسير', val: breakingCost, color: '#9f7aea' },
    { name: 'السلوفان', val: celloCost, color: '#38bdf8' },
    { name: 'التغرية', val: gluingCost, color: '#fb923c' },
    { name: 'البصمة', val: stampCost, color: '#a3e635' },
    { name: 'تكاليف إضافية', val: extraFixed, color: '#64748b' },
    { name: `هامش أمان (${safetyPct}%)`, val: safetyAmt, color: '#f43f5e' },
  ];

  const breakEl = document.getElementById('breakdown');
  breakEl.innerHTML = '';
  items.forEach(item => {
    const pct = total > 0 ? (item.val / total * 100).toFixed(1) : 0;
    const div = document.createElement('div');
    div.className = 'cost-item' + (item.val === 0 ? ' zero' : '');
    div.innerHTML = `
      <div class="cost-dot" style="background:${item.color}"></div>
      <span class="cost-item-name">${item.name}</span>
      <span style="font-size:10px;color:var(--text3);margin-left:4px">${item.val > 0 ? pct + '%' : ''}</span>
      <span class="cost-item-value">${item.val.toFixed(2)} ر</span>
    `;
    breakEl.appendChild(div);
  });

  calcMargin();

  // store for export
  window._calcData = { qty, total, costPerPiece, items, subtotal, safetyAmt };
}

// ============================
//  ANIMATE NUMBER
// ============================
function animateNumber(id, target) {
  const el = document.getElementById(id);
  el.textContent = target.toFixed(2);
  el.parentElement.classList.remove('updated');
  void el.parentElement.offsetWidth;
  el.parentElement.classList.add('updated');
}

// ============================
//  MARGIN
// ============================
function calcMargin() {
  const cpp   = parseFloat(document.getElementById('costPerPiece')?.textContent) || 0;
  const qty   = parseFloat(document.getElementById('qty').value) || 0;
  const pct   = parseFloat(document.getElementById('profitMargin').value) || 0;
  const sp    = cpp * (1 + pct / 100);
  const totalSP = sp * qty;
  document.getElementById('sellingPrice').textContent    = sp.toFixed(3) + ' ريال';
  document.getElementById('totalSellingPrice').textContent = totalSP.toFixed(2) + ' ر';
}

document.getElementById('profitMargin').addEventListener('input', calcMargin);

// ============================
//  EXPORT
// ============================
function exportSummary() {
  const d = window._calcData || {};
  const qty = document.getElementById('qty').value;
  const paperType = document.getElementById('paperType').options[document.getElementById('paperType').selectedIndex].text;
  const printSides = ['بدون طباعة', 'وجه واحد', 'وجهين'][printSidesVal];
  const celloText  = ['بدون سلوفان', 'وجه واحد', 'وجهين'][celloSidesVal];

  let txt = `📦 ملخص تكلفة البوكسات\n`;
  txt += `${'─'.repeat(35)}\n`;
  txt += `الكمية: ${qty} حبة\n`;
  txt += `نوع الورق: ${paperType}\n`;
  txt += `الطباعة: ${printSides}\n`;
  txt += `السلوفان: ${celloText}\n`;
  txt += `${'─'.repeat(35)}\n`;
  (d.items || []).forEach(item => {
    if (item.val > 0) txt += `${item.name}: ${item.val.toFixed(2)} ريال\n`;
  });
  txt += `${'─'.repeat(35)}\n`;
  txt += `الإجمالي: ${(d.total||0).toFixed(2)} ريال\n`;
  txt += `تكلفة الحبة: ${(d.costPerPiece||0).toFixed(3)} ريال\n`;

  const margin = parseFloat(document.getElementById('profitMargin').value) || 0;
  const sp = (d.costPerPiece||0) * (1 + margin/100);
  txt += `سعر البيع (${margin}% ربح): ${sp.toFixed(3)} ريال/حبة\n`;

  navigator.clipboard.writeText(txt).then(() => {
    const btn = document.querySelector('.export-btn');
    btn.textContent = '✅ تم النسخ!';
    setTimeout(() => btn.innerHTML = '📋 نسخ ملخص التكلفة', 2000);
  }).catch(() => {
    alert(txt);
  });
}

// init print toggle display
document.getElementById('printFields').style.display = 'none';

// ============================
//  PWA INSTALL PROMPT
// ============================
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  document.getElementById('installBanner').style.display = 'flex';
});

document.getElementById('installBtn').addEventListener('click', async () => {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    deferredPrompt = null;
    document.getElementById('installBanner').style.display = 'none';
  }
});

document.getElementById('installClose').addEventListener('click', () => {
  document.getElementById('installBanner').style.display = 'none';
});

// ============================
//  SERVICE WORKER (OFFLINE)
// ============================
if ('serviceWorker' in navigator) {
  const swCode = `
    const CACHE = 'boxcalc-v1';
    const URLS = [location.href];
    self.addEventListener('install', e => {
      e.waitUntil(caches.open(CACHE).then(c => c.addAll(URLS)));
      self.skipWaiting();
    });
    self.addEventListener('fetch', e => {
      e.respondWith(caches.match(e.request).then(r => r || fetch(e.request)));
    });
  `;
  const blob = new Blob([swCode], { type: 'application/javascript' });
  const swUrl = URL.createObjectURL(blob);
  navigator.serviceWorker.register(swUrl).catch(() => {});
}
</script>

<!-- INSTALL BANNER -->
<div id="installBanner" style="
  display:none; position:fixed; bottom:0; left:0; right:0;
  background:linear-gradient(135deg,#1e1e28,#18181f);
  border-top:1px solid rgba(240,165,0,0.4);
  padding:16px 20px; z-index:9999;
  align-items:center; gap:12px;
  font-family:'Cairo',sans-serif;
  box-shadow:0 -8px 32px rgba(0,0,0,0.5);
">
  <div style="font-size:28px">📦</div>
  <div style="flex:1">
    <div style="font-size:13px;font-weight:700;color:#e8e8f0">ثبّت التطبيق على جوالك</div>
    <div style="font-size:11px;color:#9090a8;margin-top:2px">يشتغل بدون نت — زي أي تطبيق</div>
  </div>
  <button id="installBtn" style="
    background:linear-gradient(135deg,#f0a500,#ff6b35);
    color:#000; border:none; padding:10px 18px;
    border-radius:8px; font-family:'Cairo',sans-serif;
    font-size:13px; font-weight:800; cursor:pointer;
    white-space:nowrap;
  ">تثبيت ⬇️</button>
  <button id="installClose" style="
    background:transparent; border:1px solid #2a2a38;
    color:#9090a8; width:32px; height:32px;
    border-radius:6px; font-size:16px; cursor:pointer;
    display:flex;align-items:center;justify-content:center;
  ">×</button>
</div>

<!-- iOS INSTRUCTIONS (shown only on iOS Safari) -->
<div id="iosBanner" style="
  display:none; position:fixed; bottom:0; left:0; right:0;
  background:linear-gradient(135deg,#1e1e28,#18181f);
  border-top:1px solid rgba(240,165,0,0.4);
  padding:16px 20px; z-index:9999;
  font-family:'Cairo',sans-serif;
  box-shadow:0 -8px 32px rgba(0,0,0,0.5);
  text-align:center;
">
  <div style="font-size:13px;font-weight:700;color:#e8e8f0;margin-bottom:6px">📲 أضف التطبيق لشاشتك الرئيسية</div>
  <div style="font-size:12px;color:#9090a8;line-height:1.8">
    اضغط على <strong style="color:#f0a500">󰋜 مشاركة</strong> في أسفل Safari
    ثم اختر <strong style="color:#f0a500">"إضافة إلى الشاشة الرئيسية"</strong>
  </div>
  <button onclick="document.getElementById('iosBanner').style.display='none'" style="
    margin-top:12px; background:transparent; border:1px solid #2a2a38;
    color:#9090a8; padding:6px 20px; border-radius:6px;
    font-family:'Cairo',sans-serif; font-size:12px; cursor:pointer;
  ">فهمت ✓</button>
</div>

<script>
// Show iOS banner if on iOS Safari and not already installed
const isIOS = /iphone|ipad|ipod/i.test(navigator.userAgent);
const isStandalone = window.navigator.standalone;
const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);
if (isIOS && isSafari && !isStandalone) {
  setTimeout(() => {
    document.getElementById('iosBanner').style.display = 'block';
  }, 2000);
}
</script>
</body>
</html>
