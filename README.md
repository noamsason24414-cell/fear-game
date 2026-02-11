# fear-game index.html <!doctype html>
<html lang="he" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>משחק פחד</title>
  <style>
    :root{
      --bg:#0b0b10;
      --card:#12121a;
      --border:#2a2a35;
      --text:#f2f2f2;
      --muted:#b9b9c6;
      --good:#3ddc97;
      --bad:#ff5c7a;
      --warn:#ffd166;
    }
    body{
      margin:0;
      padding:16px;
      background:var(--bg);
      color:var(--text);
      font-family: Arial, sans-serif;
    }
    .card{
      max-width:760px;
      margin:0 auto;
      background:var(--card);
      border:1px solid var(--border);
      border-radius:18px;
      padding:16px;
    }
    h1{ margin:0 0 10px; font-size:22px; }
    .stats{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      margin:10px 0 14px;
      color:var(--muted);
      font-size:14px;
    }
    .pill{
      border:1px solid var(--border);
      border-radius:999px;
      padding:6px 10px;
      background:#0f0f16;
    }
    .sceneTitle{
      font-size:18px;
      font-weight:700;
      margin:8px 0 6px;
    }
    .sceneText{
      line-height:1.6;
      color:#e9e9f2;
      white-space:pre-wrap;
    }
    .barWrap{
      height:12px;
      border:1px solid var(--border);
      border-radius:999px;
      overflow:hidden;
      background:#0f0f16;
      margin:14px 0;
    }
    .bar{
      height:100%;
      width:0%;
      background:var(--warn);
      transition: width .25s ease;
    }
    .choices{
      display:grid;
      gap:10px;
      margin-top:14px;
    }
    button{
      width:100%;
      padding:12px 14px;
      border-radius:14px;
      border:1px solid var(--border);
      background:#0f0f16;
      color:var(--text);
      font-size:15px;
      font-weight:700;
      cursor:pointer;
      text-align:right;
    }
    button:hover{ border-color:#3a3a4b; }
    .log{
      margin-top:14px;
      padding:12px;
      border:1px dashed var(--border);
      border-radius:14px;
      background:#0f0f16;
      color:var(--muted);
      font-size:13px;
      white-space:pre-wrap;
      min-height:44px;
    }
    .row{
      display:flex;
      gap:10px;
      margin-top:12px;
    }
    .secondary{ opacity:.9; font-weight:700; }
    .end{
      border:1px solid var(--border);
      border-radius:14px;
      padding:12px;
      margin-top:14px;
      background:#0f0f16;
    }
    .good{ color:var(--good); font-weight:800; }
    .bad{ color:var(--bad); font-weight:800; }
  </style>
</head>

<body>
  <div class="card">
    <h1>🎮 משחק פחד: “המסדרון”</h1>

    <div class="stats">
      <div class="pill">❤️ חיים: <span id="hp">3</span></div>
      <div class="pill">😨 פחד: <span id="fear">0</span>/10</div>
      <div class="pill">🎒 חפץ: <span id="item">אין</span></div>
      <div class="pill">🏁 יעד: לצאת מהמבנה</div>
    </div>

    <div class="sceneTitle" id="sceneTitle"></div>
    <div class="sceneText" id="sceneText"></div>

    <div class="barWrap" aria-label="מד פחד">
      <div class="bar" id="bar"></div>
    </div>

    <div class="choices" id="choices"></div>

    <div class="row">
      <button class="secondary" id="restart">התחל מחדש</button>
    </div>

    <div class="log" id="log">התחלת משחק.</div>
    <div class="end" id="end" style="display:none;"></div>
  </div>

<script>
  const ui = {
    hp: document.getElementById("hp"),
    fear: document.getElementById("fear"),
    item: document.getElementById("item"),
    title: document.getElementById("sceneTitle"),
    text: document.getElementById("sceneText"),
    choices: document.getElementById("choices"),
    bar: document.getElementById("bar"),
    log: document.getElementById("log"),
    end: document.getElementById("end"),
    restart: document.getElementById("restart"),
  };

  const state = {
    hp: 3,
    fear: 0,
    item: "אין",
    scene: "entrance",
    flags: {
      tookFlashlight: false,
      foundKey: false,
      openedLocker: false,
      sawShadow: false,
      escaped: false
    }
  };

  const scenes = {
    entrance: {
      title: "חדר הכניסה",
      text:
`אתה נכנס לבית ספר בלילה. הכל שקט מדי.
אור פלורסנט מהבהב בקצה המסדרון.

יש כאן:
• 🗄 לוקר פתוח למחצה
• 🚪 דלת יציאה (נראית נעולה)
• 🔦 משהו קטן על הרצפה`,
      choices: [
        { label: "בדוק את הלוקר", go: "locker" },
        { label: "בדוק את דלת היציאה", go: "exitDoor" },
        { label: "תרים את הדבר מהרצפה", act: () => takeFlashlight() }
      ]
    },

    locker: {
      title: "הלוקר",
      text: () => {
        if (!state.flags.openedLocker) {
          return `הלוקר חצי פתוח. בפנים ריח של אבק וספרים ישנים.
משהו שם... זז? או שזה הדמיון?`;
        }
        if (state.flags.foundKey) {
          return `הלוקר ריק עכשיו. אתה כבר לקחת את המפתח.`;
        }
        return `אתה פותח עוד קצת את הלוקר... שקט.
פתאום נופל משהו קטן למטה.`;
      },
      choices: () => {
        const arr = [];
        if (!state.flags.openedLocker) {
          arr.push({ label: "פתח את הלוקר לגמרי", act: () => openLocker() });
        } else if (!state.flags.foundKey) {
          arr.push({ label: "תרים את מה שנפל", act: () => getKey() });
        }
        arr.push({ label: "חזור לחדר הכניסה", go: "entrance" });
        return arr;
      }
    },

    exitDoor: {
      title: "דלת היציאה",
      text: () => {
        if (state.flags.foundKey) {
          return `הדלת נעולה, אבל יש לך מפתח. הידיים קצת רועדות.`;
        }
        return `הידית לא זזה. הדלת נעולה.
על הרצפה ליד הדלת יש סימני גרירה, כאילו משהו נמשך החוצה.`;
      },
      choices: () => {
        const arr = [];
        if (state.flags.foundKey) {
          arr.push({ label: "נסה לפתוח עם המפתח", act: () => tryExit() });
        } else {
          arr.push({ label: "תמשוך בידית עוד פעם", act: () => tugDoor() });
        }
        arr.push({ label: "לך למסדרון", go: "hallway" });
        arr.push({ label: "חזור לחדר הכניסה", go: "entrance" });
        return arr;
      }
    },

    hallway: {
      title: "המסדרון",
      text: () => {
        const base =
`המסדרון ארוך מדי. יותר ממה שאתה זוכר.
בקצה יש אור מהבהב.
אתה שומע 'טיק... טיק...' כמו של שעון, אבל אין שעון.

יש:
• 🪟 חלון לכיוון החצר
• 🚪 דלת כיתה חצי פתוחה
• ⬅️ חזרה לחדר הכניסה`;
        if (!state.flags.sawShadow) return base;
        return base + `\n\nהפעם אתה בטוח: ראית צל חולף בקצה המסדרון.`;
      },
      choices: [
        { label: "תציץ מהחלון", act: () => windowPeek() },
        { label: "תפתח את דלת הכיתה", go: "classroom" },
        { label: "תתקדם לכיוון האור המהבהב", act: () => walkToLight() },
        { label: "חזרה לחדר הכניסה", go: "entrance" }
      ]
    },

    classroom: {
      title: "הכיתה",
      text: () => {
        let t =
`הכיתה חשוכה. הכיסאות הפוכים על השולחנות.
על הלוח כתוב בגיר: "אל תסתובב".`;
        if (!state.flags.tookFlashlight) t += `\n\nאם היה לך פנס זה היה עוזר...`;
        else t += `\n\nאור הפנס שלך חותך את החושך.`;
        return t;
      },
      choices: [
        { label: "לחפש משהו ליד השולחן של המורה", act: () => searchTeacherDesk() },
        { label: "להתקרב ללוח", act: () => boardMoment() },
        { label: "לצאת חזרה למסדרון", go: "hallway" }
      ]
    }
  };

  function logLine(msg){
    ui.log.textContent = msg + "\n" + ui.log.textContent;
  }

  function clamp(v,min,max){ return Math.max(min, Math.min(max, v)); }

  function setFear(delta){
    state.fear = clamp(state.fear + delta, 0, 10);
    ui.fear.textContent = state.fear;
    ui.bar.style.width = (state.fear * 10) + "%";
    // צבע לפי פחד
    ui.bar.style.background = state.fear >= 8 ? "#ff5c7a" : (state.fear >= 5 ? "#ffd166" : "#3ddc97");
  }

  function setHP(delta){
    state.hp = clamp(state.hp + delta, 0, 3);
    ui.hp.textContent = state.hp;
  }

  function setItem(name){
    state.item = name;
    ui.item.textContent = name;
  }

  function gameOver(reason){
    ui.end.style.display = "block";
    ui.end.innerHTML = `<div class="bad">הפסדת.</div><div style="margin-top:6px;line-height:1.6;color:#d9d9e6">${reason}</div>`;
    ui.choices.innerHTML = "";
  }

  function win(){
    state.flags.escaped = true;
    ui.end.style.display = "block";
    ui.end.innerHTML = `<div class="good">ניצחת!</div><div style="margin-top:6px;line-height:1.6;color:#d9d9e6">פתחת את הדלת ויצאת החוצה. האוויר הקר פגע בפנים… והאור מאחוריך כבה.</div>`;
    ui.choices.innerHTML = "";
  }

  function render(){
    // בדיקות הפסד
    if (state.hp <= 0) return gameOver("הפחד גמר לך את הכוחות. אתה מתיישב… והמסדרון 'בולע' את השקט.");
    if (state.fear >= 10) return gameOver("מד הפחד הגיע ל-10. אתה קופא במקום, והאור המהבהב נהיה הדבר האחרון שאתה זוכר.");

    const scene = scenes[state.scene];
    ui.title.textContent = typeof scene.title === "function" ? scene.title() : scene.title;
    ui.text.textContent = typeof scene.text === "function" ? scene.text() : scene.text;

    const choices = typeof scene.choices === "function" ? scene.choices() : scene.choices;
    ui.choices.innerHTML = "";
    choices.forEach(c => {
      const btn = document.createElement("button");
      btn.textContent = c.label;
      btn.onclick = () => {
        if (c.act) c.act();
        if (c.go) state.scene = c.go;
        if (!state.flags.escaped) render();
      };
      ui.choices.appendChild(btn);
    });
  }

  // פעולות
  function takeFlashlight(){
    if (state.flags.tookFlashlight){
      logLine("כבר לקחת את הפנס.");
      return;
    }
    state.flags.tookFlashlight = true;
    setItem("פנס");
    logLine("לקחת פנס. עכשיו אתה מרגיש קצת יותר בשליטה.");
    setFear(-1);
  }

  function openLocker(){
    state.flags.openedLocker = true;
    logLine("פתחת את הלוקר. משהו חרק חזק מדי…");
    setFear(+1);
    // 40% צל
    if (Math.random() < 0.4){
      state.flags.sawShadow = true;
      logLine("ראית צל זז בקצה המסדרון. לא נעים בכלל.");
      setFear(+1);
    }
  }

  function getKey(){
    state.flags.foundKey = true;
    setItem(state.flags.tookFlashlight ? "פנס + מפתח" : "מפתח");
    logLine("מצאת מפתח קטן. נראה כמו מפתח יציאה.");
    setFear(-1);
  }

  function tugDoor(){
    logLine("משכת בידית. כלום. ואז… נקישה מאחוריך.");
    setFear(+1);
    // 30% נזק
    if (Math.random() < 0.3){
      logLine("הלב דפק חזק. איבדת קצת כוח.");
      setHP(-1);
    }
  }

  function tryExit(){
    logLine("הכנסת את המפתח… סיבוב…");
    // 70% הצלחה
    if (Math.random() < 0.7){
      win();
    } else {
      logLine("זה לא הסתובב. משהו תקוע מבפנים!");
      setFear(+2);
      // מעבר למסדרון
      state.scene = "hallway";
    }
  }

  function windowPeek(){
    logLine("הצצת החוצה. החצר ריקה… אבל השתקפות שלך לא זזה יחד איתך.");
    setFear(+2);
    // 25% נזק
    if (Math.random() < 0.25){
      logLine("אתה קופץ אחורה ונחבט. אאוץ׳.");
      setHP(-1);
    }
  }

  function walkToLight(){
    logLine("אתה מתקדם לכיוון האור. הטיק…טיק… מתגבר.");
    setFear(+1);
    // אם אין פנס, יותר מפחיד
    if (!state.flags.tookFlashlight) setFear(+1);
    // 35% צל
    if (Math.random() < 0.35){
      state.flags.sawShadow = true;
      logLine("הצל שוב עבר. הפעם קרוב יותר.");
      setFear(+1);
    }
  }

  function searchTeacherDesk(){
    if (state.flags.foundKey){
      logLine("חיפשת… אבל כבר יש לך מפתח. עדיף לברוח.");
      setFear(+1);
      return;
    }
    logLine("חיפשת בשולחן המורה. מצאת פתק: 'המפתח… בלוקר'.");
    setFear(+1);
  }

  function boardMoment(){
    logLine("התקרבת ללוח. האותיות נראות טריות מדי…");
    setFear(+1);
    // אם יש פנס, פחות פחד
    if (state.flags.tookFlashlight) setFear(-1);
    // 20% נזק
    if (Math.random() < 0.2){
      logLine("רעידה עוברת בגוף. איבדת קצת כוח.");
      setHP(-1);
    }
  }

  function reset(){
    state.hp = 3;
    state.fear = 0;
    state.item = "אין";
    state.scene = "entrance";
    state.flags = { tookFlashlight:false, foundKey:false, openedLocker:false, sawShadow:false, escaped:false };
    ui.end.style.display = "none";
    ui.log.textContent = "התחלת משחק.";
    ui.hp.textContent = state.hp;
    ui.fear.textContent = state.fear;
    ui.item.textContent = state.item;
    ui.bar.style.width = "0%";
    ui.bar.style.background = "#3ddc97";
    render();
  }

  ui.restart.onclick = reset;

  reset();
</script>
</body>
</html>
