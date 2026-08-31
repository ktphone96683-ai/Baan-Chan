<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- ✦ เตรียม SEO ✦ -->
<title>บ้านจันทร์ - ร้านค้าออนไลน์</title>
<meta name="description" content="บ้านจันทร์ ร้านค้าออนไลน์ สินค้าครบ 12 หมวดหมู่ มือถือ คอมพิวเตอร์ เครื่องใช้ไฟฟ้า เฟอร์นิเจอร์ ราคาดี ส่งไว">

<!-- ✦ ไอคอนหน้าแท็บ (ไม่ต้องมีไฟล์แยก) ✦ -->
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🌙</text></svg>">

<style>
  * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
  body { background: #f7f4ee; color: #333; }

  /* ============ แถบลายประดับบนสุด ============ */
  .pattern-strip {
    height: 14px;
    background: repeating-linear-gradient(
      90deg,
      #c9a227 0 20px,
      #1a2a52 20px 40px,
      #c9a227 40px 44px,
      #1a2a52 44px 64px
    );
  }

  /* ============ Header ============ */
  header {
    background: #1a2a52;
    padding: 14px 5%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 3px solid #c9a227;
  }
  .logo { display: flex; align-items: center; gap: 12px; text-decoration: none; }
  .moon-icon {
    width: 46px; height: 46px;
    background: radial-gradient(circle at 35% 35%, #ffe9a8, #c9a227);
    border-radius: 50%;
    box-shadow: -10px 0 0 0 #1a2a52 inset, 0 0 18px rgba(201,162,39,0.7);
    animation: glow 3s ease-in-out infinite;
  }
  @keyframes glow {
    0%, 100% { box-shadow: -10px 0 0 0 #1a2a52 inset, 0 0 14px rgba(201,162,39,0.6); }
    50%      { box-shadow: -10px 0 0 0 #1a2a52 inset, 0 0 26px rgba(201,162,39,0.95); }
  }
  .logo-text { color: #fff; }
  .logo-text .main { font-size: 26px; font-weight: bold; letter-spacing: 1px; }
  .logo-text .sub  { font-size: 11px; color: #c9a227; letter-spacing: 4px; }
  nav.menu a {
    color: #e8e2d0;
    text-decoration: none;
    margin: 0 12px;
    font-size: 15px;
    padding-bottom: 4px;
    border-bottom: 2px solid transparent;
    transition: 0.2s;
  }
  nav.menu a:hover { color: #c9a227; border-bottom-color: #c9a227; }
  .cart-chip {
    background: #c9a227;
    color: #1a2a52;
    font-weight: bold;
    padding: 8px 18px;
    border-radius: 30px;
    font-size: 14px;
    white-space: nowrap;
  }

  /* ============ Hero ============ */
  .hero {
    position: relative;
    background: linear-gradient(180deg, #101b3d 0%, #1a2a52 55%, #2a3c6e 100%);
    color: #fff;
    text-align: center;
    padding: 90px 20px 110px;
    overflow: hidden;
  }
  .hero .stars {
    position: absolute; inset: 0;
    background-image:
      radial-gradient(1.5px 1.5px at 20% 30%, #fff 50%, transparent 51%),
      radial-gradient(1px 1px at 40% 70%, #fff 50%, transparent 51%),
      radial-gradient(2px 2px at 60% 20%, #ffe9a8 50%, transparent 51%),
      radial-gradient(1px 1px at 80% 50%, #fff 50%, transparent 51%),
      radial-gradient(1.5px 1.5px at 10% 80%, #fff 50%, transparent 51%),
      radial-gradient(1px 1px at 90% 85%, #ffe9a8 50%, transparent 51%),
      radial-gradient(1.5px 1.5px at 70% 60%, #fff 50%, transparent 51%),
      radial-gradient(1px 1px at 30% 15%, #fff 50%, transparent 51%);
    opacity: 0.8;
    animation: twinkle 4s ease-in-out infinite;
  }
  @keyframes twinkle { 0%,100%{opacity:.5} 50%{opacity:1} }
  .big-moon {
    position: absolute;
    top: -70px; right: -60px;
    width: 260px; height: 260px;
    border-radius: 50%;
    background: radial-gradient(circle at 38% 38%, #fff8dd, #e8d48a 60%, #c9a227);
    opacity: 0.9;
    box-shadow: 0 0 80px 30px rgba(201,162,39,0.25);
  }
  .hero-content { position: relative; z-index: 2; }
  .hero .top-badge {
    display: inline-block;
    border: 1px solid #c9a227;
    color: #c9a227;
    padding: 7px 22px;
    border-radius: 30px;
    font-size: 13px;
    letter-spacing: 3px;
    margin-bottom: 22px;
  }
  .hero h1 { font-size: 54px; letter-spacing: 2px; margin-bottom: 6px; text-shadow: 0 4px 20px rgba(0,0,0,0.4); }
  .hero h1 span { color: #e8d48a; }
  .hero .tagline { font-size: 16px; color: #b9c3dd; margin-bottom: 14px; }
  .divider { display: flex; align-items: center; justify-content: center; gap: 14px; margin: 0 auto 26px; max-width: 340px; }
  .divider .line { flex: 1; height: 1px; background: linear-gradient(90deg, transparent, #c9a227); }
  .divider .line.r { background: linear-gradient(90deg, #c9a227, transparent); }
  .divider .dot { color: #c9a227; font-size: 18px; }
  .btn-hero {
    display: inline-block;
    background: linear-gradient(135deg, #e8d48a, #c9a227);
    color: #1a2a52;
    font-weight: bold;
    font-size: 16px;
    padding: 15px 44px;
    border-radius: 40px;
    text-decoration: none;
    transition: 0.3s;
    box-shadow: 0 8px 25px rgba(201,162,39,0.4);
  }
  .btn-hero:hover { transform: translateY(-3px); box-shadow: 0 14px 32px rgba(201,162,39,0.55); }
  .wave-border {
    display: block;
    width: 100%;
    height: 60px;
    background: #f7f4ee;
    clip-path: ellipse(60% 100% at 50% 100%);
    margin-top: -60px;
    position: relative;
    z-index: 3;
  }

  /* ============ Section ทั่วไป ============ */
  /* ✦ แก้บั๊ก: scroll-margin-top กัน Header บังหัวข้อเวลาเลื่อนจากเมนู/การ์ดหมวด ✦ */
  .app-section { max-width: 1150px; margin: auto; padding: 55px 5% 30px; scroll-margin-top: 90px; }
  .section-head { text-align: center; margin-bottom: 38px; }
  .section-head .mini { color: #c9a227; font-size: 13px; letter-spacing: 4px; margin-bottom: 8px; }
  .section-head h2 { font-size: 30px; color: #1a2a52; }
  .section-head .under {
    width: 70px; height: 3px;
    background: linear-gradient(90deg, #c9a227, #e8d48a, #c9a227);
    margin: 12px auto 0;
    border-radius: 3px;
  }

  /* ============ หมวดหมู่ ============ */
  .cat-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 14px;
  }
  .cat-card {
    background: #fff;
    border: 2px solid #ece5d3;
    border-radius: 14px;
    text-align: center;
    padding: 18px 8px 14px;
    cursor: pointer;
    transition: 0.2s;
    user-select: none;
  }
  .cat-card:hover {
    transform: translateY(-4px);
    border-color: #c9a227;
    box-shadow: 0 8px 18px rgba(26,42,82,0.1);
  }
  .cat-card .cat-icon {
    width: 54px; height: 54px;
    margin: 0 auto 8px;
    border-radius: 50%;
    background: linear-gradient(135deg, #fdf6e3, #f5e9c8);
    border: 1px solid #e8d48a;
    display: flex; align-items: center; justify-content: center;
    font-size: 26px;
  }
  .cat-card .cat-name { font-size: 13.5px; font-weight: 600; color: #1a2a52; }
  .cat-card .cat-count { font-size: 11.5px; color: #a07f14; margin-top: 3px; }
  .cat-card.active { background: #1a2a52; border-color: #c9a227; }
  .cat-card.active .cat-name { color: #e8d48a; }
  .cat-card.active .cat-icon { background: linear-gradient(135deg, #e8d48a, #c9a227); }

  /* ============ Panel / Toolbar ============ */
  .panel {
    background: #fff;
    border: 1px solid #ece5d3;
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 4px 18px rgba(26,42,82,0.07);
    margin-bottom: 22px;
  }
  .toolbar { display: flex; gap: 12px; flex-wrap: wrap; }
  .toolbar input, .toolbar select {
    padding: 12px 16px;
    border: 2px solid #ece5d3;
    border-radius: 10px;
    font-size: 15px;
    outline: none;
    background: #fdfbf6;
    transition: 0.2s;
  }
  .toolbar input { flex: 1; min-width: 200px; }
  .toolbar input:focus, .toolbar select:focus { border-color: #c9a227; }

  .cart-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
  .cart-row .label { font-size: 15px; color: #555; }
  .cart-row .label b { color: #1a2a52; }
  .cart-total { font-size: 26px; font-weight: bold; color: #1a2a52; }
  .cart-total small { color: #c9a227; }
  .btn-gold-ghost {
    background: transparent;
    border: 2px solid #c9a227;
    color: #a07f14;
    padding: 9px 20px;
    border-radius: 10px;
    cursor: pointer;
    font-size: 14px;
    transition: 0.2s;
  }
  .btn-gold-ghost:hover { background: #c9a227; color: #fff; }

  .found-line { text-align: center; color: #888; font-size: 14px; margin-bottom: 18px; }
  .found-line b { color: #c9a227; }

  /* ============ การ์ดสินค้า ============ */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(235px, 1fr));
    gap: 22px;
  }
  .card {
    background: #fff;
    border-radius: 16px;
    overflow: hidden;
    border: 1px solid #ece5d3;
    box-shadow: 0 3px 12px rgba(26,42,82,0.07);
    transition: 0.25s;
    animation: fadeUp 0.4s ease;
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(16px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .card:hover { transform: translateY(-6px); box-shadow: 0 14px 28px rgba(26,42,82,0.16); }
  .card .img {
    height: 135px;
    display: flex; align-items: center; justify-content: center;
    font-size: 54px;
    position: relative;
  }
  .card .img::after {
    content: '';
    position: absolute; inset: 8px;
    border: 1px dashed rgba(255,255,255,0.7);
    border-radius: 10px;
    pointer-events: none;
  }
  .tag {
    position: absolute; top: 12px; left: 12px;
    background: #c9a227;
    color: #1a2a52;
    font-size: 11px;
    font-weight: 700;
    padding: 4px 11px;
    border-radius: 20px;
    z-index: 2;
  }
  .card .body { padding: 15px; }
  .card .name { font-weight: 700; font-size: 15px; color: #1a2a52; margin-bottom: 3px; }
  .card .cat  { font-size: 12px; color: #a07f14; margin-bottom: 10px; }
  .card .row  { display: flex; justify-content: space-between; align-items: center; }
  .card .price { font-weight: bold; color: #1a2a52; font-size: 18px; }
  .btn-add {
    background: #1a2a52;
    color: #e8d48a;
    border: none;
    padding: 9px 18px;
    border-radius: 10px;
    cursor: pointer;
    font-size: 14px;
    transition: 0.2s;
  }
  .btn-add:hover { background: #c9a227; color: #1a2a52; }
  .btn-add.added { background: #2e7d4f; color: #fff; }
  .empty { text-align: center; padding: 60px; color: #b0a98f; font-size: 17px; grid-column: 1/-1; }

  /* ปุ่มแสดงเพิ่มเติม */
  .load-wrap { text-align: center; margin-top: 34px; }
  .btn-more {
    background: #1a2a52;
    color: #e8d48a;
    border: 2px solid #c9a227;
    padding: 13px 36px;
    border-radius: 40px;
    font-size: 15px;
    cursor: pointer;
    transition: 0.25s;
  }
  .btn-more:hover { background: #c9a227; color: #1a2a52; }

  /* ============ Footer ============ */
  footer { background: #1a2a52; color: #b9c3dd; margin-top: 40px; }
  .footer-top {
    display: flex; align-items: center; justify-content: center;
    gap: 14px; padding: 26px 0 10px;
    color: #c9a227; font-size: 22px; font-weight: bold; letter-spacing: 2px;
  }
  .footer-links { display: flex; justify-content: center; flex-wrap: wrap; gap: 22px; padding: 10px 5% 22px; font-size: 14px; }
  .footer-links a { color: #b9c3dd; text-decoration: none; }
  .footer-links a:hover { color: #e8d48a; }
  .footer-bottom { border-top: 1px solid #2a3c6e; text-align: center; padding: 16px; font-size: 13px; color: #7c88ad; }

  /* Toast */
  .toast {
    position: fixed;
    bottom: 28px; left: 50%;
    transform: translateX(-50%) translateY(90px);
    background: #1a2a52;
    color: #e8d48a;
    border: 1px solid #c9a227;
    padding: 13px 28px;
    border-radius: 30px;
    font-size: 15px;
    opacity: 0;
    transition: 0.35s;
    z-index: 999;
    pointer-events: none;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
  }
  .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

  @media (max-width: 640px) {
    .hero h1 { font-size: 36px; }
    .big-moon { width: 160px; height: 160px; top: -40px; right: -40px; }
    nav.menu { display: none; }
    .cat-grid { grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); }
  }
</style>
</head>
<body>

<!-- ลายขอบบนสุด -->
<div class="pattern-strip"></div>

<!-- ============ Header ============ -->
<header>
  <a href="#" class="logo">
    <div class="moon-icon"></div>
    <div class="logo-text">
      <div class="main">บ้านจันทร์</div>
      <div class="sub">BAAN CHAN</div>
    </div>
  </a>
  <nav class="menu">
    <a href="#categories">หมวดหมู่</a>
    <a href="#app">สินค้า</a>
    <a href="#">โปรโมชั่น</a>
    <a href="#">ติดต่อ</a>
  </nav>
  <div class="cart-chip">🛒 ตะกร้า <span id="chipCount">0</span></div>
</header>

<!-- ============ Hero ============ -->
<section class="hero">
  <div class="stars"></div>
  <div class="big-moon"></div>
  <div class="hero-content">
    <div class="top-badge">✦ ยินดีต้อนรับ ✦</div>
    <h1>บ้าน<span>จันทร์</span></h1>
    <!-- ✦ แก้บั๊ก: ตัวเลขสินค้าให้ JavaScript นับเองอัตโนมัติ ✦ -->
    <p class="tagline">ครบทุกหมวด ทุกความต้องการ — <span id="heroCount">0</span> สินค้าคัดพิเศษ ใน 12 หมวดหมู่</p>
    <div class="divider">
      <div class="line"></div>
      <div class="dot">✦ ☾ ✦</div>
      <div class="line r"></div>
    </div>
    <a href="#categories" class="btn-hero">เลือกดูสินค้า ↓</a>
  </div>
</section>
<div class="wave-border"></div>

<!-- ============ หมวดหมู่ ============ -->
<section class="app-section" id="categories">
  <div class="section-head">
    <div class="mini">CATEGORIES</div>
    <h2>📂 หมวดหมู่สินค้า</h2>
    <div class="under"></div>
  </div>
  <div class="cat-grid" id="catGrid"></div>
</section>

<!-- ============ โปรแกรมร้านค้า ============ -->
<section class="app-section" id="app" style="padding-top:20px;">
  <div class="section-head">
    <div class="mini">OUR PRODUCTS</div>
    <h2>🛍️ สินค้าของร้านบ้านจันทร์</h2>
    <div class="under"></div>
  </div>

  <!-- ตะกร้าสรุป -->
  <div class="panel">
    <div class="cart-row">
      <div class="label">🛒 ในตะกร้า: <b id="cartCount">0</b> ชิ้น &nbsp;|&nbsp; รวมยอด:</div>
      <div class="cart-total">฿<span id="cartTotal">0</span> <small>บาท</small></div>
      <button class="btn-gold-ghost" onclick="clearCart()">🧹 ล้างตะกร้า</button>
    </div>
  </div>

  <!-- ค้นหา + กรอง + เรียง -->
  <div class="panel">
    <div class="toolbar">
      <input type="text" id="searchInput" placeholder="🔍 ค้นหาสินค้า..." oninput="onSearch()">
      <select id="categoryFilter" onchange="onFilterChange()"></select>
      <select id="sortSelect" onchange="onSortChange()">
        <option value="default">↕ เรียงตาม: ค่าเริ่มต้น</option>
        <option value="low">💰 ราคา: ต่ำ → สูง</option>
        <option value="high">💎 ราคา: สูง → ต่ำ</option>
        <option value="name">🔤 ชื่อ: ก → ฮ</option>
      </select>
    </div>
  </div>

  <div class="found-line">พบสินค้า <b id="foundCount">0</b> รายการ</div>

  <!-- สินค้า -->
  <div class="grid" id="productGrid"></div>

  <div class="load-wrap">
    <button class="btn-more" id="btnMore" onclick="loadMore()">แสดงสินค้าเพิ่มเติม ↓</button>
  </div>
</section>

<!-- ============ Footer ============ -->
<footer>
  <div class="footer-top">☾ บ้านจันทร์ ☽</div>
  <div class="footer-links">
    <a href="#">เกี่ยวกับเรา</a>
    <a href="#">วิธีสั่งซื้อ</a>
    <a href="#">การจัดส่ง</a>
    <a href="#">ติดต่อเรา</a>
    <a href="#">เงื่อนไขการใช้งาน</a>
  </div>
  <div class="footer-bottom">© 2024 บ้านจันทร์ — Baan Chan Store · เว็บไซต์ตัวอย่างสำหรับการเรียนรู้</div>
</footer>

<!-- Toast -->
<div class="toast" id="toast"></div>

<script>
  // ================= หมวดหมู่ =================
  const categories = [
    { key: "มือถือ",          name: "มือถือ แท็บเล็ต",  icon: "📱" },
    { key: "คอมพิวเตอร์",     name: "คอมพิวเตอร์",      icon: "💻" },
    { key: "เครื่องเสียง",    name: "เครื่องเสียง",     icon: "🎧" },
    { key: "เกม",             name: "เกม และคอนโซล",    icon: "🎮" },
    { key: "เครื่องใช้ไฟฟ้า", name: "เครื่องใช้ไฟฟ้า",  icon: "🔌" },
    { key: "เฟอร์นิเจอร์",    name: "เฟอร์นิเจอร์",     icon: "🛋️" },
    { key: "แฟชั่น",          name: "แฟชั่น",           icon: "👕" },
    { key: "ความงาม",         name: "ความงาม",          icon: "💄" },
    { key: "อาหาร",           name: "อาหาร ของกิน",     icon: "🍜" },
    { key: "อุปกรณ์กีฬา",     name: "อุปกรณ์กีฬา",      icon: "🏸" },
    { key: "หนังสือ",         name: "หนังสือ",          icon: "📚" },
    { key: "สัตว์เลี้ยง",     name: "สัตว์เลี้ยง",      icon: "🐕" },
  ];

  // สีพื้นหลังรูปสินค้า ตามหมวด
  const catBg = {
    "มือถือ":          "linear-gradient(135deg,#1a2a52,#2a3c6e)",
    "คอมพิวเตอร์":     "linear-gradient(135deg,#2a3c6e,#3a4f8a)",
    "เครื่องเสียง":    "linear-gradient(135deg,#3a4f8a,#5468a5)",
    "เกม":             "linear-gradient(135deg,#1a2a52,#41527f)",
    "เครื่องใช้ไฟฟ้า": "linear-gradient(135deg,#41527f,#5c6fa3)",
    "เฟอร์นิเจอร์":    "linear-gradient(135deg,#5c6fa3,#7486b8)",
    "แฟชั่น":          "linear-gradient(135deg,#5468a5,#6e82bd)",
    "ความงาม":         "linear-gradient(135deg,#6e82bd,#8a9cd4)",
    "อาหาร":           "linear-gradient(135deg,#8a9cd4,#a5b4e0)",
    "อุปกรณ์กีฬา":     "linear-gradient(135deg,#1a2a52,#3d5a80)",
    "หนังสือ":         "linear-gradient(135deg,#3d5a80,#5c8ab0)",
    "สัตว์เลี้ยง":     "linear-gradient(135deg,#5c8ab0,#7fa8c9)",
  };

  // ================= สินค้า 55 รายการ =================
  const products = [
    // มือถือ
    { id: 1,  name: "iPhone 15 Pro",          price: 42900, cat: "มือถือ", icon: "📱", tag: "🔥 ขายดี" },
    { id: 2,  name: "Samsung Galaxy S24",     price: 35900, cat: "มือถือ", icon: "📲" },
    { id: 3,  name: "iPad Air 5 WiFi 64GB",   price: 23900, cat: "มือถือ", icon: "📗" },
    { id: 4,  name: "Xiaomi Redmi Note 13",   price: 6999,  cat: "มือถือ", icon: "📲", tag: "💰 ลดราคา" },
    // คอมพิวเตอร์
    { id: 5,  name: "MacBook Air M3",         price: 44900, cat: "คอมพิวเตอร์", icon: "💻", tag: "✦ ใหม่" },
    { id: 6,  name: "จอคอม 27 นิ้ว 4K",       price: 8900,  cat: "คอมพิวเตอร์", icon: "🖥️" },
    { id: 7,  name: "คีย์บอร์ดกลไก RGB",      price: 1590,  cat: "คอมพิวเตอร์", icon: "⌨️" },
    { id: 8,  name: "เมาส์เกมมิ่งไร้สาย",     price: 890,   cat: "คอมพิวเตอร์", icon: "🖱️" },
    // เครื่องเสียง
    { id: 9,  name: "หูฟังไร้สาย Air",        price: 4500,  cat: "เครื่องเสียง", icon: "🎧", tag: "🔥 ขายดี" },
    { id: 10, name: "ลำโพงบลูทูธ Mini",       price: 1200,  cat: "เครื่องเสียง", icon: "🔊" },
    { id: 11, name: "ไมค์คาราโอเกะไร้สาย",    price: 2490,  cat: "เครื่องเสียง", icon: "🎤" },
    { id: 12, name: "หูฟังสตูดิโอแบบมีสาย",   price: 1890,  cat: "เครื่องเสียง", icon: "🎙️" },
    // เกม
    { id: 13, name: "PlayStation 5 Slim",     price: 16900, cat: "เกม", icon: "🎮", tag: "🔥 ขายดี" },
    { id: 14, name: "จอยสติ๊กไร้สาย",         price: 2200,  cat: "เกม", icon: "🕹️" },
    { id: 15, name: "Nintendo Switch OLED",   price: 13900, cat: "เกม", icon: "🎯" },
    { id: 16, name: "เกมแข่งรถชื่อดัง",       price: 1590,  cat: "เกม", icon: "🏎️", tag: "💰 ลดราคา" },
    // เครื่องใช้ไฟฟ้า
    { id: 17, name: "แอร์ 12,000 BTU",        price: 15900, cat: "เครื่องใช้ไฟฟ้า", icon: "❄️", tag: "🔥 ขายดี" },
    { id: 18, name: "ตู้เย็น 2 ประตู",        price: 12900, cat: "เครื่องใช้ไฟฟ้า", icon: "🧊" },
    { id: 19, name: "เครื่องซักผ้า 7 กิโลกรัม", price: 13900, cat: "เครื่องใช้ไฟฟ้า", icon: "🌀", tag: "✦ ใหม่" },
    { id: 20, name: "หม้อหุงข้าวดิจิทัล",     price: 1590,  cat: "เครื่องใช้ไฟฟ้า", icon: "🍚" },
    { id: 21, name: "ไมโครเวฟ 23 ลิตร",       price: 3290,  cat: "เครื่องใช้ไฟฟ้า", icon: "📦" },
    { id: 22, name: "พัดลมยืนปรับระดับ",      price: 1890,  cat: "เครื่องใช้ไฟฟ้า", icon: "🌬️" },
    { id: 23, name: "เครื่องดูดฝุ่นไร้ถุง",   price: 5900,  cat: "เครื่องใช้ไฟฟ้า", icon: "🧹" },
    { id: 24, name: "กระติกน้ำร้อนไฟฟ้า",     price: 990,   cat: "เครื่องใช้ไฟฟ้า", icon: "🫖", tag: "💰 ลดราคา" },
    // เฟอร์นิเจอร์
    { id: 25, name: "เก้าอี้สำนักงานเอนนอน",  price: 3490,  cat: "เฟอร์นิเจอร์", icon: "🪑", tag: "🔥 ขายดี" },
    { id: 26, name: "โต๊ะทำงานไม้สน",         price: 2590,  cat: "เฟอร์นิเจอร์", icon: "🪵" },
    { id: 27, name: "ตู้เสื้อผ้า 2 ประตู",    price: 4990,  cat: "เฟอร์นิเจอร์", icon: "🚪" },
    { id: 28, name: "เตียงนอนขนาดควีน",       price: 8900,  cat: "เฟอร์นิเจอร์", icon: "🛏️" },
    // แฟชั่น
    { id: 29, name: "เสื้อยืดลายดีไซน์",      price: 390,   cat: "แฟชั่น", icon: "👕" },
    { id: 30, name: "กางเกงยีนส์ผู้ชาย",      price: 890,   cat: "แฟชั่น", icon: "👖" },
    { id: 31, name: "กระเป๋าหนังแท้",         price: 2590,  cat: "แฟชั่น", icon: "👜", tag: "✦ ใหม่" },
    { id: 32, name: "รองเท้าผ้าใบวิ่ง",       price: 1890,  cat: "แฟชั่น", icon: "👟" },
    // ความงาม
    { id: 33, name: "เซรัมวิตามินซี",         price: 690,   cat: "ความงาม", icon: "🧴" },
    { id: 34, name: "ครีมกันแดด SPF50",       price: 350,   cat: "ความงาม", icon: "🧢", tag: "🔥 ขายดี" },
    { id: 35, name: "ชุดแต่งหน้าครบชุด",      price: 1290,  cat: "ความงาม", icon: "💄" },
    { id: 36, name: "เครื่องหนีบผมไร้สาย",    price: 890,   cat: "ความงาม", icon: "💇" },
    // อาหาร
    { id: 37, name: "ข้าวผัดกุ้งพรีเมียม",    price: 450,   cat: "อาหาร", icon: "🍤" },
    { id: 38, name: "ชาเขียวญี่ปุ่นแท้",      price: 290,   cat: "อาหาร", icon: "🍵", tag: "✦ ใหม่" },
    { id: 39, name: "ช็อกโกแลตดาร์ก 85%",     price: 180,   cat: "อาหาร", icon: "🍫" },
    { id: 40, name: "น้ำมันมะกอก Extra",      price: 520,   cat: "อาหาร", icon: "🫒" },
    // อุปกรณ์กีฬา
    { id: 41, name: "ไม้แบดมินตัน",           price: 1290,  cat: "อุปกรณ์กีฬา", icon: "🏸", tag: "🔥 ขายดี" },
    { id: 42, name: "ไม้เทนนิส",              price: 2590,  cat: "อุปกรณ์กีฬา", icon: "🎾" },
    { id: 43, name: "ลูกฟุตบอล",              price: 350,   cat: "อุปกรณ์กีฬา", icon: "⚽" },
    { id: 44, name: "ลูกบาสเกตบอล",           price: 450,   cat: "อุปกรณ์กีฬา", icon: "🏀" },
    { id: 45, name: "ลูกตะกร้อ",              price: 150,   cat: "อุปกรณ์กีฬา", icon: "🪶" },
    { id: 46, name: "ลูกวอลเลย์บอล",          price: 390,   cat: "อุปกรณ์กีฬา", icon: "🏐" },
    { id: 47, name: "ตะแกรงตะกร้อ",           price: 550,   cat: "อุปกรณ์กีฬา", icon: "🥅", tag: "✦ ใหม่" },
    // หนังสือ
    { id: 48, name: "หนังสือพัฒนาตนเอง",      price: 250,   cat: "หนังสือ", icon: "📘" },
    { id: 49, name: "นิยายแปลญี่ปุ่นเล่มฮิต", price: 320,   cat: "หนังสือ", icon: "📕" },
    { id: 50, name: "แบบเรียนภาษาอังกฤษ",     price: 450,   cat: "หนังสือ", icon: "📗" },
    { id: 51, name: "หนังสือสอนทำอาหาร",      price: 390,   cat: "หนังสือ", icon: "📙" },
    // สัตว์เลี้ยง
    { id: 52, name: "อาหารแมวเปียก 12 ซอง",   price: 290,   cat: "สัตว์เลี้ยง", icon: "🐱", tag: "🔥 ขายดี" },
    { id: 53, name: "กระบะทรายแมว",           price: 590,   cat: "สัตว์เลี้ยง", icon: "🐾" },
    { id: 54, name: "ของเล่นสุนัขชุดใหญ่",    price: 250,   cat: "สัตว์เลี้ยง", icon: "🐶" },
    { id: 55, name: "กรงแฮมสเตอร์พร้อมของ",   price: 890,   cat: "สัตว์เลี้ยง", icon: "🐹" },
  ];

  // ================= สถานะ =================
  let cart = [];
  const state = { search: "", cat: "all", sort: "default", visible: 12 };
  const PAGE = 12;

  // ================= แสดงหมวดหมู่ =================
  function renderCategories() {
    // dropdown
    const sel = document.getElementById('categoryFilter');
    sel.innerHTML = '<option value="all">✦ ทุกหมวดหมู่</option>' +
      categories.map(c => `<option value="${c.key}">${c.name}</option>`).join('');

    // การ์ดหมวดหมู่
    const grid = document.getElementById('catGrid');
    grid.innerHTML =
      `<div class="cat-card active" data-key="all" onclick="pickCat('all')">
         <div class="cat-icon">✦</div>
         <div class="cat-name">ทั้งหมด</div>
         <div class="cat-count">${products.length} รายการ</div>
       </div>` +
      categories.map(c => {
        const count = products.filter(p => p.cat === c.key).length;
        return `<div class="cat-card" data-key="${c.key}" onclick="pickCat('${c.key}')">
                  <div class="cat-icon">${c.icon}</div>
                  <div class="cat-name">${c.name}</div>
                  <div class="cat-count">${count} รายการ</div>
                </div>`;
      }).join('');
  }

  // เลือกหมวดจากการ์ด
  function pickCat(key) {
    state.cat = key;
    state.visible = PAGE;
    document.getElementById('categoryFilter').value = key;
    document.querySelectorAll('.cat-card').forEach(c =>
      c.classList.toggle('active', c.dataset.key === key)
    );
    renderProducts();
    document.getElementById('app').scrollIntoView({ behavior: 'smooth' });
  }

  // เปลี่ยนจาก dropdown (ให้การ์ดตามด้วย)
  function onFilterChange() {
    state.cat = document.getElementById('categoryFilter').value;
    state.visible = PAGE;
    document.querySelectorAll('.cat-card').forEach(c =>
      c.classList.toggle('active', c.dataset.key === state.cat)
    );
    renderProducts();
  }

  function onSearch() {
    state.search = document.getElementById('searchInput').value.toLowerCase();
    state.visible = PAGE;
    renderProducts();
  }

  // ✦ แก้บั๊ก: รีเซ็ตจำนวนที่แสดงเมื่อเปลี่ยนการเรียง ✦
  function onSortChange() {
    state.sort = document.getElementById('sortSelect').value;
    state.visible = PAGE;
    renderProducts();
  }

  function loadMore() {
    state.visible += PAGE;
    renderProducts();
    showToast('แสดงสินค้าเพิ่มเติมแล้ว ↓');
  }

  // ================= แสดงสินค้า =================
  function renderProducts() {
    const grid = document.getElementById('productGrid');

    let list = products.filter(p =>
      (state.cat === 'all' || p.cat === state.cat) &&
      p.name.toLowerCase().includes(state.search)
    );

    // เรียงลำดับ
    if (state.sort === 'low')  list.sort((a, b) => a.price - b.price);
    if (state.sort === 'high') list.sort((a, b) => b.price - a.price);
    if (state.sort === 'name') list.sort((a, b) => a.name.localeCompare(b.name, 'th'));

    document.getElementById('foundCount').textContent = list.length;

    const shown = list.slice(0, state.visible);

    if (shown.length === 0) {
      grid.innerHTML = '<div class="empty">☾ ไม่พบสินค้าที่ค้นหา ☽</div>';
      document.getElementById('btnMore').style.display = 'none';
      return;
    }

    grid.innerHTML = shown.map(p => `
      <div class="card">
        <div class="img" style="background:${catBg[p.cat]}">
          ${p.tag ? `<div class="tag">${p.tag}</div>` : ''}
          ${p.icon}
        </div>
        <div class="body">
          <div class="name">${p.name}</div>
          <div class="cat">✦ ${p.cat}</div>
          <div class="row">
            <div class="price">฿${p.price.toLocaleString()}</div>
            <button class="btn-add" id="btn-${p.id}" onclick="addToCart(${p.id})">+ เพิ่ม</button>
          </div>
        </div>
      </div>
    `).join('');

    // ปุ่มแสดงเพิ่มเติม
    document.getElementById('btnMore').style.display =
      list.length > shown.length ? 'inline-block' : 'none';
  }

  // ================= ตะกร้า =================
  function addToCart(id) {
    const product = products.find(p => p.id === id);
    cart.push(product);
    updateCart();

    const btn = document.getElementById('btn-' + id);
    btn.classList.add('added');
    btn.textContent = '✓ เพิ่มแล้ว';
    setTimeout(() => { btn.classList.remove('added'); btn.textContent = '+ เพิ่ม'; }, 1000);

    showToast(`✦ เพิ่ม "${product.name}" ลงตะกร้าแล้ว`);
  }

  function clearCart() {
    if (cart.length === 0) { showToast('☾ ตะกร้าว่างเปล่าอยู่แล้ว'); return; }
    cart = [];
    updateCart();
    showToast('ล้างตะกร้าเรียบร้อย ✓');
  }

  function updateCart() {
    document.getElementById('cartCount').textContent = cart.length;
    document.getElementById('chipCount').textContent = cart.length;
    const total = cart.reduce((sum, item) => sum + item.price, 0);
    document.getElementById('cartTotal').textContent = total.toLocaleString();
  }

  // ================= Toast =================
  let toastTimer;
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => t.classList.remove('show'), 2200);
  }

  // ================= เริ่มต้น =================
  renderCategories();
  renderProducts();
  // ✦ แก้บั๊ก: นับจำนวนสินค้าในหน้าปกอัตโนมัติ ✦
  document.getElementById('heroCount').textContent = products.length;
</script>

</body>
</html>
