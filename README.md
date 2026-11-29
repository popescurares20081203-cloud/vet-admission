
<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>VET ADMISSION | USAMV</title>
<style>
:root {
  --navy:#102b49;
  --blue:#2879bd;
  --pale:#eaf3fc;
  --bg:#f4f7fb;
  --text:#20344b;
  --green:#188653;
  --red:#c83d49;
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--text);
  font-family:Arial,sans-serif
}
header{
  background:linear-gradient(120deg,#102b49,#2469a5);
  color:white;padding:25px max(20px,calc((100% - 1050px)/2))
}
.brand{font-size:23px;font-weight:800;letter-spacing:1px}
header p{color:#d5e5f4}
nav{
  position:sticky;top:0;background:white;padding:10px;
  display:flex;gap:7px;justify-content:center;flex-wrap:wrap;
  box-shadow:0 2px 10px #0001;z-index:2
}
button{
  border:0;border-radius:9px;padding:12px 16px;
  background:var(--pale);color:var(--navy);
  font-weight:bold;cursor:pointer
}
button:hover{filter:brightness(.96)}
button:disabled{opacity:.45;cursor:not-allowed}
.primary{background:var(--blue);color:white}
main{max-width:1000px;margin:auto;padding:24px 16px;min-height:65vh}
.hero,.card{
  background:white;border-radius:16px;padding:22px;
  margin-bottom:16px;box-shadow:0 3px 15px #102b4910
}
.hero{background:linear-gradient(120deg,#102b49,#2879bd);color:white}
.hero p{color:#e0edfa}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
.muted{color:#718096;font-size:14px}
.hidden{display:none!important}
.lesson-button{display:block;width:100%;text-align:left;background:#f0f5fa;margin:7px 0}
.option{
  width:100%;display:block;text-align:left;margin:9px 0;
  background:white;border:1px solid #d6e1ed;line-height:1.5
}
.option.selected{border:2px solid var(--blue);background:#edf5fc}
.option.correct{background:#ddf5e7;border:2px solid var(--green)}
.option.wrong{background:#ffe7e8;border:2px solid var(--red)}
.bar{height:8px;background:#e1eaf3;border-radius:10px;overflow:hidden}
.bar div{height:100%;background:var(--blue);transition:width .2s}
.tag{display:inline-block;padding:5px 9px;border-radius:20px;background:#eaf3fc;color:#245d91;font-size:12px}
footer{text-align:center;padding:25px;color:#718096;font-size:13px}
</style>
</head>
<body>

<header>
  <div class="brand">🐾 VET ADMISSION</div>
  <h1>USAMV București</h1>
  <p>Învață. Exersează. Reușește.</p>
</header>

<nav>
  <button onclick="page('home')">Acasă</button>
  <button onclick="page('lessons')">Lecții Biologie</button>
  <button onclick="page('tests')">Teste grilă</button>
  <button onclick="page('progress')">Progresul meu</button>
</nav>

<main>

<section id="home">
  <div class="hero">
    <span class="tag">PLATFORMĂ DE PREGĂTIRE</span>
    <h1>Pregătește-te pentru admitere!</h1>
    <p>Lecții, teste și simulări pentru Medicina Veterinară.</p>
    <button class="primary" onclick="page('lessons')">Începe să înveți →</button>
  </div>
  <h2>Biblioteca ta</h2>
  <div class="grid">
    <div class="card">
      <h3>📗 Biologie</h3>
      <p class="muted">Lecții și teste individuale.</p>
      <button onclick="page('lessons')">Deschide</button>
    </div>
    <div class="card">
      <h3>🧪 Chimie organică</h3>
      <p class="muted">Modulul va fi adăugat în etapa următoare.</p>
    </div>
    <div class="card">
      <h3>📝 Simulări</h3>
      <p class="muted">Teste de admitere în dezvoltare.</p>
    </div>
  </div>
</section>

<section id="lessons" class="hidden">
  <h2>📗 Lecții de Biologie</h2>
  <p class="muted">Alege lecția pentru a vedea teoria și testele disponibile.</p>
  <div id="lessonList" class="grid"></div>
  <div id="lessonDetail" class="card hidden"></div>
</section>

<section id="tests" class="hidden">
  <h2>📝 Teste grilă</h2>
  <div class="card">
    <p class="muted">Alege capitolul și tipul testului.</p>
    <label for="chapter">Capitol</label>
    <select id="chapter" onchange="updateTestOptions()"
      style="display:block;width:100%;padding:12px;margin:8px 0">
      <option value="celula">Celula</option>
      <option value="tesuturi">Țesuturile</option>
    </select>
    <label for="mode">Tipul testului</label>
    <select id="mode" style="display:block;width:100%;padding:12px;margin:8px 0">
      <option value="rapid">Test rapid – 10 întrebări</option>
      <option value="mediu">Test mediu – 20 întrebări</option>
      <option value="dificil">Test dificil – 30 întrebări</option>
      <option value="final">Test final – 40 întrebări</option>
    </select>
    <p class="muted" id="available"></p>
    <button class="primary" onclick="startTest()">Începe testul →</button>
  </div>
  <div id="quiz" class="card hidden">
    <div style="display:flex;justify-content:space-between;gap:10px">
      <strong id="quizTitle">Test</strong>
      <span id="counter" class="muted"></span>
    </div>
    <div class="bar"><div id="barFill" style="width:0%"></div></div>
    <h3 id="question"></h3>
    <div id="answers"></div>
    <div id="feedback"></div>
    <button class="primary" id="checkBtn" onclick="checkAnswer()">Verifică răspunsul</button>
    <button class="primary hidden" id="nextBtn" onclick="nextQuestion()">Următoarea întrebare →</button>
  </div>
  <div id="finalResult" class="card hidden"></div>
</section>

<section id="progress" class="hidden">
  <h2>📊 Progresul meu</h2>
  <div class="card">
    <h3 id="totalTests">Teste finalizate: 0</h3>
    <h3 id="totalCorrect">Răspunsuri corecte: 0</h3>
    <p id="average">Media răspunsurilor corecte: 0%</p>
    <h3>Întrebări salvate pentru recapitulare</h3>
    <div id="mistakes"></div>
    <button onclick="clearProgress()">Resetează progresul</button>
  </div>
</section>

</main>

<footer>
  VET ADMISSION · USAMV București · Proiect educațional independent
</footer>

<script>
const lessons = {
  celula: {
    name:"Celula",
    description:"Organizarea și componentele celulare",
    theory:"Celula este unitatea structurală, funcțională și genetică a organismelor vii. Printre componentele celulei eucariote se numără membrana plasmatică, citoplasma și nucleul. Organitele îndeplinesc funcții specializate.",
    tests:[
      {q:"Care este unitatea structurală și funcțională a organismelor vii?",a:["Țesutul","Organul","Celula","Sistemul de organe","Organismul"],c:2,e:"Celula este unitatea structurală și funcțională a organismelor vii."},
      {q:"Care organit participă la producerea ATP?",a:["Ribozomul","Mitocondria","Lizozomul","Aparatul Golgi","Nucleul"],c:1,e:"Mitocondria este principalul sediu al producerii ATP prin respirație celulară."},
      {q:"Care este rolul principal al membranei plasmatice?",a:["Sinteza proteinelor","Depozitarea ADN-ului","Reglarea schimburilor cu mediul","Digestia intracelulară","Producerea ribozomilor"],c:2,e:"Membrana plasmatică delimitează celula și controlează schimburile cu mediul."},
      {q:"Unde se găsește cea mai mare parte a materialului genetic al celulei eucariote?",a:["În nucleu","În aparatul Golgi","În lizozomi","În membrana plasmatică","În centrioli"],c:0,e:"Nucleul conține cea mai mare parte a materialului genetic al celulei eucariote."},
      {q:"Care structură este implicată direct în sinteza proteinelor?",a:["Lizozomul","Ribozomul","Mitocondria","Centriolul","Vacuola"],c:1,e:"Ribozomii sunt structurile celulare responsabile de sinteza proteinelor."}
    ]
  },
  tesuturi: {
    name:"Țesuturile",
    description:"Clasificare, structură și funcții",
    theory:"Țesutul reprezintă o grupare de celule cu structură și funcții asemănătoare, împreună cu substanța intercelulară. Principalele categorii sunt țesutul epitelial, conjunctiv, muscular și nervos.",
    tests:[
      {q:"Care este principala caracteristică a țesutului epitelial?",a:["Celule strâns unite și puțină substanță intercelulară","Abundență de fibre musculare","Prezența exclusivă a neuronilor","Contracție voluntară","Matrice mineralizată"],c:0,e:"Țesutul epitelial este alcătuit din celule apropiate, cu puțină substanță intercelulară."},
      {q:"Care dintre următoarele este un tip de țesut conjunctiv?",a:["Țesut nervos","Țesut epitelial","Țesut cartilaginos","Țesut glandular","Țesut muscular cardiac"],c:2,e:"Țesutul cartilaginos este un țesut conjunctiv specializat."},
      {q:"Ce tip de țesut este specializat în transmiterea impulsurilor nervoase?",a:["Conjunctiv","Epitelial","Muscular","Nervos","Adipos"],c:3,e:"Țesutul nervos este specializat în recepția și transmiterea informației."},
      {q:"Care este funcția caracteristică a țesutului muscular?",a:["Contracția","Secreția bilei","Filtrarea sângelui","Producerea anticorpilor","Depozitarea calciului exclusiv"],c:0,e:"Țesutul muscular este specializat în contracție."},
      {q:"Care dintre următoarele este o funcție a epiteliului glandular?",a:["Contracția oaselor","Secreția","Transmiterea impulsurilor","Formarea cartilajului","Transportul oxigenului"],c:1,e:"Epiteliul glandular este specializat în secreție."}
    ]
  }
};

let activeChapter="celula";
let questions=[];
let index=0;
let selected=-1;
let score=0;
let mistakes=[];
let testActive=false;

function page(id){
  document.querySelectorAll("main section").forEach(s=>s.classList.add("hidden"));
  document.getElementById(id).classList.remove("hidden");
  if(id==="progress")renderProgress();
}
function renderLessons(){
  document.getElementById("lessonList").innerHTML=
  Object.entries(lessons).map(([id,l])=>`
    <div class="card">
      <h3>${l.name}</h3>
      <p class="muted">${l.description}</p>
      <button onclick="openLesson('${id}')">Deschide lecția</button>
    </div>`).join("");
}
function openLesson(id){
  activeChapter=id;
  const l=lessons[id];
  const box=document.getElementById("lessonDetail");
  box.classList.remove("hidden");
  box.innerHTML=`
    <span class="tag">BIOLOGIE</span>
    <h2>${l.name}</h2>
    <h3>Teorie</h3>
    <p>${l.theory}</p>
    <h3>Teste disponibile</h3>
    <p class="muted">Testele folosesc întrebările disponibile în banca demonstrativă. Vom extinde banca pentru fiecare capitol.</p>
    <button class="primary" onclick="page('tests');document.getElementById('chapter').value='${id}';updateTestOptions()">Începe testul acestei lecții →</button>`;
  box.scrollIntoView({behavior:"smooth"});
}
function updateTestOptions(){
  const id=document.getElementById("chapter").value;
  const n=lessons[id].tests.length;
  document.getElementById("available").textContent=
  `Întrebări disponibile momentan: ${n}. Testele mai lungi vor necesita completarea băncii.`;
}
function startTest(){
  activeChapter=document.getElementById("chapter").value;
  const mode=document.getElementById("mode").value;
  const wanted={rapid:10,mediu:20,dificil:30,final:40}[mode];
  const bank=lessons[activeChapter].tests;
  if(bank.length<wanted){
    alert(`Acest test necesită ${wanted} întrebări. În banca demonstrativă există momentan ${bank.length}. Nu vom repeta întrebările pentru a umple testul. Extindem mai întâi banca de grile.`);
    return;
  }
  questions=bank.slice(0,wanted);
  index=0;score=0;selected=-1;mistakes=[];
  testActive=true;
  document.getElementById("quiz").classList.remove("hidden");
  document.getElementById("finalResult").classList.add("hidden");
  document.getElementById("quizTitle").textContent=lessons[activeChapter].name;
  renderQuestion();
}
function renderQuestion(){
  selected=-1;
  const q=questions[index];
  document.getElementById("counter").textContent=
  `Întrebarea ${index+1}/${questions.length}`;
  document.getElementById("barFill").style.width=
  `${index/questions.length*100}%`;
  document.getElementById("question").textContent=q.q;
  document.getElementById("feedback").innerHTML="";
  document.getElementById("checkBtn").classList.remove("hidden");
  document.getElementById("nextBtn").classList.add("hidden");
  document.getElementById("answers").innerHTML=q.a.map((a,i)=>`
    <button class="option" id="answer${i}" onclick="choose(${i})">
    ${String.fromCharCode(65+i)}. ${a}</button>`).join("");
}
function choose(i){
  selected=i;
  questions[index].a.forEach((_,j)=>{
    document.getElementById("answer"+j).classList.toggle("selected",j===i);
  });
}
function checkAnswer(){
  if(selected===-1){alert("Alege un răspuns.");return;}
  const q=questions[index];
  const right=selected===q.c;
  if(right)score++;
  else mistakes.push({chapter:lessons[activeChapter].name,question:q.q,answer:q.a[q.c]});
  q.a.forEach((_,i)=>{
    const b=document.getElementById("answer"+i);
    b.disabled=true;
    if(i===q.c)b.classList.add("correct");
    if(i===selected&&!right)b.classList.add("wrong");
  });
  document.getElementById("feedback").innerHTML=
  `<div class="card"><strong>${right?"Corect!":"Răspuns incorect."}</strong><p>${q.e}</p></div>`;
  document.getElementById("checkBtn").classList.add("hidden");
  document.getElementById("nextBtn").classList.remove("hidden");
}
function nextQuestion(){
  index++;
  if(index<questions.length){renderQuestion();return;}
  finishTest();
}
function finishTest(){
  testActive=false;
  const old=JSON.parse(localStorage.getItem("vetData")||'{"tests":0,"correct":0,"total":0,"mistakes":[]}');
  old.tests++;
  old.correct+=score;
  old.total+=questions.length;
  old.mistakes.push(...mistakes);
  localStorage.setItem("vetData",JSON.stringify(old));
  document.getElementById("quiz").classList.add("hidden");
  const result=document.getElementById("finalResult");
  result.classList.remove("hidden");
  result.innerHTML=`
    <h2>Test finalizat!</h2>
    <h1>${score}/${questions.length}</h1>
    <p>Ai răspuns corect la ${Math.round(score/questions.length*100)}% dintre întrebări.</p>
    <button class="primary" onclick="startTest()">Repetă testul</button>
    <button onclick="page('progress')">Vezi progresul</button>`;
}
function renderProgress(){
  const d=JSON.parse(localStorage.getItem("vetData")||'{"tests":0,"correct":0,"total":0,"mistakes":[]}');
  document.getElementById("totalTests").textContent="Teste finalizate: "+d.tests;
  document.getElementById("totalCorrect").textContent="Răspunsuri corecte: "+d.correct;
  document.getElementById("average").textContent=
  "Media răspunsurilor corecte: "+(d.total?Math.round(d.correct/d.total*100):0)+"%";
  document.getElementById("mistakes").innerHTML=d.mistakes.length?
  d.mistakes.map(m=>`<p><strong>${m.chapter}:</strong> ${m.question}<br><span class="muted">Corect: ${m.answer}</span></p>`).join(""):
  "<p class='muted'>Nu ai încă întrebări greșite salvate.</p>";
}
function clearProgress(){
  if(confirm("Sigur vrei să ștergi tot progresul?")){
    localStorage.removeItem("vetData");renderProgress();
  }
}
renderLessons();
updateTestOptions();
</script>
</body>
</html>
