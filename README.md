[loan-file-generator.html](https://github.com/user-attachments/files/35736608/loan-file-generator.html)
# Trumpeldor
the documentation process
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>תיק השאלה: מחולל צ׳קליסט ומכתב בקשה</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Frank+Ruhl+Libre:wght@500;700&family=Assistant:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --wall:#E9EDEC; --paper:#FFFFFF; --ink:#1F2B30; --muted:#5B6A70;
  --line:#C9D2D1; --accent:#2E6457; --accent-soft:#DCEAE5;
  --warn:#9A5B12; --warn-soft:#F6EAD6; --err:#9B3424; --err-soft:#F6E0DB;
  --tag:#E6D9B8; --tag-ink:#3A3220; --gap:#FFF0B8;
  --serif:"Frank Ruhl Libre","David","Times New Roman",serif;
  --sans:"Assistant","Segoe UI","Arial",sans-serif;
  color-scheme:light;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --wall:#161C1E; --paper:#20282B; --ink:#E6ECEB; --muted:#9FB0B4;
    --line:#35434A; --accent:#7DC0AE; --accent-soft:#22413A;
    --warn:#E3AE63; --warn-soft:#3B2E1A; --err:#F08F7C; --err-soft:#432520;
    --tag:#4A4330; --tag-ink:#F1E7CB; --gap:#5A4C17;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --wall:#161C1E; --paper:#20282B; --ink:#E6ECEB; --muted:#9FB0B4;
  --line:#35434A; --accent:#7DC0AE; --accent-soft:#22413A;
  --warn:#E3AE63; --warn-soft:#3B2E1A; --err:#F08F7C; --err-soft:#432520;
  --tag:#4A4330; --tag-ink:#F1E7CB; --gap:#5A4C17;
  color-scheme:dark;
}
*{box-sizing:border-box}
:root{padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--wall);color:var(--ink);font-family:var(--sans);font-size:1rem;line-height:1.55}
.wrap{max-width:1180px;margin:0 auto;padding:1.5rem 1rem 3rem}
header.top{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:1rem;margin-bottom:1.5rem;border-bottom:2px solid var(--ink);padding-bottom:1rem}
h1{font-family:var(--serif);font-weight:700;font-size:clamp(1.8rem,4vw,2.6rem);line-height:1.1;margin:0}
.lede{margin:.4rem 0 0;color:var(--muted);max-width:60ch}
.grid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:1.5rem;align-items:start}
@media (max-width:860px){.grid{grid-template-columns:1fr}}
.panel{background:var(--paper);border:1px solid var(--line);border-radius:6px;padding:1.25rem}
fieldset{border:0;border-top:1px solid var(--line);margin:0;padding:1rem 0 .5rem}
fieldset:first-of-type{border-top:0;padding-top:0}
legend{font-family:var(--serif);font-weight:700;font-size:1.2rem;padding:0;margin-bottom:.6rem}
.row{display:grid;grid-template-columns:1fr 1fr;gap:.75rem}
@media (max-width:520px){.row{grid-template-columns:1fr}}
label{display:block;font-weight:600;font-size:.92rem;margin-bottom:.75rem}
label .opt{font-weight:400;color:var(--muted)}
input,select{display:block;width:100%;margin-top:.25rem;padding:.55rem .6rem;font:inherit;color:var(--ink);background:var(--paper);border:1px solid var(--line);border-radius:4px}
input[type=checkbox],input[type=radio]{display:inline-block;width:auto;margin:0 0 0 .4rem;vertical-align:middle}
.choice{font-weight:400;margin-bottom:.4rem}
input:focus,select:focus,button:focus,a:focus{outline:3px solid var(--accent);outline-offset:2px}
.missing-field{border-color:var(--err);background:var(--err-soft)}
.hint{font-size:.85rem;color:var(--muted);font-weight:400;margin-top:.2rem}

/* The loan tag */
.tag{position:relative;display:flex;align-items:center;gap:1rem;background:var(--tag);color:var(--tag-ink);
  padding:1rem 1.25rem 1rem 3.2rem;margin-bottom:1.25rem;
  clip-path:polygon(0 0,calc(100% - 0px) 0,100% 100%,0 100%,0 0);
  border-radius:4px 4px 4px 4px;
  -webkit-mask:radial-gradient(circle at 1.6rem 50%,transparent .55rem,#000 .6rem);
          mask:radial-gradient(circle at 1.6rem 50%,transparent .55rem,#000 .6rem)}
.tag::after{content:"";position:absolute;left:0;top:0;bottom:0;width:2.6rem;border-right:2px dashed rgba(0,0,0,.25)}
.tag-count{font-family:var(--serif);font-weight:700;font-size:2.4rem;line-height:1;min-width:4.5ch;text-align:center}
.tag-text strong{display:block;font-size:1.05rem}
.tag-text span{font-size:.9rem}
.meter{height:6px;background:rgba(0,0,0,.15);border-radius:3px;margin-top:.4rem;overflow:hidden}
.meter i{display:block;height:100%;background:var(--accent);width:0;transition:width .3s}
@media (prefers-reduced-motion:reduce){.meter i{transition:none}}

.tabs{display:flex;gap:.25rem;border-bottom:1px solid var(--line);margin-bottom:1rem}
.tabs button{font:inherit;font-weight:600;background:none;border:0;border-bottom:3px solid transparent;padding:.5rem .9rem;color:var(--muted);cursor:pointer}
.tabs button[aria-selected=true]{color:var(--ink);border-bottom-color:var(--accent)}
.view[hidden]{display:none}

.alert{border-radius:4px;padding:.75rem 1rem;margin-bottom:.75rem;font-size:.95rem}
.alert.warn{background:var(--warn-soft);color:var(--warn)}
.alert.err{background:var(--err-soft);color:var(--err)}
.alert.ok{background:var(--accent-soft);color:var(--accent)}
.alert ul{margin:.4rem 0 0;padding-inline-start:1.2rem}
.alert button.link{font:inherit;background:none;border:0;padding:0;color:inherit;text-decoration:underline;cursor:pointer}

ol.tasks{list-style:none;margin:0;padding:0;counter-reset:t}
ol.tasks li{counter-increment:t;display:grid;grid-template-columns:auto 1fr auto;gap:.6rem;align-items:start;padding:.7rem 0;border-bottom:1px solid var(--line)}
ol.tasks li::before{content:counter(t);font-family:var(--serif);font-weight:700;color:var(--muted);min-width:1.6ch}
.task-body label{margin:0;font-weight:600}
.task-body p{margin:.15rem 0 0;font-size:.9rem;color:var(--muted)}
.task-body .why{display:inline-block;margin-top:.25rem;font-size:.8rem;background:var(--accent-soft);color:var(--accent);padding:.05rem .45rem;border-radius:3px}
.due{font-size:.85rem;white-space:nowrap;text-align:left}
.due.late{color:var(--err);font-weight:700}
ol.tasks li.done .task-body label{text-decoration:line-through;color:var(--muted)}

.letter{font-family:var(--serif);font-size:1.05rem;line-height:1.75;background:var(--paper);border:1px solid var(--line);padding:1.5rem;border-radius:4px;max-width:70ch}
.letter p{margin:0 0 .9rem}
.gap{background:var(--gap);padding:0 .2rem;border-radius:2px}
.actions{display:flex;flex-wrap:wrap;gap:.6rem;margin-top:1rem}
.btn{font:inherit;font-weight:700;padding:.65rem 1.2rem;border-radius:4px;border:2px solid var(--accent);background:var(--accent);color:var(--paper);cursor:pointer}
.btn.ghost{background:transparent;color:var(--accent)}
.submit-bar{margin-top:1rem;padding-top:1rem;border-top:1px solid var(--line)}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
@media print{
  body{background:#fff;color:#000}
  .panel.form,.tabs,.tag,.actions,header.top .lede,#checkView,#alerts,.submit-bar{display:none!important}
  .grid{display:block}
  #letterView{display:block!important}
  .letter{border:0;padding:0}
  .gap{background:none;border-bottom:1px dotted #000}
}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div>
      <h1>תיק השאלה</h1>
      <p class="lede">ממלאים את פרטי התערוכה והיצירה, ומקבלים רשימת משימות מותאמת וטיוטת מכתב בקשת השאלה. לפני ההגשה הכלי מסמן מה עוד חסר.</p>
    </div>
  </header>

  <div class="grid">
    <!-- FORM -->
    <form class="panel form" id="f" novalidate onsubmit="return false">
      <fieldset>
        <legend>התערוכה</legend>
        <label>שם הסטודנט/ית<input id="studentName" autocomplete="name"></label>
        <label>המוסד המבקש (שלכם)<input id="borrowerInst"></label>
        <label>שם התערוכה<input id="exhibitionTitle"></label>
        <label>מקום התצוגה (עיר ומבנה)<input id="venue"></label>
        <div class="row">
          <label>תאריך פתיחה<input type="date" id="openDate"></label>
          <label>תאריך נעילה<input type="date" id="closeDate"></label>
        </div>
      </fieldset>

      <fieldset>
        <legend>המוסד המשאיל</legend>
        <label>שם המוסד או האספן<input id="lenderName"></label>
        <label>סוג המשאיל
          <select id="lenderType">
            <option value="museum">מוזיאון או מוסד ציבורי</option>
            <option value="private">אספן פרטי</option>
            <option value="gallery">גלריה מסחרית</option>
          </select>
        </label>
        <div class="row">
          <label>איש/אשת קשר<input id="lenderContact"></label>
          <label>דוא״ל<input type="email" id="lenderEmail" dir="ltr"></label>
        </div>
      </fieldset>

      <fieldset>
        <legend>היצירה</legend>
        <div class="row">
          <label>שם האמן/ית<input id="artist"></label>
          <label>שם היצירה<input id="workTitle"></label>
        </div>
        <div class="row">
          <label>שנה <span class="opt">(רשות)</span><input id="year" inputmode="numeric"></label>
          <label>מספר מלאי <span class="opt">(רשות)</span><input id="invNo"></label>
        </div>
        <div class="row">
          <label>טכניקה וחומר<input id="medium" placeholder="למשל: שמן על בד"></label>
          <label>מידות (ס״מ)<input id="dimensions" placeholder="גובה × רוחב × עומק"></label>
        </div>
        <div class="row">
          <label>ערך ביטוחי<input id="insuranceValue" inputmode="numeric" placeholder="למשל: 250000"></label>
          <label>מטבע
            <select id="currency">
              <option value="ILS">₪ שקל</option>
              <option value="USD">$ דולר</option>
              <option value="EUR">€ אירו</option>
            </select>
          </label>
        </div>
        <label>רגישות החומר
          <select id="sensitivity">
            <option value="">בחרו…</option>
            <option value="low">נמוכה: אבן, מתכת, קרמיקה</option>
            <option value="medium">בינונית: ציור שמן או אקריליק, עץ, פיסול מעורב</option>
            <option value="high">גבוהה: עבודות נייר, צילום, טקסטיל, חומרים אורגניים</option>
          </select>
          <span class="hint">רגישות גבוהה פירושה רגישות לאור, ללחות ולשינויי טמפרטורה.</span>
        </label>
        <label class="choice"><input type="checkbox" id="fragile">היצירה שבירה או בעלת מבנה מורכב</label>
        <label class="choice"><input type="checkbox" id="protected">היצירה כוללת חומרים מוגנים (למשל שנהב, צב ים, נוצות של מינים מוגנים)</label>
      </fieldset>

      <fieldset>
        <legend>יעד ושינוע</legend>
        <label class="choice"><input type="radio" name="dest" value="domestic" checked>השאלה בתוך הארץ</label>
        <label class="choice"><input type="radio" name="dest" value="intl">השאלה מחו״ל או לחו״ל</label>
        <label id="countryWrap" hidden>ארץ המוצא של היצירה<input id="country"></label>
      </fieldset>

      <div class="submit-bar">
        <button type="button" class="btn" id="submitBtn">בדיקה והגשה</button>
        <div id="submitMsg" aria-live="polite" style="margin-top:.75rem"></div>
      </div>
    </form>

    <!-- OUTPUT -->
    <section class="panel" aria-label="תוצרים">
      <div class="tag" aria-live="polite">
        <div class="tag-count" id="tagCount">0/0</div>
        <div class="tag-text" style="flex:1">
          <strong id="tagTitle">התיק עדיין ריק</strong>
          <span id="tagSub">שדות חובה שמולאו</span>
          <div class="meter"><i id="meter"></i></div>
        </div>
      </div>

      <div id="alerts"></div>

      <div class="tabs" role="tablist">
        <button role="tab" id="tabCheck" aria-selected="true" aria-controls="checkView">רשימת משימות</button>
        <button role="tab" id="tabLetter" aria-selected="false" aria-controls="letterView">טיוטת מכתב</button>
      </div>

      <div id="checkView" class="view" role="tabpanel" aria-labelledby="tabCheck">
        <p class="hint" style="margin-top:0">המועדים מחושבים לאחור מתאריך הפתיחה. סמנו משימות שהושלמו.</p>
        <ol class="tasks" id="tasks"></ol>
      </div>

      <div id="letterView" class="view" role="tabpanel" aria-labelledby="tabLetter" hidden>
        <p class="hint" style="margin-top:0">קטעים מודגשים בצהוב ממתינים למילוי בטופס.</p>
        <div class="letter" id="letter"></div>
        <div class="actions">
          <button type="button" class="btn" id="copyBtn">העתקת המכתב</button>
          <button type="button" class="btn ghost" id="printBtn">הדפסה</button>
          <span id="copyMsg" class="hint" aria-live="polite"></span>
        </div>
      </div>
    </section>
  </div>
</div>

<script>
(function(){
  const $ = id => document.getElementById(id);
  const DAY = 86400000;
  const done = {};            // checked tasks, kept while the page is open
  let submitted = false;

  const REQUIRED = [
    ['studentName','שם הסטודנט/ית'], ['borrowerInst','המוסד המבקש'],
    ['exhibitionTitle','שם התערוכה'], ['venue','מקום התצוגה'],
    ['openDate','תאריך פתיחה'], ['closeDate','תאריך נעילה'],
    ['lenderName','שם המוסד המשאיל'], ['lenderContact','איש/אשת קשר'],
    ['lenderEmail','דוא״ל של המשאיל'], ['artist','שם האמן/ית'],
    ['workTitle','שם היצירה'], ['medium','טכניקה וחומר'],
    ['dimensions','מידות'], ['insuranceValue','ערך ביטוחי'],
    ['sensitivity','רגישות החומר']
  ];
  // Exercise threshold for a "high value" work
  const HIGH_VALUE = {ILS:1000000, USD:250000, EUR:250000};
  const CUR_SIGN = {ILS:'₪', USD:'$', EUR:'€'};

  function read(){
    const d = {};
    ['studentName','borrowerInst','exhibitionTitle','venue','openDate','closeDate','lenderName','lenderType',
     'lenderContact','lenderEmail','artist','workTitle','year','invNo','medium','dimensions','insuranceValue',
     'currency','sensitivity','country'].forEach(k => d[k] = $(k).value.trim());
    d.fragile = $('fragile').checked;
    d.protected = $('protected').checked;
    d.intl = document.querySelector('input[name=dest]:checked').value === 'intl';
    d.value = Number(String(d.insuranceValue).replace(/[^\d.]/g,'')) || 0;
    d.open = d.openDate ? new Date(d.openDate + 'T00:00:00') : null;
    d.close = d.closeDate ? new Date(d.closeDate + 'T00:00:00') : null;
    d.highValue = d.value >= HIGH_VALUE[d.currency];
    return d;
  }

  function missingList(d){
    const m = REQUIRED.filter(([k]) => !d[k]);
    if (d.intl && !d.country) m.push(['country','ארץ המוצא']);
    return m;
  }

  function problems(d){
    const p = [];
    const today = new Date(); today.setHours(0,0,0,0);
    if (d.open && d.close && d.close <= d.open) p.push({type:'err', text:'תאריך הנעילה מוקדם מתאריך הפתיחה או זהה לו.'});
    if (d.lenderEmail && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d.lenderEmail)) p.push({type:'err', text:'כתובת הדוא״ל של המשאיל אינה תקינה.'});
    if (d.insuranceValue && d.value <= 0) p.push({type:'err', text:'הערך הביטוחי צריך להיות מספר גדול מאפס.'});
    if (d.open){
      const lead = d.intl ? 365 : 180;
      const days = Math.round((d.open - today) / DAY);
      if (days < lead) p.push({type:'warn', text:`נותרו ${days < 0 ? 0 : days} ימים עד הפתיחה. בהשאלה ${d.intl ? 'בינלאומית' : 'מקומית'} מקובל לפנות כ־${d.intl ? '12' : '6'} חודשים מראש, ולכן חלק מהמועדים כבר עברו.`});
    }
    return p;
  }

  function buildTasks(d){
    const t = [];
    const add = (id, title, desc, daysBefore, why, fromClose) => t.push({id,title,desc,daysBefore,why,fromClose});
    add('letter','שליחת מכתב בקשת השאלה','מכתב רשמי מראש המוסד או מהאוצר/ת, עם פרטי התערוכה והיצירה.', d.intl?365:180);
    add('facility','שליחת דוח מתקן (Facility Report)','תיאור המבנה, האבטחה, מערכות האקלים, הכיבוי והטיפול ביצירות במוסד שלכם.', d.intl?330:150);
    add('agreement','קבלת הסכם השאלה, בדיקתו וחתימה','בודקים תנאי תצוגה, ביטוח, קרדיט, צילום ושינוע לפני החתימה.', 90);
    add('credit','אישור נוסח הקרדיט והרשאות צילום','נוסח השורה בכיתוב היצירה ובקטלוג, והרשאה לשימוש בתמונות לפרסום.', 60,
        d.lenderType==='private' ? 'משאיל פרטי: לברר אם הוא מבקש להישאר בעילום שם' : '');
    add('insurance', 'הסדרת ביטוח מקיר לקיר', `פוליסה שמכסה את היצירה מרגע ההורדה מהקיר אצל המשאיל ועד החזרתה, בערך מוסכם של ${d.value ? fmtMoney(d) : '[ערך ביטוחי]'}.`, 60,
        d.highValue ? 'ערך גבוה: צפו לדרישות אבטחה ולמבטח מאושר מראש' : '');
    add('certificate','משלוח אישור ביטוח למשאיל','המשאיל לא ישחרר את היצירה לפני שקיבל אישור ביטוח בתוקף.', 30);
    add('shipping','הזמנת שינוע מקצועי לאמנות','חברת שינוע מתמחה, רכב ממוזג עם מתלים אוויריים.', 45,
        d.sensitivity==='high' ? 'חומר רגיש: נדרש שינוע מבוקר אקלים' : '');
    if (d.fragile || d.highValue || d.intl)
      add('crate','תכנון אריזה או ארגז ייעודי','ארגז מבודד שנבנה לפי מידות היצירה, בתיאום עם המשמר/ת של המשאיל.', 60,
          d.fragile ? 'יצירה שבירה' : (d.intl ? 'שינוע בינלאומי' : 'ערך גבוה'));
    if (d.intl || d.highValue || d.fragile)
      add('courier','תיאום שליח מלווה (Courier)','נציג המשאיל מלווה את היצירה ונוכח בפריקה ובתלייה. תקציב לטיסה, לינה ואש״ל.', 30,
          d.intl ? 'השאלה בינלאומית' : (d.highValue ? 'ערך גבוה' : 'יצירה שבירה'));
    if (d.intl)
      add('customs','הסדרת יבוא ויצוא זמני מול המכס','עבודה מול עמיל מכס על מסמכי כניסה זמנית והחזרה.', 45, 'השאלה בינלאומית');
    if (d.protected)
      add('cites','בדיקת היתרי CITES','חומרים ממינים מוגנים דורשים היתר מיוחד למעבר גבולות, וגם בארץ כדאי לבדוק את הדרישות.', 120, 'חומרים מוגנים');
    if (d.sensitivity==='high')
      add('climate','התאמת תנאי התצוגה לחומר רגיש','תאורה של עד כ־50 לוקס, לחות וטמפרטורה יציבות, ומגבלה על משך החשיפה לפי דרישת המשאיל.', 45, 'רגישות גבוהה');
    add('condOut','דוח מצב ביציאה מהמשאיל','מתעדים את מצב היצירה בכתב ובצילום לפני האריזה.', 14);
    add('condIn','פריקה, התאקלמות ודוח מצב בהגעה', d.sensitivity==='high' || d.intl ? 'משאירים את הארגז סגור כ־24 שעות להתאקלמות, ואז פותחים ומשווים לדוח היציאה.' : 'פותחים בנוכחות אחראי ומשווים לדוח היציאה.', 7);
    add('return','דוח מצב והחזרה בסוף התערוכה','דוח מצב לפני האריזה, שינוע חזרה וקבלת אישור הגעה מהמשאיל.', 0, '', true);
    return t;
  }

  function fmtDate(dt){ return dt.toLocaleDateString('he-IL',{day:'numeric',month:'numeric',year:'numeric'}); }
  function fmtMoney(d){ return CUR_SIGN[d.currency] + d.value.toLocaleString('he-IL'); }
  function esc(s){ return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
  function v(val, placeholder){ return val ? esc(val) : `<span class="gap">[${placeholder}]</span>`; }

  function renderTasks(d){
    const today = new Date(); today.setHours(0,0,0,0);
    const list = buildTasks(d);
    $('tasks').innerHTML = list.map(t => {
      let due = 'קבעו תאריך פתיחה';
      let late = false;
      const base = t.fromClose ? d.close : d.open;
      if (base){
        const dt = new Date(base - t.daysBefore*DAY);
        due = (t.fromClose ? 'בנעילה, ' : 'עד ') + fmtDate(dt);
        late = dt < today && !done[t.id];
      } else if (t.fromClose) due = 'קבעו תאריך נעילה';
      return `<li class="${done[t.id]?'done':''}">
        <div class="task-body">
          <label><input type="checkbox" data-task="${t.id}" ${done[t.id]?'checked':''}>${esc(t.title)}</label>
          <p>${esc(t.desc)}</p>
          ${t.why ? `<span class="why">${esc(t.why)}</span>` : ''}
        </div>
        <div class="due ${late?'late':''}">${due}${late?'<br>המועד עבר':''}</div>
      </li>`;
    }).join('');
  }

  function renderLetter(d){
    const today = fmtDate(new Date());
    const dates = (d.open && d.close) ? `${fmtDate(d.open)} עד ${fmtDate(d.close)}` : '<span class="gap">[תאריכי התערוכה]</span>';
    const work = `${v(d.artist,'שם האמן/ית')}, <em>${v(d.workTitle,'שם היצירה')}</em>${d.year ? ', ' + esc(d.year) : ''}, ${v(d.medium,'טכניקה וחומר')}, ${v(d.dimensions,'מידות')} ס״מ${d.invNo ? ' (מס׳ מלאי ' + esc(d.invNo) + ')' : ''}`;
    const value = d.value ? fmtMoney(d) : '<span class="gap">[ערך ביטוחי]</span>';
    const extra = [];
    if (d.sensitivity==='high') extra.push('אנו מודעים לרגישות החומר ונשמח לקבל את דרישותיכם לתאורה, ללחות, לטמפרטורה ולמשך התצוגה.');
    if (d.intl || d.highValue || d.fragile) extra.push('נשמח לארח שליח מלווה מטעמכם ולשאת בעלויות הנסיעה והשהייה.');
    if (d.intl) extra.push('אנו נטפל בכל הסדרי המכס הנדרשים לכניסה זמנית של היצירה ולהחזרתה.');
    $('letter').innerHTML = `
      <p>${today}</p>
      <p>לכבוד<br>${v(d.lenderContact,'איש/אשת קשר')}<br>${v(d.lenderName,'שם המוסד המשאיל')}${d.intl ? '<br>' + v(d.country,'ארץ') : ''}</p>
      <p><strong>הנדון: בקשה להשאלת יצירה לתערוכה „${v(d.exhibitionTitle,'שם התערוכה')}“</strong></p>
      <p>${v(d.borrowerInst,'המוסד המבקש')} מתכבד/ת לפנות אליכם בבקשה להשאיל את היצירה הבאה מתוך ${d.lenderType==='private' ? 'האוסף הפרטי שלכם' : 'האוסף שלכם'}:</p>
      <p>${work}</p>
      <p>התערוכה תוצג ב${v(d.venue,'מקום התצוגה')} בתאריכים ${dates}. היצירה תתרום לתערוכה [משפט או שניים על מקומה בתערוכה].</p>
      <p>אנו מתחייבים לבטח את היצירה בביטוח מקיר לקיר בערך מוסכם של ${value}, לשנע אותה באמצעות חברה המתמחה בשינוע אמנות, ולהציג אותה בתנאי אבטחה ואקלים מבוקרים. דוח המתקן (Facility Report) שלנו מצורף למכתב זה.</p>
      ${extra.length ? `<p>${extra.join(' ')}</p>` : ''}
      <p>נשמח לקבל את הסכם ההשאלה שלכם ואת כל דרישה נוספת. לכל שאלה ניתן לפנות אלינו.</p>
      <p>בכבוד רב,<br>${v(d.studentName,'שם')}<br>${v(d.borrowerInst,'המוסד המבקש')}</p>`;
  }

  function renderStatus(d){
    const m = missingList(d);
    const total = REQUIRED.length + (d.intl ? 1 : 0);
    const filled = total - m.length;
    $('tagCount').textContent = `${filled}/${total}`;
    $('meter').style.width = (filled/total*100) + '%';
    $('tagTitle').textContent = filled===0 ? 'התיק עדיין ריק' : (m.length ? `חסרים ${m.length} פרטים` : 'כל שדות החובה מולאו');
    $('tagSub').textContent = 'שדות חובה שמולאו';

    const p = problems(d);
    $('alerts').innerHTML = p.map(x => `<div class="alert ${x.type}">${esc(x.text)}</div>`).join('');

    REQUIRED.concat([['country','']]).forEach(([k]) => $(k).classList.remove('missing-field'));
    if (submitted) m.forEach(([k]) => $(k).classList.add('missing-field'));
  }

  function render(){
    const d = read();
    $('countryWrap').hidden = !d.intl;
    renderStatus(d);
    renderTasks(d);
    renderLetter(d);
    if (submitted) showSubmit(d, false);
  }

  function showSubmit(d, focusFirst){
    const m = missingList(d);
    const errs = problems(d).filter(x => x.type==='err');
    const box = $('submitMsg');
    if (!m.length && !errs.length){
      box.innerHTML = '<div class="alert ok">התיק מוכן להגשה. העתיקו את המכתב או הדפיסו אותו, והמשיכו לעבוד לפי רשימת המשימות.</div>';
      return;
    }
    let html = '<div class="alert err">אי אפשר להגיש עדיין.';
    if (m.length) html += '<ul>' + m.map(([k,l]) => `<li><button type="button" class="link" data-focus="${k}">${esc(l)}</button></li>`).join('') + '</ul>';
    if (errs.length) html += '<ul>' + errs.map(x => `<li>${esc(x.text)}</li>`).join('') + '</ul>';
    html += '</div>';
    box.innerHTML = html;
    if (focusFirst && m.length) $(m[0][0]).focus();
  }

  // Events
  $('f').addEventListener('input', render);
  $('f').addEventListener('change', render);
  $('submitBtn').addEventListener('click', () => { submitted = true; render(); showSubmit(read(), true); });
  $('submitMsg').addEventListener('click', e => {
    const k = e.target.getAttribute('data-focus');
    if (k){ if (k==='country') $('countryWrap').hidden = false; $(k).focus(); }
  });
  $('tasks').addEventListener('change', e => {
    const id = e.target.getAttribute('data-task');
    if (id){ done[id] = e.target.checked; renderTasks(read()); }
  });

  function selectTab(which){
    const isCheck = which==='check';
    $('tabCheck').setAttribute('aria-selected', isCheck);
    $('tabLetter').setAttribute('aria-selected', !isCheck);
    $('checkView').hidden = !isCheck;
    $('letterView').hidden = isCheck;
  }
  $('tabCheck').addEventListener('click', () => selectTab('check'));
  $('tabLetter').addEventListener('click', () => selectTab('letter'));

  $('copyBtn').addEventListener('click', () => {
    const text = $('letter').innerText.replace(/\n{3,}/g,'\n\n').trim();
    const ok = () => { $('copyMsg').textContent = 'המכתב הועתק.'; };
    const fallback = () => {
      const ta = document.createElement('textarea');
      ta.value = text; document.body.appendChild(ta); ta.select();
      try { document.execCommand('copy'); ok(); } catch(e){ $('copyMsg').textContent = 'ההעתקה נחסמה. סמנו את הטקסט והעתיקו ידנית.'; }
      ta.remove();
    };
    if (navigator.clipboard && window.isSecureContext) navigator.clipboard.writeText(text).then(ok, fallback);
    else fallback();
  });
  $('printBtn').addEventListener('click', () => { selectTab('letter'); window.print(); });

  render();
})();
</script>
</body>
</html>
