<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>خيمة اسلام | تاي ومكسرات مع التوصيل</title>
    <style>
        :root {
            --primary: #1b4332;
            --accent: #d4a373;
            --bg: #fdfaf5;
            --card: #ffffff;
            --text: #222;
        }
        * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
        body {
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 16px;
            line-height: 1.5;
        }
        .container {
            max-width: 520px;
            margin: 0 auto;
        }
        header {
            text-align: center;
            background: var(--primary);
            color: #fff;
            padding: 20px 15px;
            border-radius: 16px;
            margin-bottom: 18px;
        }
        header h1 { margin: 0 0 6px; font-size: 24px; }
        header p { margin: 0; font-size: 14px; color: #d8f3dc; }
        .section {
            background: var(--card);
            border-radius: 14px;
            padding: 16px;
            margin-bottom: 14px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }
        .section h2 {
            font-size: 17px;
            color: var(--primary);
            margin: 0 0 12px;
            border-bottom: 2px solid var(--bg);
            padding-bottom: 6px;
        }
        .item-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 10px 12px;
            margin-bottom: 8px;
            border: 1px solid #e5e5e5;
            border-radius: 10px;
            background: #fff;
        }
        .item-row:last-child { margin-bottom: 0; }
        .item-info {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }
        .item-name { font-weight: 600; font-size: 15px; }
        .item-price { font-size: 13px; color: #555; font-weight: bold; }
        .qty-box {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-shrink: 0;
        }
        .qty-btn {
            width: 32px;
            height: 32px;
            border: 1px solid var(--primary);
            background: #fff;
            color: var(--primary);
            border-radius: 8px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            line-height: 1;
        }
        .qty-btn:active { background: #e9f5ee; }
        .qty-val {
            min-width: 24px;
            text-align: center;
            font-weight: bold;
            font-size: 15px;
        }
        .extra-group {
            margin-bottom: 14px;
        }
        .extra-group:last-child { margin-bottom: 0; }
        .extra-title {
            font-size: 15px;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 8px;
        }
        .chips {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }
        .chip {
            border: 1px solid #d0d7d4;
            background: #fff;
            color: #222;
            padding: 8px 12px;
            border-radius: 10px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.15s;
        }
        .chip.active {
            background: var(--primary);
            color: #fff;
            border-color: var(--primary);
        }
        .selected-extras {
            margin-top: 10px;
            font-size: 13px;
            color: #444;
        }
        .input-group {
            margin-bottom: 10px;
        }
        .input-group:last-child { margin-bottom: 0; }
        .input-group label {
            display: block;
            font-size: 14px;
            margin-bottom: 4px;
            font-weight: bold;
        }
        .input-group input, .input-group textarea {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #ccc;
            border-radius: 10px;
            font-size: 15px;
        }
        .total-box {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 18px;
            font-weight: bold;
            color: var(--primary);
            margin-bottom: 12px;
            padding: 0 4px;
        }
        .btn-whatsapp {
            width: 100%;
            background: #25D366;
            color: white;
            border: none;
            padding: 14px;
            border-radius: 12px;
            font-size: 17px;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
        }
        .btn-whatsapp:active { transform: scale(0.98); }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🍵 خيمة اسلام</h1>
        <p>تاي ومكسرات • توصيل سريع للغرف</p>
    </header>

    <!-- أنواع التاي والكمية -->
    <div class="section">
        <h2>1. أنواع التاي والكمية</h2>
        <div id="tea-list"></div>
    </div>

    <!-- الإضافات -->
    <div class="section">
        <h2>2. الإضافات (اختياري)</h2>

        <div class="extra-group">
            <div class="extra-title">🥜 كاوكاو مالح</div>
            <div class="chips" id="salty-chips"></div>
        </div>

        <div class="extra-group">
            <div class="extra-title">🔥 كاوكاو مدخن</div>
            <div class="chips" id="smoked-chips"></div>
        </div>

        <div class="selected-extras" id="extras-summary">الإضافات المختارة: لا يوجد</div>
    </div>

    <!-- معلومات التوصيل -->
    <div class="section">
        <h2>3. وين نوصلوهالك؟</h2>
        <div class="input-group">
            <label>البلوك / الجناح</label>
            <input type="text" id="block" placeholder="مثال: بلوك A">
        </div>
        <div class="input-group">
            <label>رقم الغرفة</label>
            <input type="text" id="room" placeholder="مثال: 200">
        </div>
        <div class="input-group">
            <label>ملاحظة (اختياري)</label>
            <textarea id="note" rows="2" placeholder="مثلاً: سكر، ولا سكر خفيف..."></textarea>
        </div>
    </div>

    <div class="total-box">
        <span>المجموع:</span>
        <span id="total">0 دج</span>
    </div>

    <button class="btn-whatsapp" onclick="sendOrder()">
        <span>أطلب الآن عبر واتساب</span>
    </button>
</div>

<script>
    const teas = [
        { id: 'tea-normal', name: 'تاي عادي', price: 50 },
        { id: 'tea-honey', name: 'تاي بالعسل', price: 60 },
        { id: 'tea-peanut-honey', name: 'تاي مع كاوكاو معسل', price: 80 },
        { id: 'tea-mint', name: 'تاي بالنعناع', price: 70 }
    ];

    const saltyPrices = [30, 40, 50, 60, 70, 80, 90, 100, 150];
    const smokedPrices = [50, 100];

    const teaQty = {};
    teas.forEach(t => teaQty[t.id] = 0);

    const selectedExtras = {
        salty: new Set(),
        smoked: new Set()
    };

    function renderTeas() {
        const container = document.getElementById('tea-list');
        container.innerHTML = teas.map(t => `
            <div class="item-row">
                <div class="item-info">
                    <span class="item-name">${t.name}</span>
                    <span class="item-price">${t.price} دج</span>
                </div>
                <div class="qty-box">
                    <button type="button" class="qty-btn" onclick="changeTeaQty('${t.id}', -1)">-</button>
                    <span class="qty-val" id="qty-${t.id}">0</span>
                    <button type="button" class="qty-btn" onclick="changeTeaQty('${t.id}', 1)">+</button>
                </div>
            </div>
        `).join('');
    }

    function renderChips(containerId, prices, groupKey, labelPrefix) {
        const container = document.getElementById(containerId);
        container.innerHTML = prices.map(p => `
            <button type="button" class="chip" data-price="${p}" onclick="toggleExtra('${groupKey}', ${p}, this)">
                ${labelPrefix} ${p} دج
            </button>
        `).join('');
    }

    function changeTeaQty(id, delta) {
        teaQty[id] = Math.max(0, teaQty[id] + delta);
        document.getElementById('qty-' + id).textContent = teaQty[id];
        updateTotal();
    }

    function toggleExtra(groupKey, price, btn) {
        const set = selectedExtras[groupKey];
        if (set.has(price)) {
            set.delete(price);
            btn.classList.remove('active');
        } else {
            set.add(price);
            btn.classList.add('active');
        }
        updateTotal();
    }

    function getExtrasList() {
        const list = [];
        Array.from(selectedExtras.salty).sort((a, b) => a - b).forEach(p => {
            list.push({ name: `كاوكاو مالح (${p} دج)`, price: p });
        });
        Array.from(selectedExtras.smoked).sort((a, b) => a - b).forEach(p => {
            list.push({ name: `كاوكاو مدخن (${p} دج)`, price: p });
        });
        return list;
    }

    function updateTotal() {
        let total = 0;

        teas.forEach(t => {
            total += teaQty[t.id] * t.price;
        });

        const extras = getExtrasList();
        extras.forEach(e => {
            total += e.price;
        });

        const summaryEl = document.getElementById('extras-summary');
        summaryEl.textContent = extras.length
            ? 'الإضافات المختارة: ' + extras.map(e => e.name).join(' + ')
            : 'الإضافات المختارة: لا يوجد';

        document.getElementById('total').textContent = total + ' دج';
        return total;
    }

    function sendOrder() {
        const chosenTeas = teas.filter(t => teaQty[t.id] > 0);
        const extras = getExtrasList();
        const block = document.getElementById('block').value.trim();
        const room = document.getElementById('room').value.trim();
        const note = document.getElementById('note').value.trim();
        const total = updateTotal();

        if (chosenTeas.length === 0 && extras.length === 0) {
            alert('من فضلك اختار نوع تاي أو إضافة قبل الإرسال!');
            return;
        }

        if (!room) {
            alert('من فضلك اكتب رقم الغرفة باش نعرفو وين نوصلو الطلبية!');
            return;
        }

        let message = `السلام عليكم، حاب نطلب من *خيمة اسلام*:%0A`;

        if (chosenTeas.length) {
            const teaLines = chosenTeas.map(t => `${t.name} ×${teaQty[t.id]}`).join('، ');
            message += `🍵 *التاي:* ${teaLines}%0A`;
        } else {
            message += `🍵 *التاي:* بدون تاي%0A`;
        }

        message += `🥜 *الإضافات:* ${extras.length ? extras.map(e => e.name).join(' + ') : 'بدون إضافات'}%0A`;
        message += `🏠 *المكان:* ${block ? block + ' - ' : ''}غرفة ${room}%0A`;
        if (note) message += `📝 *ملاحظة:* ${note}%0A`;
        message += `💰 *المجموع:* ${total} دج`;

        const phone = '213549232990';
        window.open(`https://wa.me/${phone}?text=${message}`, '_blank');
    }

    renderTeas();
    renderChips('salty-chips', saltyPrices, 'salty', 'مالح');
    renderChips('smoked-chips', smokedPrices, 'smoked', 'مدخن');
    updateTotal();
</script>

</body>
</html>
