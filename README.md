<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body { font-family: 'Arial', sans-serif; background-color: #f0f2f5; margin: 0; padding: 15px; color: #1c1e21; }
        .card { background: white; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); padding: 20px; max-width: 500px; margin: auto; position: relative; }
        /* כפתור עריכה */
        .admin-trigger { position: absolute; top: 15px; left: 15px; background: #ddd; border: none; border-radius: 50%; width: 35px; height: 35px; cursor: pointer; font-size: 18px; }
        h1 { text-align: center; color: #1a73e8; font-size: 24px; margin-bottom: 5px; }
        .parasha { text-align: center; font-size: 18px; font-weight: bold; color: #555; margin-bottom: 20px; }
        .time-box { background: #e8f0fe; border-radius: 10px; padding: 15px; margin-bottom: 20px; display: flex; justify-content: space-around; text-align: center; }
        .time-item span { display: block; font-size: 14px; }
        .time-item strong { font-size: 18px; color: #1a73e8; }
        .schedule-table { width: 100%; border-collapse: collapse; }
        .schedule-table tr { border-bottom: 1px solid #eee; }
        .schedule-table td { padding: 12px 5px; font-size: 16px; }
        .time-col { font-weight: bold; color: #444; text-align: left; width: 30%; }
        .event-col { text-align: right; }
        .notes-area { margin-top: 20px; padding: 15px; background: #fff9c4; border-right: 5px solid #fbc02d; border-radius: 5px; }
        .notes-area h3 { margin-top: 0; font-size: 16px; }
        #display-notes { white-space: pre-wrap; font-style: italic; }
        /* חלון עריכה מוסתר */
        #edit-panel { display: none; margin-top: 15px; background: #f9f9f9; padding: 10px; border-radius: 8px; border: 1px solid #ccc; }
        textarea { width: 100%; height: 80px; margin-bottom: 10px; border-radius: 5px; padding: 5px; border: 1px solid #bbb; box-sizing: border-box; font-family: inherit; }
        .save-btn { background: #28a745; color: white; border: none; padding: 8px 15px; border-radius: 5px; cursor: pointer; width: 100%; }
    </style>
</head>
<body>

<div class="card">
    <button class="admin-trigger" onclick="openAdmin()">⚙️</button>
    <h1>לוח זמני שבת</h1>
    <div id="parasha-name" class="parasha">טוען נתונים...</div>

    <div class="time-box">
        <div class="time-item"><span id="in-label">כניסת שבת</span><strong id="shabbat-in">--:--</strong></div>
        <div class="time-item"><span id="out-label">יציאת שבת</span><strong id="shabbat-out">--:--</strong></div>
    </div>

    <table class="schedule-table">
        <tr><td class="event-col">מנחה ערב שבת</td><td id="mincha-time" class="time-col">--:--</td></tr>
        <tr><td class="event-col">ערבית וקבלת שבת</td><td class="time-col">ללא זמנים</td></tr>
        <tr><td class="event-col">שיעור בוקר</td><td class="time-col">08:00</td></tr>
        <tr><td class="event-col">שחרית</td><td class="time-col">08:30</td></tr>
        <tr><td class="event-col">דבר תורה ושיעורי ילדים</td><td class="time-col">10:00</td></tr>
        <tr><td class="event-col">קידוש ע"י הקהילה</td><td class="time-col">ללא זמנים</td></tr>
    </table>

    <div class="notes-area">
        <h3>הודעות הגבאי:</h3>
        <div id="display-notes">אין הודעות חדשות.</div>
    </div>

    <div id="edit-panel">
        <textarea id="input-notes" placeholder="כתוב כאן הודעות לקהילה..."></textarea>
        <button class="save-btn" onclick="saveNotes()">שמור ופרסם</button>
    </div>
</div>

<script>
    const CITY_ID = "281184"; // ירושלים
    const ADMIN_PASS = "8109";

    async function getZmanim() {
        try {
            const response = await fetch(`https://www.hebcal.com/shabbat?cfg=json&geonameid=${CITY_ID}&m=50`);
            const data = await response.json();
            
            const parasha = data.items.find(i => i.category === "parashat").hebrew;
            const candles = data.items.find(i => i.category === "candles").date;
            const havdalah = data.items.find(i => i.category === "havdalah").date;

            const timeIn = new Date(candles);
            const timeOut = new Date(havdalah);

            // חישוב מנחה (20 דקות אחרי כניסה)
            const mincha = new Date(timeIn.getTime() + (20 * 60000));

            document.getElementById('parasha-name').innerText = "פרשת " + parasha;
            document.getElementById('shabbat-in').innerText = formatTime(timeIn);
            document.getElementById('shabbat-out').innerText = formatTime(timeOut);
            document.getElementById('mincha-time').innerText = formatTime(mincha);
            
        } catch (e) {
            document.getElementById('parasha-name').innerText = "שגיאה בטעינה";
        }
    }

    function formatTime(date) {
        return date.toLocaleTimeString('he-IL', { hour: '2-digit', minute: '2-digit', hour12: false });
    }

    function openAdmin() {
        const pass = prompt("הכנס סיסמת גבאי:");
        if (pass === ADMIN_PASS) {
            document.getElementById('edit-panel').style.display = 'block';
            document.getElementById('input-notes').value = localStorage.getItem('shabbat_notes') || "";
        } else if (pass) {
            alert("סיסמה שגויה!");
        }
    }

    function saveNotes() {
        const txt = document.getElementById('input-notes').value;
        localStorage.setItem('shabbat_notes', txt);
        document.getElementById('display-notes').innerText = txt || "אין הודעות חדשות.";
        document.getElementById('edit-panel').style.display = 'none';
        alert("העדכון נשמר!");
    }

    // טעינת הערות שמורות והפעלת זמנים
    window.onload = () => {
        getZmanim();
        const saved = localStorage.getItem('shabbat_notes');
        if (saved) document.getElementById('display-notes').innerText = saved;
    };
</script>

</body>
</html>
