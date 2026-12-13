# rayans-potion-shop
A magical potion shop made with love  for Rayan.
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#241a3d">
<title>RAYAN'S POTION SHOP</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Tajawal:wght@400;500;700;800&display=swap');
:root{--bg:#171329;--panel:#241d3b;--panel2:#30264a;--gold:#f4d58a;--cream:#fff4df;--muted:#c9bfdc;--pink:#f4a9cb;--blue:#9ed7ef;--mint:#a9dfc5}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--cream);font-family:'Tajawal',sans-serif;background:radial-gradient(ellipse at 50% -10%,#55416f 0%,transparent 48%),radial-gradient(circle at 8% 80%,#382b58 0,transparent 28%),var(--bg);overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.32;background-image:radial-gradient(2px 2px at 20% 30%,#fff 50%,transparent 60%),radial-gradient(1px 1px at 70% 20%,#fff 50%,transparent 60%),radial-gradient(2px 2px at 80% 70%,#fff 50%,transparent 60%),radial-gradient(1px 1px at 35% 85%,#fff 50%,transparent 60%);background-size:240px 220px,190px 180px,280px 260px,210px 230px}
.wrap{width:min(1100px,92%);margin:auto;position:relative;padding:30px 0 55px}
header{text-align:center;padding:22px 10px 18px}
.eyebrow{color:var(--gold);letter-spacing:3px;font-size:11px;font-weight:700}
h1{font-family:'Amiri',serif;font-size:clamp(34px,7vw,62px);line-height:1.15;margin:9px 0 2px;color:#fff0c9;text-shadow:0 4px 25px #e9b96a55}
.subtitle{color:var(--muted);font-size:15px}
.welcome{max-width:680px;margin:20px auto 25px;padding:15px 20px;border:1px solid #d7b97855;background:#ffffff09;border-radius:18px;line-height:1.9;color:#f4e8d7}
.counter{display:inline-flex;align-items:center;gap:8px;color:var(--gold);font-size:13px;margin-top:5px}
.section-title{display:flex;align-items:center;gap:12px;margin:28px 0 16px;color:#f9e6bd;font-family:'Amiri',serif;font-size:25px}
.section-title:after{content:"";height:1px;flex:1;background:linear-gradient(90deg,transparent,#c7a86d88)}
.grid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:14px}
.card{border:1px solid #ffffff20;border-radius:20px;background:linear-gradient(155deg,#ffffff12,#ffffff04);padding:15px 10px 13px;text-align:center;cursor:pointer;color:inherit;min-height:188px;transition:.22s;position:relative;overflow:hidden}
.card:hover{transform:translateY(-5px);border-color:#f4d58a99;background:linear-gradient(155deg,#ffffff20,#ffffff08);box-shadow:0 12px 30px #0004}
.card:focus-visible,button:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.bottle{width:74px;height:91px;margin:0 auto 8px;position:relative;filter:drop-shadow(0 7px 8px #0005)}
.bottle .neck{position:absolute;width:27px;height:18px;left:24px;top:0;border:3px solid #e8d4b6;border-bottom:0;border-radius:6px 6px 0 0;background:#ffffff20}
.bottle .cork{position:absolute;z-index:2;width:29px;height:10px;left:23px;top:-5px;border-radius:5px;background:#c99d64;border:1px solid #f3d5a1}
.bottle .glass{position:absolute;left:8px;top:15px;width:58px;height:72px;border:2px solid #f3e8d588;border-radius:15px 15px 21px 21px;background:linear-gradient(110deg,#ffffff50 0%,#ffffff08 25%,#ffffff12 70%,#ffffff35 100%);overflow:hidden}
.bottle .liquid{position:absolute;bottom:0;left:0;right:0;height:68%;background:var(--liquid);border-radius:8px 8px 17px 17px;opacity:.9}
.bottle .shine{position:absolute;left:9px;top:10px;width:7px;height:38px;border-radius:9px;background:#fff9;transform:rotate(7deg)}
.bottle .spark{position:absolute;right:9px;top:27px;color:#fff;font-size:14px}
.card h3{font-size:16px;margin:3px 0 5px}
.card .desc{font-size:11px;color:var(--muted);line-height:1.5;min-height:30px}
.uses{font-size:11px;color:var(--gold);margin-top:9px}
.uses .dots{letter-spacing:3px;color:#f7d98f}
.card.empty{opacity:.48;filter:grayscale(.6)}
.card.empty:after{content:"نفدت";position:absolute;top:12px;left:12px;background:#171329cc;color:#f4c5ce;border:1px solid #f4c5ce55;border-radius:20px;padding:4px 9px;font-size:10px}
.note{text-align:center;color:#aa9fbe;font-size:12px;margin:20px 0 0;line-height:1.8}
footer{text-align:center;color:#9f94b4;font-size:12px;margin-top:35px}
footer strong{color:var(--gold);font-weight:500}
.modal{position:fixed;inset:0;z-index:5;background:#100c1dcc;display:none;align-items:center;justify-content:center;padding:18px;backdrop-filter:blur(8px)}
.modal.show{display:flex}
.dialog{width:min(470px,100%);border:1px solid #e8cb8b66;border-radius:25px;background:radial-gradient(circle at 50% 0%,#57416d,#2a2142 56%,#211a36);padding:25px 22px 22px;text-align:center;box-shadow:0 25px 90px #0009;position:relative;animation:appear .25s ease}
@keyframes appear{from{opacity:0;transform:translateY(12px) scale(.97)}to{opacity:1;transform:none}}
.close{position:absolute;left:14px;top:12px;border:0;background:#ffffff12;color:#fff;border-radius:50%;width:34px;height:34px;font-size:20px;cursor:pointer}
.modal-bottle{transform:scale(1.25);margin:18px auto 24px;width:90px;height:100px}
.dialog h2{font-family:'Amiri',serif;font-size:31px;color:#ffe8b4;margin:4px 0}
.dialog .blurb{color:#d7cce4;line-height:1.8;font-size:14px}
.usage-count{display:inline-block;margin:14px 0 6px;padding:7px 13px;border-radius:30px;background:#ffffff12;color:var(--gold);font-size:12px}
.message{display:none;margin:16px 0 12px;padding:18px 16px;border-radius:17px;background:#fff8e9;color:#44334f;line-height:2;font-family:'Amiri',serif;font-size:21px;border:1px solid #f3d89d}
.message small{display:block;font-family:'Tajawal',sans-serif;font-size:11px;color:#8b7894;margin-top:10px}
.primary,.secondary{border:0;border-radius:13px;padding:12px 19px;font-family:inherit;font-size:14px;font-weight:700;cursor:pointer;transition:.2s}
.primary{background:linear-gradient(135deg,#f6dfa5,#d7ad68);color:#342442;box-shadow:0 5px 18px #d7ad6833}
.primary:hover{transform:translateY(-2px);filter:brightness(1.05)}
.secondary{background:#ffffff12;color:#f4e7d5;border:1px solid #ffffff20;margin-top:9px}
.primary:disabled{opacity:.5;cursor:not-allowed}
.thanks{font-size:11px;color:#b9abc9;margin-top:12px}
@media(max-width:800px){.grid{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:480px){.wrap{width:94%;padding-top:18px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.card{min-height:176px;padding:13px 8px}.bottle{transform:scale(.9);margin-bottom:2px}.welcome{font-size:13px;padding:12px}.section-title{font-size:22px}}
</style>
</head>
<body>
<main class="wrap">
<header>
  <div class="eyebrow">A LITTLE MAGIC FOR EVERY KIND OF DAY</div>
  <h1>RAYAN'S POTION SHOP</h1>
  <div class="subtitle">متجر الجرعات السحرية لريان</div>
  <div class="welcome">أهلًا بكِ في متجركِ الصغير يا ريان…<br>هنا جرعات صُنعت بحب، لكل يوم شعور مختلف. اختاري ما تحتاجينه اليوم، واتركي لي مهمة تذكيركِ بأنكِ غالية. ✦</div>
  <div class="counter">✧ <span id="totalLeft">30</span> جرعة سحرية متبقية في المتجر</div>
</header>
<div class="section-title">رفوف الجرعات <span style="font:12px 'Tajawal';color:#b9abc9">اختاري قارورتكِ</span></div>
<section class="grid" id="potions"></section>
<p class="note">لكل جرعة ثلاثة استخدامات فقط. اختاريها في الوقت الذي تحتاجينها فيه.<br>هذه الجرعات تذكيرات صغيرة بالمحبة، وليست بديلًا عن الراحة أو طلب الدعم عند الحاجة.</p>
<footer>مُحضّرة خصيصًا لـ <strong>ريان</strong>، بكل محبة ✦</footer>
</main>
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
 <div class="dialog">
  <button class="close" id="close" aria-label="إغلاق">×</button>
  <div id="modalBottle" class="modal-bottle"></div>
  <h2 id="modalTitle"></h2>
  <p class="blurb" id="modalDesc"></p>
  <div class="usage-count" id="usageCount"></div>
  <div class="message" id="message"></div>
  <button class="primary" id="useBtn">استخدمي جرعة ✦</button>
  <div><button class="secondary" id="backBtn">العودة إلى الرفوف</button></div>
  <div class="thanks">تذكّري: أنتِ تستحقين اللطف في كل أيامكِ.</div>
 </div>
</div>
<script>
const potions = [
 {id:'joy',name:'جرعة السعادة',tag:'للأيام التي تحتاج ابتسامة',color:'#f6a6bd',desc:'قليل من البهجة لقلبكِ، وسبب صغير لتبتسمي.',messages:[
 'يا ريان، لا تسمحين ليوم عابر يسرق منكِ بهجتك. أتمنى لكِ أيامًا تضحكين فيها من قلبك، وأحبك كثيرًا.',
 'هذه الجرعة تذكير بأن الأيام الجميلة ما زالت قادمة، وأن وجودكِ بحد ذاته شيء جميل. ابتسمي يا حلوة، أحبك.',
 'لو أقدر، خبّيت لكِ داخل هذه القارورة ألف سبب للفرح. لا تنسين أنكِ تستحقين السعادة دائمًا.'
 ]},
 {id:'calm',name:'جرعة الهدوء',tag:'للتوتر وكثرة التفكير',color:'#9fc9ec',desc:'استراحة صغيرة عندما يصبح كل شيء كثيرًا.',messages:[
 'خذي نفسًا وامنحي نفسكِ بعض الوقت يا ريان. مو لازم تحلين كل شيء الآن، خطوة واحدة تكفي. أحبك وأتمنى لكِ الطمأنينة.',
 'تذكّري أن لكِ الحق ترتاحين، وأن مو كل شيء يحتاج إجابة فورية. هونّيها على نفسك، أنا أحبك.',
 'هذه الجرعة تقول لكِ: اتركي ما تستطيعين تأجيله، واهتمي بنفسك قليلًا. تستحقين الهدوء يا ريان.'
 ]},
 {id:'laugh',name:'جرعة الضحك',tag:'لما تحتاجين ضحكة',color:'#f5ce79',desc:'جرعة خفيفة لطرد الجدية الزائدة.',messages:[
 'ممنوع العبوس لمدة خمس دقائق! عندي اعتراض رسمي على أي يوم ما يطلع منكِ ضحكة. أحب ضحكتك يا ريان.',
 'تخيّلي أن هذه القارورة فيها صوت ضحكتك، بس انتبهي لا تفتحينها بمكان هادئ وتنفجرين ضحك.',
 'أرسلت لكِ جرعة ضحك مركّزة، آثارها الجانبية المحتملة: ابتسامة بلا سبب وتذكّر سوالفنا الغريبة. أحبك!'
 ]},
 {id:'confidence',name:'جرعة الثقة',tag:'حين تنسين قدر نفسك',color:'#c5a4e8',desc:'لتتذكري قدراتكِ وكل ما يميزكِ.',messages:[
 'يا ريان، لا تصغّرين من نفسك أبدًا. فيكِ أشياء جميلة وقدرات تستحقين أن تفخري بها. أنا مؤمنة فيكِ.',
 'مو مطلوب منكِ تكونين كاملة عشان تكونين رائعة. كوني أنتِ، وهذا أكثر من كافٍ. أحبك.',
 'إذا شكّيتي بنفسك اليوم، استعيري نظرتي لكِ: أشوف إنسانة مميزة وتستحق كل خير.'
 ]},
 {id:'courage',name:'جرعة الشجاعة',tag:'قبل خطوة جديدة',color:'#eea77d',desc:'دفعة لطيفة لتجربة ما تترددين فيه.',messages:[
 'أنتِ قدّها يا ريان. خوض التجارب مو معناه ما نخاف، معناه نعطي أنفسنا فرصة رغم الخوف. أنا أشجعك دائمًا.',
 'ابدئي بخطوة صغيرة، ولا تطلبين من نفسك معرفة الطريق كله. فخورة فيكِ مهما كانت النتيجة.',
 'هذه الجرعة تذكير بأنكِ أقوى مما تتوقعين، وأن المحاولة بحد ذاتها إنجاز. أحبك!'
 ]},
 {id:'energy',name:'جرعة النشاط',tag:'عندما تحتاجين دفعة',color:'#a7d9b7',desc:'بداية جديدة بطاقة هادئة ولطيفة.',messages:[
 'يلا يا ريان، خطوة صغيرة ونبدأ! لا تضغطين على نفسك، بس أعطي يومك فرصة جديدة. أنا أشجعك.',
 'مو لازم تنجزين كل شيء مرة وحدة. اختاري شيئًا واحدًا وابدئي، والباقي يجي بالتدريج.',
 'أرسلت لكِ شحنة حماس، ومعها تذكير: خذي راحتك إذا احتجتِ، أنتِ مو آلة إنجاز. أحبك.'
 ]},
 {id:'luck',name:'جرعة الحظ',tag:'قبل يوم أو مناسبة مهمة',color:'#e9cf83',desc:'أمنية حلوة ترافقكِ في خطوتكِ القادمة.',messages:[
 'حظًا جميلًا يا ريان! أتمنى أن تجيكِ الأشياء على قد طيبة قلبك، وأن يكون يومك ألطف مما تتوقعين.',
 'اعتبري هذه الجرعة دعوة صغيرة بأن تتيسر أمورك وترافقك الأخبار الحلوة. أنا معك بالدعاء والتشجيع.',
 'أتمنى لكِ توفيقًا يفرح قلبك، ونتائج تليق بتعبك. ثقي بنفسك، وأحبك كثيرًا.'
 ]},
 {id:'love',name:'جرعة المحبة',tag:'لما تحتاجين تذكيرًا',color:'#f19fbd',desc:'رسالة صغيرة تؤكد لكِ أنكِ محبوبة.',messages:[
 'هذه الجرعة ما تحتاج سببًا: أنا أحبك يا ريان، وأحب وجودك وتفاصيلك، وممتنة لأنك صديقتي.',
 'لو نسيتِ اليوم كم أنتِ غالية، تعالي خذي هذه الجرعة مرة ثانية… أنا أحبك أكثر مما تعرفين.',
 'وجودك في حياتي من الأشياء اللي أعتز فيها. لا تشكّين للحظة أنكِ شخص عزيز ومحبوب.'
 ]},
 {id:'hope',name:'جرعة الأمل',tag:'عندما يبدو الطريق غامضًا',color:'#9fcde0',desc:'نافذة صغيرة على احتمالات جميلة.',messages:[
 'مو لازم تعرفين وش بيصير بكرة يا ريان. يكفي أنكِ تعطين الأيام فرصة، ويمكن القادم يحمل لكِ أشياء أجمل مما تخيلتِ.',
 'الأيام تتغير، والمشاعر تتغير، والفرص تجي بأشكال ما نتوقعها. أتمنى لكِ مستقبلًا مليئًا بما يسعدك.',
 'خلي في قلبك مساحة للأشياء الحلوة اللي ما وصلتكِ للحين. أنا أتمنى لكِ الخير دائمًا.'
 ]},
 {id:'rest',name:'جرعة الراحة',tag:'لنهاية يوم طويل',color:'#b7a9e7',desc:'إذن صغير بالتوقف واستعادة طاقتكِ.',messages:[
 'انتهى وقت الركض يا ريان، الحين وقت الراحة. مو لازم تكونين منتجة كل لحظة؛ يكفي أنكِ بذلتِ جهدك اليوم. أحبك.',
 'اقفلي صفحة اليوم بهدوء، وخلي الباقي لبكرة. أتمنى لكِ ليلة هادئة وقلبًا مطمئنًا.',
 'هذه الجرعة تمنحكِ تصريحًا رسميًا للراحة بلا تأنيب ضمير. اهتمي بنفسك، فأنتِ مهمة.'
 ]}
];
const STORE_KEY='rayans_potion_shop_uses_v1';
let usage=loadUsage(), active=null;
function loadUsage(){try{const x=JSON.parse(localStorage.getItem(STORE_KEY)||'{}');const o={};potions.forEach(p=>o[p.id]=Math.max(0,Math.min(3,Number.isInteger(x[p.id])?x[p.id]:3)));return o}catch(e){const o={};potions.forEach(p=>o[p.id]=3);return o}}
function saveUsage(){try{localStorage.setItem(STORE_KEY,JSON.stringify(usage))}catch(e){}}
function bottle(color,extra=''){return `<div class="bottle ${extra}" style="--liquid:${color}"><div class="cork"></div><div class="neck"></div><div class="glass"><div class="liquid"></div><div class="shine"></div><div class="spark">✦</div></div></div>`}
function render(){
 const grid=document.getElementById('potions');
 grid.innerHTML=potions.map(p=>{const n=usage[p.id];return `<button class="card ${n===0?'empty':''}" data-id="${p.id}" aria-label="${p.name}، متبقي ${n} استخدامات">${bottle(p.color)}<h3>${p.name}</h3><div class="desc">${p.tag}</div><div class="uses">المتبقي: ${n} / 3 <span class="dots">${'●'.repeat(n)}${'○'.repeat(3-n)}</span></div></button>`}).join('');
 grid.querySelectorAll('.card').forEach(el=>el.addEventListener('click',()=>openPotion(el.dataset.id)));
 document.getElementById('totalLeft').textContent=Object.values(usage).reduce((a,b)=>a+b,0);
}
function openPotion(id){
 active=potions.find(p=>p.id===id);if(!active)return;
 document.getElementById('modalBottle').innerHTML=bottle(active.color);
 document.getElementById('modalTitle').textContent=active.name;
 document.getElementById('modalDesc').textContent=active.desc;
 document.getElementById('message').style.display='none';
 document.getElementById('message').innerHTML='';
 updateModal();
 document.getElementById('useBtn').style.display=usage[id]>0?'inline-block':'none';
 document.getElementById('modal').classList.add('show');
}
function updateModal(){
 const n=usage[active.id];
 document.getElementById('usageCount').textContent=`متبقي لكِ ${n} من 3 استخدامات`;
 const btn=document.getElementById('useBtn');
 btn.disabled=n===0;
 if(n===0){btn.textContent='نفدت هذه الجرعة';document.getElementById('useBtn').style.display='inline-block'}
 else btn.textContent='استخدمي جرعة ✦';
}
function usePotion(){
 if(!active||usage[active.id]<=0)return;
 const before=usage[active.id];usage[active.id]=before-1;saveUsage();render();updateModal();
 const msg=document.getElementById('message');
 msg.innerHTML=active.messages[3-before]+`<small>رسالة صغيرة من شخص يحبكِ ✦</small>`;
 msg.style.display='block';
}
function closeModal(){document.getElementById('modal').classList.remove('show');active=null}
document.getElementById('useBtn').addEventListener('click',usePotion);
document.getElementById('close').addEventListener('click',closeModal);
document.getElementById('backBtn').addEventListener('click',closeModal);
document.getElementById('modal').addEventListener('click',e=>{if(e.target.id==='modal')closeModal()});
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeModal()});
render();
</script>
</body>
</html>
