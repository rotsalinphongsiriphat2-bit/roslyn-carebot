<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My AI Body Care Assistant</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh; padding: 20px;
        }
        .container { max-width: 900px; margin: 0 auto; background: white; border-radius: 20px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); overflow: hidden; }
        .header { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); color: white; padding: 30px; text-align: center; }
        .header h1 { font-size: 2.5em; margin-bottom: 10px; }
        .content { padding: 30px; }
        .section { display: none; animation: fadeIn 0.5s; }
        .section.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .form-group { margin-bottom: 16px; }
        label { display: block; margin-bottom: 8px; color: #333; font-weight: 600; }
        input, select { width: 100%; padding: 12px; border: 2px solid #e0e0e0; border-radius: 10px; font-size: 16px; transition: border-color 0.3s; }
        input:focus, select:focus { outline: none; border-color: #43e97b; }
        .btn { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); color: white; padding: 12px 20px; border: none; border-radius: 10px; font-size: 16px; cursor: pointer; transition: transform 0.15s; margin: 8px 6px; }
        .btn:hover { transform: translateY(-2px); box-shadow: 0 5px 20px rgba(67, 233, 123, 0.25); }
        .btn-secondary { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
        .result-card { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); color: white; padding: 24px; border-radius: 12px; text-align: center; margin: 16px 0; }
        .result-card h2 { font-size: 2.6em; margin: 6px 0; }
        .menu-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; margin: 18px 0; }
        .menu-item { background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%); padding: 16px; border-radius: 12px; box-shadow: 0 5px 15px rgba(0,0,0,0.06); }
        .exercise-item { background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%); padding: 16px; border-radius: 12px; margin: 12px 0; }
        .chat-box { background: #f5f5f5; border-radius: 12px; padding: 16px; height: 320px; overflow-y: auto; margin-bottom: 12px; }
        .message { margin: 8px 0; padding: 10px 14px; border-radius: 16px; max-width: 80%; word-wrap: break-word; }
        .user-message { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; margin-left: auto; text-align: right; }
        .ai-message { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); color: white; }
        .chat-input { display: flex; gap: 10px; }
        .chat-input input { flex: 1; }
        .report { background: white; padding: 20px; border-radius: 12px; border: 3px solid #43e97b; }
        .report-section { margin: 12px 0; padding: 12px; background: linear-gradient(135deg, #e0f7fa 0%, #e1f5fe 100%); border-radius: 8px; }
        .nav-buttons { display: flex; justify-content: center; flex-wrap: wrap; margin: 14px 0; }
        .error { background: #ffecec; color: #cc0000; padding: 10px; border-radius: 8px; margin-bottom: 10px; display: none; }
        .sr-only { position: absolute; left: -10000px; top: auto; width: 1px; height: 1px; overflow: hidden; }
        /* Print styling */
        @media print {
            body { background: white; }
            .container { box-shadow: none; border-radius: 0; }
            .header, .nav-buttons, .btn { display: none !important; }
            .report { border: none; }
        }
    </style>
</head>
<body>
    <div class="container" role="main">
        <div class="header" role="banner">
            <h1>🏃‍♀️ My AI Body Care Assistant</h1>
            <p>ผู้ช่วยดูแลสุขภาพส่วนบุคคลของคุณ</p>
        </div>

        <div class="content">
            <!-- Section 1: Profile -->
            <section class="section active" id="profile-section" aria-labelledby="profile-title">
                <h2 id="profile-title">📝 กรอกข้อมูลส่วนตัว</h2>
                <div id="form-error" class="error" role="alert" aria-live="assertive"></div>

                <div class="form-group">
                    <label for="age">อายุ (ปี)</label>
                    <input id="age" type="number" inputmode="numeric" min="5" max="120" step="1" aria-describedby="age-desc" placeholder="เช่น 25">
                    <div id="age-desc" class="sr-only">ระบุอายุเป็นจำนวนเต็มระหว่าง 5 ถึง 120</div>
                </div>

                <div class="form-group">
                    <label for="gender">เพศ</label>
                    <select id="gender" aria-required="true">
                        <option value="">เลือกเพศ</option>
                        <option value="male">ชาย</option>
                        <option value="female">หญิง</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="weight">น้ำหนัก (กิโลกรัม)</label>
                    <input id="weight" type="number" inputmode="decimal" min="20" max="300" step="0.1" placeholder="เช่น 65">
                </div>

                <div class="form-group">
                    <label for="height">ส่วนสูง (เซนติเมตร)</label>
                    <input id="height" type="number" inputmode="decimal" min="80" max="250" step="0.1" placeholder="เช่น 170">
                </div>

                <div class="form-group">
                    <label for="activity">ระดับกิจกรรมในชีวิตประจำวัน</label>
                    <select id="activity" aria-required="true">
                        <option value="">เลือกระดับกิจกรรม</option>
                        <option value="1.2">นั่งทำงาน ไม่ค่อยเคลื่อนไหว</option>
                        <option value="1.375">ออกกำลังกายเบาๆ 1-3 วัน/สัปดาห์</option>
                        <option value="1.55">ออกกำลังกายปานกลาง 3-5 วัน/สัปดาห์</option>
                        <option value="1.725">ออกกำลังกายหนัก 6-7 วัน/สัปดาห์</option>
                        <option value="1.9">ออกกำลังกายหนักมาก หรือทำงานหนัก</option>
                    </select>
                </div>

                <div class="nav-buttons" aria-hidden="false">
                    <button id="calc-btn" class="btn" type="button">คำนวณแคลอรี่</button>
                    <button id="clear-btn" class="btn btn-secondary" type="button">ล้างข้อมูล</button>
                </div>
            </section>

            <!-- Section 2: Calories -->
            <section class="section" id="calorie-section" aria-labelledby="calorie-title" tabindex="-1">
                <div class="result-card" role="region" aria-labelledby="calorie-title">
                    <h3 id="calorie-title">🔥 แคลอรี่ที่เหมาะสมต่อวัน</h3>
                    <h2 id="calorie-result" aria-live="polite">0</h2>
                    <p>กิโลแคลอรี่</p>
                </div>
                <div class="nav-buttons">
                    <button id="menu-btn" class="btn" type="button">🍽️ แนะนำเมนูอาหาร</button>
                    <button id="exercise-btn" class="btn" type="button">💪 แนะนำท่าออกกำลังกาย</button>
                    <button id="chat-btn" class="btn" type="button">💬 คุยกับ AI ผู้เชี่ยวชาญ</button>
                    <button id="report-btn" class="btn btn-secondary" type="button">📊 สรุปรายงาน</button>
                </div>
            </section>

            <!-- Section 3: Menu -->
            <section class="section" id="menu-section" aria-labelledby="menu-title" tabindex="-1">
                <h2 id="menu-title">🍽️ แนะนำเมนูอาหาร</h2>
                <div class="menu-grid" id="menu-list" role="list"></div>
                <div class="nav-buttons">
                    <button class="btn btn-secondary" id="back-from-menu" type="button">← กลับ</button>
                </div>
            </section>

            <!-- Section 4: Exercise -->
            <section class="section" id="exercise-section" aria-labelledby="exercise-title" tabindex="-1">
                <h2 id="exercise-title">💪 แนะนำท่าออกกำลังกาย</h2>
                <div id="exercise-list" role="list"></div>
                <div class="nav-buttons">
                    <button class="btn btn-secondary" id="back-from-ex" type="button">← กลับ</button>
                </div>
            </section>

            <!-- Section 5: Chat -->
            <section class="section" id="chat-section" aria-labelledby="chat-title" tabindex="-1">
                <h2 id="chat-title">💬 คุยกับ AI ผู้เชี่ยวชาญ</h2>
                <div class="chat-box" id="chat-box" role="log" aria-live="polite"></div>
                <div class="chat-input">
                    <input id="chat-input" type="text" aria-label="พิมพ์ข้อความของคุณ" placeholder="พิมพ์ข้อความของคุณ..." />
                    <button id="send-btn" class="btn" type="button">ส่ง</button>
                </div>
                <div class="nav-buttons">
                    <button class="btn btn-secondary" id="back-from-chat" type="button">← กลับ</button>
                    <button class="btn" id="clear-chat" type="button">ล้างการสนทนา</button>
                </div>
            </section>

            <!-- Section 6: Report -->
            <section class="section" id="report-section" aria-labelledby="report-title" tabindex="-1">
                <div class="report" role="region" aria-labelledby="report-title">
                    <h2 id="report-title" style="text-align:center; color:#43e97b">📊 รายงานสรุปสุขภาพส่วนบุคคล</h2>
                    <div id="report-content"></div>
                </div>
                <div class="nav-buttons">
                    <button class="btn btn-secondary" id="back-from-report" type="button">← กลับ</button>
                    <button class="btn" id="print-btn" type="button">🖨️ พิมพ์รายงาน</button>
                </div>
            </section>
        </div>
    </div>

    <script>
        // ======= Helpers =======
        const qs = sel => document.querySelector(sel);
        const qsa = sel => Array.from(document.querySelectorAll(sel));

        // ======= State and Storage =======
        const STORAGE_KEY = 'ai-bodycare:user';
        const CHAT_KEY = 'ai-bodycare:chat';

        let userData = {};
        let messages = [];

        // ======= Sections =======
        function showSection(id) {
            qsa('.section').forEach(s => s.classList.remove('active'));
            const el = qs(`#${id}`);
            if (el) {
                el.classList.add('active');
                // move focus for accessibility
                el.focus();
            }
        }

        function showError(msg) {
            const err = qs('#form-error');
            if (!msg) { err.style.display = 'none'; err.textContent = ''; return; }
            err.textContent = msg;
            err.style.display = 'block';
        }

        // ======= Load / Save =======
        function loadUser() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return;
                userData = JSON.parse(raw);
                // populate fields
                if (userData.age) qs('#age').value = userData.age;
                if (userData.gender) qs('#gender').value = userData.gender;
                if (userData.weight) qs('#weight').value = userData.weight;
                if (userData.height) qs('#height').value = userData.height;
                if (userData.activity) qs('#activity').value = userData.activity;
                if (userData.calories) qs('#calorie-result').textContent = userData.calories;
            } catch (e) {
                console.warn('ไม่สามารถโหลดข้อมูลผู้ใช้', e);
            }
        }

        function saveUser() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(userData));
            } catch (e) { console.warn('ไม่สามารถบันทึกข้อมูลผู้ใช้', e); }
        }

        function clearUser() {
            userData = {};
            localStorage.removeItem(STORAGE_KEY);
            qs('#age').value = '';
            qs('#gender').value = '';
            qs('#weight').value = '';
            qs('#height').value = '';
            qs('#activity').value = '';
            qs('#calorie-result').textContent = '0';
            showSection('profile-section');
            showError('');
        }

        // ======= Validation and Calculation =======
        function validateInputs(age, gender, weight, height, activity) {
            if (Number.isNaN(age) || age < 5 || age > 120) return 'กรุณาระบุอายุที่ถูกต้อง (5-120 ปี)';
            if (!gender) return 'กรุณาเลือกเพศ';
            if (Number.isNaN(weight) || weight < 20 || weight > 300) return 'กรุณาระบุน้ำหนักที่ถูกต้อง (20-300 กก.)';
            if (Number.isNaN(height) || height < 80 || height > 250) return 'กรุณาระบุส่วนสูงที่ถูกต้อง (80-250 ซม.)';
            if (Number.isNaN(activity)) return 'กรุณาเลือกระดับกิจกรรม';
            return '';
        }

        function calculateCalories() {
            showError('');
            const age = parseInt(qs('#age').value, 10);
            const gender = qs('#gender').value;
            const weight = parseFloat(qs('#weight').value);
            const height = parseFloat(qs('#height').value);
            const activity = parseFloat(qs('#activity').value);

            const err = validateInputs(age, gender, weight, height, activity);
            if (err) { showError(err); return; }

            // Mifflin-St Jeor
            let bmr = 0;
            if (gender === 'male') {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) + 5;
            } else {
                bmr = (10 * weight) + (6.25 * height) - (5 * age) - 161;
            }
            const tdee = Math.round(bmr * activity);

            userData = { age, gender, weight, height, activity, calories: tdee, bmr: Math.round(bmr) };
            saveUser();

            qs('#calorie-result').textContent = tdee;
            generateMenuSuggestions();
            generateExerciseSuggestions();
            showSection('calorie-section');
        }

        // ======= Menus & Exercises =======
        function generateMenuSuggestions() {
            const menus = [
                { name: 'ข้าวกล้องผัดผักรวม', cal: 350, protein: '12g', desc: 'อุดมด้วยใยอาหาร วิตามินและแร่ธาตุ' },
                { name: 'สลัดไก่ย่าง', cal: 280, protein: '30g', desc: 'โปรตีนสูง ไขมันต่ำ เหมาะกับการลดน้ำหนัก' },
                { name: 'ปลาแซลมอนย่าง', cal: 400, protein: '35g', desc: 'อุดมไปด้วย Omega-3 ดีต่อหัวใจ' },
                { name: 'ไข่ขาวกับผักโขม', cal: 180, protein: '20g', desc: 'โปรตีนสูง แคลอรี่ต่ำ' },
                { name: 'ข้าวเหนียวมะม่วง (เวอร์ชันสุขภาพ)', cal: 320, protein: '5g', desc: 'ใช้น้ำตาลน้อย กะทิไขมันต่ำ' },
                { name: 'ต้มยำกุ้งน้ำใส', cal: 200, protein: '18g', desc: 'อุดมโปรตีน แคลอรี่ไม่สูง' }
            ];

            const menuList = qs('#menu-list');
            menuList.innerHTML = menus.map(menu => `
                <div class="menu-item" role="listitem">
                    <h3>${menu.name}</h3>
                    <p><strong>🔥 ${menu.cal} แคลอรี่</strong></p>
                    <p><strong>💪 โปรตีน ${menu.protein}</strong></p>
                    <p>${menu.desc}</p>
                </div>
            `).join('');
        }

        function generateExerciseSuggestions() {
            const exercises = [
                { name: 'วิ่งเหยาะๆ', duration: '30 นาที', cal: 300, desc: 'เผาผลาญไขมัน เสริมสร้างระบบหัวใจและหลอดเลือด' },
                { name: 'Planks', duration: '3 เซต (แต่ละเซต 1 นาที)', cal: 100, desc: 'เสริมสร้างกล้ามเนื้อหน้าท้องและแก่นกลางลำตัว' },
                { name: 'สควอท (Squats)', duration: '3 เซต (แต่ละเซต 15 ครั้ง)', cal: 150, desc: 'เสริมสร้างกล้ามเนื้อขาและสะโพก' },
                { name: 'ว่ายน้ำ', duration: '30 นาที', cal: 350, desc: 'ออกกำลังกายแบบไม่กระทบข้อต่อ ดีต่อหัวใจ' },
                { name: 'โยคะ', duration: '45 นาที', cal: 180, desc: 'ยืดเหยียดกล้ามเนื้อ ผ่อนคลายจิตใจ' },
                { name: 'ปั่นจักรยาน', duration: '40 นาที', cal: 320, desc: 'เสริมสร้างกล้ามเนื้อขา เผาผลาญแคลอรี่สูง' }
            ];

            const exerciseList = qs('#exercise-list');
            exerciseList.innerHTML = exercises.map(ex => `
                <div class="exercise-item" role="listitem">
                    <h3>${ex.name}</h3>
                    <p><strong>⏱️ ${ex.duration}</strong></p>
                    <p><strong>🔥 เผาผลาญ ~${ex.cal} แคลอรี่</strong></p>
                    <p>${ex.desc}</p>
                </div>
            `).join('');
        }

        // ======= Chat (simple local) =======
        function loadChat() {
            try {
                const raw = sessionStorage.getItem(CHAT_KEY);
                messages = raw ? JSON.parse(raw) : [];
            } catch (e) { messages = []; }

            const box = qs('#chat-box');
            box.innerHTML = '';
            if (messages.length === 0) {
                appendAiMessage('สวัสดีค่ะ! ฉันคือ AI ผู้ช่วยด้านสุขภาพ มีอะไรให้ช่วยไหมคะ?');
            } else {
                messages.forEach(m => {
                    const cls = m.from === 'user' ? 'user-message' : 'ai-message';
                    const el = document.createElement('div');
                    el.className = `message ${cls}`;
                    el.textContent = m.text;
                    box.appendChild(el);
                });
            }
            box.scrollTop = box.scrollHeight;
        }

        function persistChat() {
            try { sessionStorage.setItem(CHAT_KEY, JSON.stringify(messages)); } catch (e) {}
        }

        function appendUserMessage(text) {
            const box = qs('#chat-box');
            const el = document.createElement('div');
            el.className = 'message user-message';
            el.textContent = text;
            box.appendChild(el);
            messages.push({ from: 'user', text });
            persistChat();
            box.scrollTop = box.scrollHeight;
        }

        function appendAiMessage(text) {
            const box = qs('#chat-box');
            const el = document.createElement('div');
            el.className = 'message ai-message';
            el.textContent = text;
            box.appendChild(el);
            messages.push({ from: 'ai', text });
            persistChat();
            box.scrollTop = box.scrollHeight;
        }

        function generateAiReply(userText) {
            // simple keyword-based small talk and advice; replace with real API as needed
            const t = userText.toLowerCase();
            if (t.includes('ลด') || t.includes('น้ำหนัก')) {
                return 'หากต้องการลดน้ำหนัก ควรลดพลังงานลง 300-500 แคลอรี่ต่อวัน และเพิ่มการออกกำลังกายแบบคาร์ดิโอและเวทเทรนนิ่ง';
            }
            if (t.includes('โปรตีน') || t.includes('protein')) {
                return 'แนะนำโปรตีนประมาณ 1.2-2.0 กรัมต่อกิโลกรัม ของน้ำหนักตัว ขึ้นอยู่กับเป้าหมายการออกกำลังกาย';
            }
            if (t.includes('นอน') || t.includes('พักผ่อน')) {
                return 'การนอน 7-9 ชั่วโมง/คืนสำคัญต่อการฟื้นฟูร่างกายและการควบคุมความอยากอาหาร';
            }
            if (t.includes('ดื่มน้ำ') || t.includes('น้ำ')) {
                return `แนะนำดื่มน้ำประมาณ ${userData.weight ? Math.round(userData.weight * 30) : 2000} มล./วัน (ประมาณคร่าว ๆ)`;
            }
            // fallback: random helpful tips
            const tips = [
                'ลองเพิ่มผักและผลไม้ในมื้ออาหารของคุณเพื่อเพิ่มไฟเบอร์และวิตามิน',
                'การออกกำลังกายแบบ HIIT สั้น ๆ สามารถช่วยเพิ่มการเผาผลาญได้',
                'จัดตารางการทานอาหารให้สม่ำเสมอและหลีกเลี่ยงการกินจุบจิบตอนดึก'
            ];
            return tips[Math.floor(Math.random() * tips.length)];
        }

        function sendMessage() {
            const input = qs('#chat-input');
            const text = input.value.trim();
            if (!text) return;
            appendUserMessage(text);
            input.value = '';
            // show typing indicator
            const typing = document.createElement('div');
            typing.className = 'message ai-message';
            typing.textContent = 'กำลังพิมพ์...';
            qs('#chat-box').appendChild(typing);
            qs('#chat-box').scrollTop = qs('#chat-box').scrollHeight;

            setTimeout(() => {
                typing.remove();
                const reply = generateAiReply(text);
                appendAiMessage(reply);
            }, 800 + Math.random() * 700);
        }

        // ======= Report =======
        function generateReport() {
            if (!userData.calories) {
                showError('กรุณากรอกข้อมูลและคำนวณแคลอรี่ก่อน');
                showSection('profile-section');
                return;
            }
            showError('');
            const bmiVal = (userData.weight / Math.pow(userData.height / 100, 2));
            const bmi = bmiVal.toFixed(1);
            let bmiStatus = '';
            if (bmiVal < 18.5) bmiStatus = 'น้ำหนักต่ำกว่าเกณฑ์';
            else if (bmiVal < 23) bmiStatus = 'น้ำหนักปกติ';
            else if (bmiVal < 25) bmiStatus = 'น้ำหนักเกิน';
            else bmiStatus = 'อ้วน';

            const reportContent = `
                <div class="report-section">
                    <h3>👤 ข้อมูลส่วนตัว</h3>
                    <p><strong>อายุ:</strong> ${userData.age} ปี</p>
                    <p><strong>เพศ:</strong> ${userData.gender === 'male' ? 'ชาย' : 'หญิง'}</p>
                    <p><strong>น้ำหนัก:</strong> ${userData.weight} กก.</p>
                    <p><strong>ส่วนสูง:</strong> ${userData.height} ซม.</p>
                    <p><strong>BMI:</strong> ${bmi} (${bmiStatus})</p>
                </div>
                <div class="report-section">
                    <h3>🔥 ค่าพลังงานที่ต้องการ</h3>
                    <p><strong>BMR (อัตราการเผาผลาญพื้นฐาน):</strong> ${userData.bmr} แคลอรี่/วัน</p>
                    <p><strong>TDEE (พลังงานที่ใช้ทั้งวัน):</strong> ${userData.calories} แคลอรี่/วัน</p>
                </div>
                <div class="report-section">
                    <h3>🎯 คำแนะนำ</h3>
                    <p><strong>💧 ดื่มน้ำ:</strong> ${Math.round(userData.weight * 30)} มล./วัน (โดยประมาณ)</p>
                    <p><strong>🍗 โปรตีน:</strong> ${Math.round(userData.weight * 1.2)} - ${Math.round(userData.weight * 2.0)} กรัม/วัน (ขึ้นกับเป้าหมาย)</p>
                    <p><strong>💪 ออกกำลังกาย:</strong> อย่างน้อย 150 นาทีต่อสัปดาห์</p>
                    <p><strong>😴 นอนหลับ:</strong> 7-9 ชั่วโมงต่อคืน</p>
                </div>
                <div class="report-section">
                    <h3>✅ สรุป</h3>
                    <p>คุณควรรับประทานอาหารประมาณ ${userData.calories} แคลอรี่ต่อวัน เพื่อรักษาน้ำหนักปัจจุบัน หากต้องการลดน้ำหนัก ควรลดลง 300-500 แคลอรี่ต่อวัน พร้อมออกกำลังกายสม่ำเสมอ</p>
                </div>
            `;
            qs('#report-content').innerHTML = reportContent;
            showSection('report-section');
        }

        // ======= Event bindings =======
        function bindEvents() {
            qs('#calc-btn').addEventListener('click', calculateCalories);
            qs('#clear-btn').addEventListener('click', () => {
                if (confirm('ต้องการล้างข้อมูลทั้งหมดจริงหรือไม่?')) clearUser();
            });

            qs('#menu-btn').addEventListener('click', () => { generateMenuSuggestions(); showSection('menu-section'); });
            qs('#exercise-btn').addEventListener('click', () => { generateExerciseSuggestions(); showSection('exercise-section'); });
            qs('#chat-btn').addEventListener('click', () => { loadChat(); showSection('chat-section'); });
            qs('#report-btn').addEventListener('click', generateReport);

            qs('#back-from-menu').addEventListener('click', () => showSection('calorie-section'));
            qs('#back-from-ex').addEventListener('click', () => showSection('calorie-section'));
            qs('#back-from-chat').addEventListener('click', () => showSection('calorie-section'));
            qs('#back-from-report').addEventListener('click', () => showSection('calorie-section'));

            qs('#send-btn').addEventListener('click', sendMessage);
            qs('#chat-input').addEventListener('keypress', e => { if (e.key === 'Enter') sendMessage(); });

            qs('#clear-chat').addEventListener('click', () => {
                if (confirm('ต้องการล้างประวัติการสนทนาหรือไม่?')) {
                    messages = [];
                    sessionStorage.removeItem(CHAT_KEY);
                    loadChat();
                }
            });

            qs('#print-btn').addEventListener('click', () => window.print());

            // keyboard shortcut: enter on profile inputs to calculate
            ['#age','#weight','#height'].forEach(id => {
                const el = qs(id);
                if (el) el.addEventListener('keypress', e => { if (e.key === 'Enter') calculateCalories(); });
            });
        }

        // ======= Init =======
        function init() {
            bindEvents();
            loadUser();
            generateMenuSuggestions();
            generateExerciseSuggestions();
            loadChat();
        }

        init();
    </script>
</body>
</html>
