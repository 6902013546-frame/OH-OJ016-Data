<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>OH016 Store Hub</title>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-color: #f7f6f2;
      --green-card: #2d4c3e;
      --green-light: #e8f0ec;
      --blue-card: #eef2fa;
      --orange-card: #fdf3e7;
      --purple-card: #f3effa;
      --text-dark: #2c2c2c;
      --text-muted: #7a7a7a;
    }
    * { box-sizing: border-box; font-family: 'Prompt', sans-serif; margin: 0; padding: 0; }
    body { background-color: var(--bg-color); color: var(--text-dark); padding: 16px; max-width: 900px; margin: auto; }

    .top-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
    .brand { font-weight: 700; color: #8c7a6b; letter-spacing: 1px; font-size: 14px; }
    .staff-badge { background: #fff; padding: 6px 14px; border-radius: 20px; font-size: 13px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); cursor: pointer; border: 1px solid #eee; display: none; }

    .view-section { display: none; animation: fadeIn 0.2s ease; }
    .view-section.active { display: block; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

    /* #who Screen */
    .who-box { max-width: 480px; margin: 30px auto; text-align: center; }
    .who-box h1 { font-size: 24px; margin-bottom: 6px; }
    .who-box p { font-size: 13px; color: var(--text-muted); margin-bottom: 20px; }
    .staff-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
    .staff-card { background: #fff; padding: 14px 8px; border-radius: 14px; cursor: pointer; border: 2px solid transparent; box-shadow: 0 2px 8px rgba(0,0,0,0.04); }
    .staff-card:hover { border-color: var(--green-card); }
    .avatar { width: 42px; height: 42px; border-radius: 50%; background: var(--green-light); color: var(--green-card); font-weight: 700; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px; font-size: 18px; }
    .custom-name-row { display: flex; gap: 8px; margin-top: 10px; }
    .custom-name-row input { flex: 1; padding: 10px 14px; border-radius: 12px; border: 1px solid #ddd; font-size: 14px; }
    .custom-name-row button { background: var(--green-card); color: #fff; border: none; padding: 0 18px; border-radius: 12px; font-size: 14px; cursor: pointer; }

    /* #home Screen */
    .hero-card { background: var(--green-card); color: #fff; border-radius: 20px; padding: 24px; margin-bottom: 20px; box-shadow: 0 8px 20px rgba(45,76,62,0.15); }
    .hero-sub { font-size: 12px; opacity: 0.8; }
    .hero-title { font-size: 28px; font-weight: 700; margin: 4px 0; }
    .hero-date { font-size: 13px; opacity: 0.85; }

    .menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    .menu-card { padding: 20px 16px; border-radius: 16px; cursor: pointer; border: 1px solid rgba(0,0,0,0.04); transition: 0.15s; }
    .menu-card:active { transform: scale(0.98); }
    .card-blue { background: var(--blue-card); }
    .card-green { background: var(--green-light); }
    .card-orange { background: var(--orange-card); }
    .card-purple { background: var(--purple-card); }
    .menu-icon { font-size: 24px; margin-bottom: 8px; }
    .menu-title { font-size: 16px; font-weight: 600; }
    .menu-sub { font-size: 12px; color: var(--text-muted); margin-top: 2px; }

    /* Sub-pages Header & Controls */
    .sub-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .btn-back { background: #fff; border: 1px solid #ddd; padding: 6px 14px; border-radius: 10px; font-size: 13px; cursor: pointer; }
    .tab-switch { display: flex; gap: 8px; margin-bottom: 12px; }
    .tab-btn { flex: 1; padding: 10px; border-radius: 12px; border: 1px solid #ddd; background: #fff; font-size: 14px; font-weight: 500; cursor: pointer; }
    .tab-btn.active { background: var(--green-card); color: #fff; border-color: var(--green-card); }

    .search-input { width: 100%; padding: 10px 14px; border-radius: 12px; border: 1px solid #ddd; font-size: 14px; margin-bottom: 10px; background: #fff; }
    .filter-bar { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 12px; }
    .cat-pill { background: #fff; border: 1px solid #ddd; padding: 5px 14px; border-radius: 20px; font-size: 12px; white-space: nowrap; cursor: pointer; }
    .cat-pill.active { background: var(--green-card); color: #fff; border-color: var(--green-card); }

    /* Item Cards */
    .item-list { display: flex; flex-direction: column; gap: 10px; margin-bottom: 85px; }
    .item-card { background: #fff; padding: 14px; border-radius: 14px; box-shadow: 0 2px 6px rgba(0,0,0,0.03); }
    .item-name { font-size: 14px; font-weight: 600; line-height: 1.35; }
    .item-meta { font-size: 11px; color: var(--text-muted); margin: 4px 0 10px; }
    .badge-tare { background: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 6px; font-weight: 500; }

    .inputs-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .inputs-row.single { grid-template-columns: 1fr; }
    .input-box { background: #f9f9f8; padding: 8px 10px; border-radius: 10px; border: 1px solid #e5e5e5; }
    .input-box label { display: block; font-size: 11px; color: #666; margin-bottom: 4px; }
    .input-box input { width: 100%; border: none; background: transparent; font-size: 16px; font-weight: 600; color: var(--text-dark); outline: none; }
    .net-preview { font-size: 11px; color: #2d4c3e; margin-top: 4px; font-weight: 500; }

    .bottom-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; padding: 12px 16px; box-shadow: 0 -4px 15px rgba(0,0,0,0.08); display: flex; justify-content: center; z-index: 50; }
    .btn-submit { width: 100%; max-width: 868px; background: var(--green-card); color: #fff; border: none; padding: 13px; border-radius: 14px; font-size: 15px; font-weight: 600; cursor: pointer; }
    .btn-submit:disabled { background: #999; }
    .loading { text-align: center; padding: 40px; color: var(--text-muted); font-size: 14px; }
  </style>
</head>
<body>

  <div class="top-bar">
    <div class="brand">OH STORE HUB • OH016</div>
    <div class="staff-badge" id="topUserBadge" onclick="navigate('who')">👤 <span id="topUserName">-</span> • เปลี่ยนคน</div>
  </div>

  <!-- หน้า 1: #who -->
  <div id="view-who" class="view-section active">
    <div class="who-box">
      <h1>ยินดีต้อนรับสู่ OH Store Hub</h1>
      <p>เลือกชื่อของคุณ หรือพิมพ์ชื่อเล่นเพื่อเข้าใช้งาน</p>
      <div class="staff-grid" id="quickStaffGrid"></div>
      <div class="custom-name-row">
        <input type="text" id="customNameInput" placeholder="พิมพ์ชื่อเล่นของคุณ...">
        <button onclick="submitCustomName()">เข้าใช้งาน</button>
      </div>
    </div>
  </div>

  <!-- หน้า 2: #home -->
  <div id="view-home" class="view-section">
    <div class="hero-card">
      <div class="hero-sub">ยินดีต้อนรับ</div>
      <div class="hero-title" id="homeUserName">สวัสดี</div>
      <div class="hero-date" id="todayDateText"></div>
    </div>

    <div class="menu-grid">
      <div class="menu-card card-green" onclick="openCountView('daily')">
        <div class="menu-icon">📋</div>
        <div class="menu-title">นับของ</div>
        <div class="menu-sub">บันทึกยอดนับ Daily / Weekly</div>
      </div>
      <div class="menu-card card-orange" onclick="openStoreView()">
        <div class="menu-icon">📦</div>
        <div class="menu-title">สโตร์</div>
        <div class="menu-sub">อัปเดตยอดคงเหลือห้องสโตร์</div>
      </div>
      <div class="menu-card card-purple" onclick="openIncomingView()">
        <div class="menu-icon">🚚</div>
        <div class="menu-title">รับของ</div>
        <div class="menu-sub">ตรวจใบเบิกของเข้าจากคลังกลาง</div>
      </div>
      <div class="menu-card card-blue" onclick="openScheduleView()">
        <div class="menu-icon">📅</div>
        <div class="menu-title">ตารางวันนี้</div>
        <div class="menu-sub">เช็กกะเข้างานของพนักงาน</div>
      </div>
    </div>
  </div>

  <!-- หน้า 3: นับของ (Daily / Weekly) -->
  <div id="view-count" class="view-section">
    <div class="sub-header">
      <h2 style="font-size: 20px;">📋 บันทึกยอดนับสต็อก</h2>
      <button class="btn-back" onclick="navigate('home')">← กลับหน้าหลัก</button>
    </div>

    <div class="tab-switch">
      <button class="tab-btn active" id="tabDaily" onclick="switchCountCycle('daily')">รายวัน (Daily)</button>
      <button class="tab-btn" id="tabWeekly" onclick="switchCountCycle('weekly')">รายสัปดาห์ (Weekly)</button>
    </div>

    <input type="text" class="search-input" id="countSearch" placeholder="🔍 ค้นหาชื่อสินค้า หรือ รหัส..." oninput="renderCountList()">
    <div class="filter-bar" id="countCatBar"></div>
    <div class="item-list" id="countItemList"></div>

    <div class="bottom-bar">
      <button class="btn-submit" id="btnSaveCount" onclick="submitCount()">ส่งยอดนับเข้า Google Sheets</button>
    </div>
  </div>

  <!-- หน้า 4: สโตร์ -->
  <div id="view-store" class="view-section">
    <div class="sub-header">
      <h2 style="font-size: 20px;">📦 ยอดคงเหลือห้องสโตร์</h2>
      <button class="btn-back" onclick="navigate('home')">← กลับหน้าหลัก</button>
    </div>
    <input type="text" class="search-input" id="storeSearch" placeholder="🔍 ค้นหาสินค้าในสโตร์..." oninput="renderStoreList()">
    <div class="item-list" id="storeItemList"></div>
    <div class="bottom-bar">
      <button class="btn-submit" id="btnSaveStore" onclick="submitStore()">บันทึกยอดสโตร์ลง Google Sheets</button>
    </div>
  </div>

  <!-- หน้า 5: รับของ (Inventory Today) -->
  <div id="view-incoming" class="view-section">
    <div class="sub-header">
      <h2 style="font-size: 20px;">🚚 รายการของเข้าวันนี้</h2>
      <button class="btn-back" onclick="navigate('home')">← กลับหน้าหลัก</button>
    </div>
    <div class="item-list" id="incomingList"></div>
  </div>

  <!-- หน้า 6: ตารางวันนี้ -->
  <div id="view-schedule" class="view-section">
    <div class="sub-header">
      <h2 style="font-size: 20px;">📅 ตารางเข้างานวันนี้</h2>
      <button class="btn-back" onclick="navigate('home')">← กลับหน้าหลัก</button>
    </div>
    <div class="item-list" id="scheduleList"></div>
  </div>

  <script>
    // *** นำ URL ของ Web App จาก Apps Script มาวางแทนที่ตรงนี้ ***
    const SCRIPT_URL = "[(https://script.google.com/macros/s/AKfycbwe-h24CMCM1c92oIrlh_mOaMr6NJFQ8iaMhAJ_Rr958QAe4qJjoEjj-5ERufIIQr6g/exec)";

    let currentUser = localStorage.getItem("oh016_user") || "";
    let countCycle = "daily";
    let countCat = "ทั้งหมด";
    let catalogCache = { daily: null, weekly: null };
    let countInputs = {}; // { id: { full: '', frac: '' } }
    let storeItems = [];  // รายการทั้งหมดจากแท็บ สโตร์

    const defaultStaff = ["บิ๊ก", "น้ำทิพย์", "เมย์", "ต้น", "ฝน", "นิว"];

    function init() {
      document.getElementById("todayDateText").innerText = new Date().toLocaleDateString("th-TH", {
        weekday: "long", year: "numeric", month: "long", day: "numeric"
      });
      renderStaffGrid(defaultStaff);
      if (window.location.hash === "#home" && currentUser) {
        selectUser(currentUser, false);
      } else {
        navigate("who");
      }
    }

    function renderStaffGrid(list) {
      document.getElementById("quickStaffGrid").innerHTML = list.map(name => `
        <div class="staff-card" onclick="selectUser('${name}', true)">
          <div class="avatar">${name.charAt(0)}</div>
          <div style="font-size:14px; font-weight:600;">${name}</div>
        </div>
      `).join("");
    }

    function submitCustomName() {
      const name = document.getElementById("customNameInput").value.trim();
      if (!name) return alert("กรุณาพิมพ์ชื่อเล่นก่อนครับ");
      selectUser(name, true);
    }

    function selectUser(name, goHome = true) {
      currentUser = name;
      localStorage.setItem("oh016_user", name);
      document.getElementById("topUserName").innerText = name;
      document.getElementById("homeUserName").innerText = "สวัสดี, " + name;
      if (goHome) navigate("home");
    }

    function navigate(page) {
      window.location.hash = page;
      document.querySelectorAll(".view-section").forEach(el => el.classList.remove("active"));
      document.getElementById("view-" + page).classList.add("active");
      document.getElementById("topUserBadge").style.display = (page === "who") ? "none" : "block";
    }

    function checkUrl() {
      if (SCRIPT_URL.includes("ใส่_URL")) {
        alert("https://script.google.com/macros/s/AKfycbwe-h24CMCM1c92oIrlh_mOaMr6NJFQ8iaMhAJ_Rr958QAe4qJjoEjj-5ERufIIQr6g/exec);
        return false;
      }
      return true;
    }

    /* ================= 1. นับของ (DAILY / WEEKLY) ================= */
    async function openCountView(cycle) {
      if (!checkUrl()) return;
      navigate("count");
      await switchCountCycle(cycle);
    }

    async function switchCountCycle(cycle) {
      countCycle = cycle;
      countCat = "ทั้งหมด";
      document.getElementById("tabDaily").classList.toggle("active", cycle === "daily");
      document.getElementById("tabWeekly").classList.toggle("active", cycle === "weekly");
      document.getElementById("countSearch").value = "";

      const listEl = document.getElementById("countItemList");
      if (!catalogCache[cycle]) {
        listEl.innerHTML = "<div class='loading'>กำลังโหลดรายการสินค้า...</div>";
        const res = await fetch(`${SCRIPT_URL}?mode=${cycle}`);
        catalogCache[cycle] = await res.json();
      }
      renderCountCategories();
      renderCountList();
    }

    function renderCountCategories() {
      const items = catalogCache[countCycle] || [];
      const cats = ["ทั้งหมด", ...new Set(items.map(i => i.category))];
      document.getElementById("countCatBar").innerHTML = cats.map(c => `
        <div class="cat-pill ${c === countCat ? 'active' : ''}" onclick="setCountCat('${c}')">${c}</div>
      `).join("");
    }

    function setCountCat(c) {
      countCat = c;
      renderCountCategories();
      renderCountList();
    }

    function renderCountList() {
      const listEl = document.getElementById("countItemList");
      const kw = document.getElementById("countSearch").value.toLowerCase().trim();
      let items = catalogCache[countCycle] || [];
      if (countCat !== "ทั้งหมด") items = items.filter(i => i.category === countCat);
      if (kw) items = items.filter(i => i.name.toLowerCase().includes(kw) || i.id.toLowerCase().includes(kw));

      listEl.innerHTML = items.map(item => {
        const key = `${countCycle}_${item.id}`;
        const st = countInputs[key] || { full: "", frac: "" };
        const showFull = ["both", "full", "frac2"].includes(item.count_type);
        const showFrac = ["both", "frac", "frac2"].includes(item.count_type);
        const single = (showFull && showFrac) ? "" : "single";

        let netHtml = "";
        if (item.count_type === "frac2" && st.frac !== "" && Number(st.frac) > 0) {
          const net = Math.max(0, Number(st.frac) - item.tare);
          netHtml = `<div class="net-preview">หักกระปุก ${item.tare}g เหลือสุทธิ: ${net}g</div>`;
        }

        return `
          <div class="item-card">
            <div class="item-name">${item.name}</div>
            <div class="item-meta">
              ${item.category} • หน่วย: ${item.unit}
              ${item.tare > 0 ? `<span class="badge-tare">ตัดกระปุก ${item.tare}g</span>` : ""}
            </div>
            <div class="inputs-row ${single}">
              ${showFull ? `
                <div class="input-box">
                  <label>จำนวนเต็ม (${item.unit})</label>
                  <input type="number" step="any" value="${st.full}" placeholder="0" oninput="onCountInput('${item.id}', 'full', this.value)">
                </div>` : ""}
              ${showFrac ? `
                <div class="input-box">
                  <label>เศษ / น้ำหนักชั่ง</label>
                  <input type="number" step="any" value="${st.frac}" placeholder="0" oninput="onCountInput('${item.id}', 'frac', this.value)">
                  ${netHtml}
                </div>` : ""}
            </div>
          </div>
        `;
      }).join("");
    }

    function onCountInput(id, field, val) {
      const key = `${countCycle}_${id}`;
      if (!countInputs[key]) countInputs[key] = { full: "", frac: "" };
      countInputs[key][field] = val;
      const item = (catalogCache[countCycle] || []).find(i => i.id === id);
      if (item && item.count_type === "frac2" && field === "frac") renderCountList();
    }

    async function submitCount() {
      const catalog = catalogCache[countCycle] || [];
      if (!catalog.length) return;

      const btn = document.getElementById("btnSaveCount");
      btn.disabled = true;
      btn.innerText = "กำลังส่งข้อมูล...";

      // สร้างโครงสร้าง payload ตามที่ saveCount_() ใน Code.gs V8.2 กำหนด
      const items = catalog.map(item => {
        const st = countInputs[`${countCycle}_${item.id}`] || { full: "", frac: "" };
        const full = st.full !== "" ? Number(st.full) : 0;
        const rawFrac = st.frac !== "" ? Number(st.frac) : 0;
        const isFrac2 = item.count_type === "frac2";
        const netFrac = isFrac2 ? (rawFrac > 0 ? Math.max(0, rawFrac - item.tare) : 0) : 0;

        return {
          id: item.id,
          name: item.name,
          category: item.category,
          today: {
            full: full,
            frac_normal: isFrac2 ? 0 : rawFrac,
            frac_tare_net: netFrac
          }
        };
      });

      const submissionId = "oj016-" + Date.now() + "-" + Math.random().toString(36).substring(2, 10);

      try {
        const res = await fetch(SCRIPT_URL, {
          method: "POST",
          body: JSON.stringify({ mode: countCycle, items: items, submissionId: submissionId })
        });
        const result = await res.json();
        if (result.status === "success") {
          alert(`ส่งยอดนับ ${countCycle.toUpperCase()} เรียบร้อย (${result.count} รายการ)`);
          navigate("home");
        } else {
          alert("เกิดข้อผิดพลาด: " + result.message);
        }
      } catch (e) {
        alert("ส่งข้อมูลไม่สำเร็จ กรุณาลองใหม่อีกครั้ง");
      } finally {
        btn.disabled = false;
        btn.innerText = "ส่งยอดนับเข้า Google Sheets";
      }
    }

    /* ================= 2. สโตร์ (STORE) ================= */
    async function openStoreView() {
      if (!checkUrl()) return;
      navigate("store");
      const listEl = document.getElementById("storeItemList");
      listEl.innerHTML = "<div class='loading'>กำลังโหลดข้อมูลสโตร์...</div>";
      const res = await fetch(`${SCRIPT_URL}?mode=store`);
      const data = await res.json();
      storeItems = data.items || [];
      renderStoreList();
    }

    function renderStoreList() {
      const kw = document.getElementById("storeSearch").value.toLowerCase().trim();
      const filtered = kw
        ? storeItems.filter(i => i.name.toLowerCase().includes(kw) || i.id.toLowerCase().includes(kw))
        : storeItems;

      document.getElementById("storeItemList").innerHTML = filtered.map(item => `
        <div class="item-card">
          <div class="item-name">${item.name}</div>
          <div class="item-meta">รหัส: ${item.id} • อัปเดตล่าสุดโดย: <strong>${item.updatedBy || '-'}</strong></div>
          <div class="inputs-row single">
            <div class="input-box">
              <label>ยอดคงเหลือในสโตร์ (${item.unit})</label>
              <input type="number" step="any" value="${item.stock}" oninput="onStoreChange('${item.id}', this.value)">
            </div>
          </div>
        </div>
      `).join("");
    }

    function onStoreChange(id, val) {
      const target = storeItems.find(i => i.id === id);
      if (target) {
        target.stock = Number(val) || 0;
        target.updatedBy = currentUser;
        target.updatedAt = new Date().toISOString();
      }
    }

    async function submitStore() {
      const btn = document.getElementById("btnSaveStore");
      btn.disabled = true;
      btn.innerText = "กำลังบันทึกยอดสโตร์...";

      try {
        const res = await fetch(SCRIPT_URL, {
          method: "POST",
          body: JSON.stringify({ mode: "storeSave", operator: currentUser, items: storeItems })
        });
        const result = await res.json();
        if (result.status === "success") {
          alert("บันทึกยอดสโตร์เรียบร้อย!");
          navigate("home");
        } else {
          alert("เกิดข้อผิดพลาด: " + result.message);
        }
      } catch (e) {
        alert("บันทึกไม่สำเร็จ กรุณาลองใหม่");
      } finally {
        btn.disabled = false;
        btn.innerText = "บันทึกยอดสโตร์ลง Google Sheets";
      }
    }

    /* ================= 3. รับของ (INVENTORY TODAY) ================= */
    async function openIncomingView() {
      if (!checkUrl()) return;
      navigate("incoming");
      const listEl = document.getElementById("incomingList");
      listEl.innerHTML = "<div class='loading'>กำลังดึงใบเบิกของเข้าจากคลังกลาง...</div>";

      try {
        const res = await fetch(`${SCRIPT_URL}?mode=inventoryToday`);
        const data = await res.json();
        const docs = data.documents || [];
        if (!docs.length) {
          listEl.innerHTML = "<div class='loading'>ไม่มีรายการของเข้าสำหรับวันนี้</div>";
          return;
        }
        listEl.innerHTML = docs.map(doc => `
          <div class="item-card">
            <div class="item-name">เลขที่เอกสาร: ${doc.document_no} (${doc.warehouse_name})</div>
            <div class="item-meta">วันที่ส่ง: ${doc.delivery_date} ${doc.delivery_time}</div>
            ${doc.items.map(x => `
              <div style="display:flex; justify-content:space-between; padding:6px 0; border-top:1px solid #f0f0f0; font-size:13px;">
                <span>${x.rm_master_name}</span>
                <strong>${x.request_qty} ${x.unit}</strong>
              </div>
            `).join("")}
          </div>
        `).join("");
      } catch (e) {
        listEl.innerHTML = "<div class='loading'>ไม่สามารถเชื่อมต่อระบบคลังกลางได้</div>";
      }
    }

    /* ================= 4. ตารางวันนี้ (SCHEDULE) ================= */
    async function openScheduleView() {
      if (!checkUrl()) return;
      navigate("schedule");
      const listEl = document.getElementById("scheduleList");
      listEl.innerHTML = "<div class='loading'>กำลังโหลดตารางเข้างาน...</div>";

      // คำนวณรอบวันที่ 21 ของเดือนปัจจุบันหรือเดือนก่อน
      const now = new Date();
      let y = now.getFullYear(), m = now.getMonth() + 1;
      if (now.getDate() < 21) { m -= 1; if (m === 0) { m = 12; y -= 1; } }
      const cycle = `${y}-${String(m).padStart(2, "0")}-21`;
      const todayStr = now.toISOString().slice(0, 10);

      try {
        const res = await fetch(`${SCRIPT_URL}?mode=scheduleSheetPreview&cycle=${cycle}`);
        const data = await res.json();
        if (data.status !== "success") throw new Error(data.message);

        const dayIdx = data.dates.indexOf(todayStr);
        listEl.innerHTML = data.employees.map(emp => `
          <div class="item-card" style="display:flex; justify-content:space-between; align-items:center;">
            <div><strong>รหัสพนักงาน: ${emp.code}</strong></div>
            <div style="color:#2d4c3e; font-weight:600;">กะวันนี้: ${dayIdx >= 0 ? (emp.shifts[dayIdx] || "หยุด") : "-"}</div>
          </div>
        `).join("");
      } catch (e) {
        listEl.innerHTML = "<div class='loading'>ไม่พบข้อมูลตารางงานในรอบปัจจุบัน</div>";
      }
    }

    init();
  </script>
</body>
</html>
