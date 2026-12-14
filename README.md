<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>OH Store Hub</title>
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
    body { background-color: var(--bg-color); color: var(--text-dark); padding: 20px; max-width: 1100px; margin: auto; }
    
    /* Header */
    .top-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
    .brand { font-weight: 700; color: #8c7a6b; letter-spacing: 1px; font-size: 14px; }
    .staff-badge { background: #fff; padding: 6px 14px; border-radius: 20px; font-size: 13px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); cursor: pointer; border: 1px solid #eee; }

    /* Layout Grid */
    .main-grid { display: grid; grid-template-columns: 1fr 2fr; gap: 24px; }
    @media (max-width: 768px) { .main-grid { grid-template-columns: 1fr; } }

    /* Left Greeting */
    .greeting-box { padding: 10px 0; }
    .greeting-sub { font-size: 13px; color: #b88655; margin-bottom: 4px; }
    .greeting-name { font-size: 42px; font-weight: 700; line-height: 1.2; margin-bottom: 8px; }
    .greeting-status { font-size: 14px; color: var(--text-muted); margin-bottom: 16px; }
    .date-pill { display: inline-flex; align-items: center; gap: 8px; font-size: 13px; color: #555; margin-bottom: 16px; }
    .btn-change-user { background: #fff; border: 1px solid #ddd; padding: 8px 16px; border-radius: 10px; font-size: 13px; cursor: pointer; }

    /* Right Dashboard */
    .hero-card {
      background: var(--green-card); color: #fff; border-radius: 20px; padding: 28px;
      position: relative; overflow: hidden; margin-bottom: 24px; box-shadow: 0 8px 20px rgba(45,76,62,0.15);
    }
    .hero-tag { background: rgba(255,255,255,0.15); display: inline-block; padding: 4px 12px; border-radius: 12px; font-size: 11px; letter-spacing: 1px; margin-bottom: 14px; }
    .hero-title { font-size: 24px; font-weight: 600; margin-bottom: 4px; }
    .hero-desc { font-size: 13px; opacity: 0.85; margin-bottom: 24px; }
    .hero-footer { font-size: 28px; font-weight: 700; }
    .hero-footer span { font-size: 13px; font-weight: 400; opacity: 0.8; }

    .section-label { font-size: 14px; font-weight: 600; margin-bottom: 12px; }
    .section-label span { font-weight: 400; color: var(--text-muted); font-size: 12px; margin-left: 6px; }

    .menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .menu-card {
      padding: 20px; border-radius: 16px; cursor: pointer; transition: transform 0.15s, box-shadow 0.15s;
      border: 1px solid rgba(0,0,0,0.03);
    }
    .menu-card:hover { transform: translateY(-2px); box-shadow: 0 6px 15px rgba(0,0,0,0.06); }
    .card-blue { background: var(--blue-card); }
    .card-green { background: var(--green-light); }
    .card-orange { background: var(--orange-card); }
    .card-purple { background: var(--purple-card); }
    .menu-icon { font-size: 22px; margin-bottom: 12px; }
    .menu-title { font-size: 16px; font-weight: 600; margin-bottom: 2px; }
    .menu-sub { font-size: 12px; color: var(--text-muted); }

    /* Modal / Form Popup */
    .modal-overlay {
      display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.45);
      justify-content: center; align-items: center; padding: 16px; z-index: 100;
    }
    .modal-box {
      background: #fff; width: 100%; max-width: 440px; border-radius: 20px; padding: 24px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15); animation: fadeIn 0.2s ease;
    }
    @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
    .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
    .modal-title { font-size: 18px; font-weight: 600; }
    .close-btn { background: none; border: none; font-size: 22px; cursor: pointer; color: #888; }
    .form-group { margin-bottom: 14px; }
    .form-group label { display: block; font-size: 13px; margin-bottom: 6px; font-weight: 500; }
    .form-group input, .form-group select {
      width: 100%; padding: 10px 12px; border: 1px solid #ddd; border-radius: 10px; font-size: 14px;
    }
    .btn-submit {
      width: 100%; background: var(--green-card); color: #fff; border: none; padding: 12px;
      border-radius: 12px; font-size: 15px; font-weight: 500; cursor: pointer; margin-top: 8px;
    }
    .btn-submit:disabled { background: #999; }
    .schedule-item { padding: 10px; border-bottom: 1px solid #eee; font-size: 14px; display: flex; justify-content: space-between; }
  </style>
</head>
<body>

  <div class="top-bar">
    <div class="brand">OH STORE HUB</div>
    <div class="staff-badge" onclick="changeUser()">👤 <span id="topUserName">พนักงาน</span> • เปลี่ยนคน</div>
  </div>

  <div class="main-grid">
    <!-- Left Column -->
    <div class="greeting-box">
      <div class="greeting-sub">ยินดีต้อนรับ</div>
      <div class="greeting-name" id="mainUserName">บิ๊ก</div>
      <div class="greeting-status" id="userShiftText">กำลังโหลดตารางงาน...</div>
      <div class="date-pill">📅 <span id="todayDate"></span></div><br>
      <button class="btn-change-user" onclick="changeUser()">✏️ เปลี่ยนชื่อผู้ใช้งาน</button>
    </div>

    <!-- Right Column -->
    <div>
      <div class="hero-card">
        <div class="hero-tag">MY SCHEDULE</div>
        <div class="hero-title">ตารางของฉัน</div>
        <div class="hero-desc" id="heroShiftDetail">ตรวจสอบตารางเข้างานประจำสัปดาห์</div>
        <div class="hero-footer">7 <span>วันข้างหน้า</span></div>
      </div>

      <div class="section-label">งานประจำร้าน <span>เปิดใช้งานได้ทันทีผ่านมือถือ</span></div>
      <div class="menu-grid">
        <div class="menu-card card-blue" onclick="openScheduleModal()">
          <div class="menu-icon">📅</div>
          <div class="menu-title">ตารางวันนี้</div>
          <div class="menu-sub">ดูคนเข้างานในร้าน</div>
        </div>
        <div class="menu-card card-green" onclick="openModal('stockModal')">
          <div class="menu-icon">📋</div>
          <div class="menu-title">นับของ</div>
          <div class="menu-sub">บันทึกยอดนับสต็อก</div>
        </div>
        <div class="menu-card card-orange" onclick="openStoreModal('เบิกของ')">
          <div class="menu-icon">📦</div>
          <div class="menu-title">สโตร์</div>
          <div class="menu-sub">บันทึกเบิกของใช้ในร้าน</div>
        </div>
        <div class="menu-card card-purple" onclick="openStoreModal('รับของเข้า')">
          <div class="menu-icon">🚚</div>
          <div class="menu-title">รับของ</div>
          <div class="menu-sub">ตรวจรายการของเข้า</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Modal: นับของ -->
  <div class="modal-overlay" id="stockModal">
    <div class="modal-box">
      <div class="modal-header">
        <div class="modal-title">📋 บันทึกยอดนับสต็อก</div>
        <button class="close-btn" onclick="closeModal('stockModal')">&times;</button>
      </div>
      <div class="form-group">
        <label>ชื่อสินค้า / วัตถุดิบ</label>
        <input type="text" id="stockItem" placeholder="เช่น ผักสลัด, กล่องใส่อาหาร, แก้วน้ำ">
      </div>
      <div class="form-group">
        <label>จำนวนที่นับได้</label>
        <input type="number" id="stockQty" placeholder="0">
      </div>
      <div class="form-group">
        <label>หน่วยนับ</label>
        <select id="stockUnit">
          <option value="ชิ้น/อัน">ชิ้น / อัน</option>
          <option value="แพ็ค">แพ็ค</option>
          <option value="กล่อง/ลัง">กล่อง / ลัง</option>
          <option value="กิโลกรัม">กิโลกรัม</option>
        </select>
      </div>
      <button class="btn-submit" id="btnSaveStock" onclick="submitStock()">บันทึกยอดลง Google Sheets</button>
    </div>
  </div>

  <!-- Modal: สโตร์ (เบิก/รับของ) -->
  <div class="modal-overlay" id="storeModal">
    <div class="modal-box">
      <div class="modal-header">
        <div class="modal-title" id="storeModalTitle">📦 เบิกของ / รับของ</div>
        <button class="close-btn" onclick="closeModal('storeModal')">&times;</button>
      </div>
      <input type="hidden" id="storeType">
      <div class="form-group">
        <label>รายการสินค้า</label>
        <input type="text" id="storeItem" placeholder="ระบุชื่อสินค้า">
      </div>
      <div class="form-group">
        <label>จำนวน</label>
        <input type="number" id="storeQty" placeholder="0">
      </div>
      <div class="form-group">
        <label>หมายเหตุ (ถ้ามี)</label>
        <input type="text" id="storeNote" placeholder="เช่น เบิกใช้รอบเย็น / รับจากซัพพลายเออร์">
      </div>
      <button class="btn-submit" id="btnSaveStore" onclick="submitStore()">บันทึกรายการ</button>
    </div>
  </div>

  <!-- Modal: ตารางวันนี้ -->
  <div class="modal-overlay" id="scheduleModal">
    <div class="modal-box">
      <div class="modal-header">
        <div class="modal-title">📅 ตารางคนเข้างาน</div>
        <button class="close-btn" onclick="closeModal('scheduleModal')">&times;</button>
      </div>
      <div id="scheduleList">กำลังโหลดข้อมูล...</div>
    </div>
  </div>

  <script>
    // *** นำ URL ของ Google Apps Script มาวางตรงนี้ ***
    const SCRIPT_URL = "ใส่_URL_ของ_APPS_SCRIPT_ที่นี่";

    // ตั้งค่าชื่อพนักงานและวันที่
    let currentUser = localStorage.getItem("oh_staff_name") || "บิ๊ก";
    function updateUserUI() {
      document.getElementById("mainUserName").innerText = currentUser;
      document.getElementById("topUserName").innerText = currentUser;
    }
    function changeUser() {
      const name = prompt("กรุณาใส่ชื่อเล่นพนักงาน:", currentUser);
      if (name && name.trim() !== "") {
        currentUser = name.trim();
        localStorage.setItem("oh_staff_name", currentUser);
        updateUserUI();
        loadSchedule();
      }
    }

    const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
    document.getElementById("todayDate").innerText = new Date().toLocaleDateString('th-TH', options);
    updateUserUI();

    // จัดการ Popup
    function openModal(id) { document.getElementById(id).style.display = "flex"; }
    function closeModal(id) { document.getElementById(id).style.display = "none"; }
    function openStoreModal(type) {
      document.getElementById("storeType").value = type;
      document.getElementById("storeModalTitle").innerText = (type === 'เบิกของ' ? '📦 ' : '🚚 ') + type;
      openModal("storeModal");
    }

    // ดึงข้อมูลตารางงานจาก Google Sheets
    let scheduleData = [];
    async function loadSchedule() {
      if (SCRIPT_URL.includes("ใส่_URL")) {
        document.getElementById("userShiftText").innerText = "ยังไม่ได้เชื่อมต่อ Google Sheets";
        return;
      }
      try {
        const res = await fetch(SCRIPT_URL);
        scheduleData = await res.json();
        const myShift = scheduleData.find(row => row["ชื่อพนักงาน"] === currentUser);
        if (myShift) {
          document.getElementById("userShiftText").innerText = `กะงาน: ${myShift["เวลาเข้างาน"]} (${myShift["ตำแหน่ง/หน้าที่"]})`;
          document.getElementById("heroShiftDetail").innerText = `${currentUser} • เข้างาน ${myShift["เวลาเข้างาน"]}`;
        } else {
          document.getElementById("userShiftText").innerText = "วันนี้ยังไม่มีชื่อในตารางงาน";
          document.getElementById("heroShiftDetail").innerText = `${currentUser} • ยังไม่กำหนดกะงาน`;
        }
      } catch (e) {
        document.getElementById("userShiftText").innerText = "โหลดตารางไม่สำเร็จ";
      }
    }

    function openScheduleModal() {
      openModal("scheduleModal");
      const listEl = document.getElementById("scheduleList");
      if (scheduleData.length === 0) {
        listEl.innerHTML = "<p style='color:#888; font-size:14px;'>ไม่พบข้อมูลตารางงานใน Google Sheets</p>";
        return;
      }
      listEl.innerHTML = scheduleData.map(row => `
        <div class="schedule-item">
          <div><strong>${row["ชื่อพนักงาน"]}</strong> <span style="color:#666; font-size:12px;">(${row["ตำแหน่ง/หน้าที่"]})</span></div>
          <div style="color:#2d4c3e; font-weight:500;">${row["เวลาเข้างาน"]}</div>
        </div>
      `).join("");
    }

    // ส่งข้อมูลนับสต็อก
    async function submitStock() {
      const item = document.getElementById("stockItem").value.trim();
      const qty = document.getElementById("stockQty").value;
      const unit = document.getElementById("stockUnit").value;
      if (!item || !qty) return alert("กรุณากรอกชื่อสินค้าและจำนวนให้ครบครับ");

      const btn = document.getElementById("btnSaveStock");
      btn.disabled = true; btn.innerText = "กำลังบันทึก...";

      await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: "stock", staff: currentUser, item, qty, unit })
      });

      alert("บันทึกยอดนับสต็อกเรียบร้อย!");
      document.getElementById("stockItem").value = "";
      document.getElementById("stockQty").value = "";
      btn.disabled = false; btn.innerText = "บันทึกยอดลง Google Sheets";
      closeModal("stockModal");
    }

    // ส่งข้อมูลสโตร์ (เบิก/รับของ)
    async function submitStore() {
      const type = document.getElementById("storeType").value;
      const item = document.getElementById("storeItem").value.trim();
      const qty = document.getElementById("storeQty").value;
      const note = document.getElementById("storeNote").value.trim();
      if (!item || !qty) return alert("กรุณากรอกรายการสินค้าและจำนวนให้ครบครับ");

      const btn = document.getElementById("btnSaveStore");
      btn.disabled = true; btn.innerText = "กำลังบันทึก...";

      await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: "store", type, staff: currentUser, item, qty, note })
      });

      alert(`บันทึกข้อมูล "${type}" เรียบร้อย!`);
      document.getElementById("storeItem").value = "";
      document.getElementById("storeQty").value = "";
      document.getElementById("storeNote").value = "";
      btn.disabled = false; btn.innerText = "บันทึกรายการ";
      closeModal("storeModal");
    }

    loadSchedule();
  </script>
</body>
</html>
