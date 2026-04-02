OCTYPE html>

<html lang="ar">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Joudy AI 💖</title>  
<style>  
body{  
margin:0;  
font-family:Arial;  
background:linear-gradient(135deg,#ff9ac9,#ffe6f0);  
}  /* Login */
#loginPage{
display:flex;
height:100vh;
justify-content:center;
align-items:center;
}
.box{
background:white;
padding:30px;
border-radius:20px;
text-align:center;
width:300px;
}
input{
width:100%;
padding:10px;
margin-top:10px;
border-radius:10px;
border:1px solid #ccc;
}

/* Main */
#mainSite{display:none;}

header{
background:#ff1493;
color:white;
padding:15px;
display:flex;
justify-content:space-between;
}

nav{
display:flex;
justify-content:center;
background:#ff69b4;
}
nav button{
margin:10px;
padding:10px;
border:none;
border-radius:10px;
cursor:pointer;
}

section{display:none;padding:20px;}
.active{display:block;}

.card{
background:white;
padding:20px;
border-radius:20px;
max-width:500px;
margin:auto;
}

textarea,select,input[type=range]{
width:100%;
margin-top:10px;
padding:10px;
border-radius:10px;
}

button.action{
margin-top:10px;
padding:12px;
border:none;
border-radius:10px;
background:#ff1493;
color:white;
cursor:pointer;
}

#chatBox{
height:300px;
overflow:auto;
background:#f1f1f1;
padding:10px;
border-radius:10px;
}
</style>

</head>  <body>  <!-- LOGIN -->  <div id="loginPage">  
<div class="box">  
<h2>🔐 تسجيل الدخول</h2>  
<input id="username" placeholder="اسمك">  
<input id="password" type="password" placeholder="كلمة السر">  
<button onclick="login()">دخول</button>  
</div>  
</div>  <!-- MAIN -->  <div id="mainSite">  <header>  
<span id="userName"></span>  
<button onclick="logout()">🚪 خروج</button>  
</header>  <nav>  
<button onclick="show('home')">🏠</button>  
<button onclick="show('voice')">🎧</button>  
<button onclick="show('fav')">❤️</button>  
<button onclick="show('chat')">💬</button>  
</nav>  <!-- HOME -->  <section id="home" class="active">  
<div class="card">  
<h2 id="welcomeText"></h2>  
<p>هنا تقدر تحول النص لصوت بالAI 🎧💖</p>  
<p>وكمان تقدر تعمل محادثة مع Joudy AI 💬🤖</p>  
</div>  
</section>  <!-- VOICE -->  <section id="voice">  
<div class="card">  
<h2>🎧 تحويل النص لصوت</h2>  
<textarea id="text"></textarea>  
<button class="action" onclick="startRecognition()">🎤 اتكلم</button>  
<select id="voiceSelect"></select>  
<input type="range" id="rate" min="0.5" max="2" step="0.1" value="1">  
<input type="range" id="pitch" min="0" max="2" step="0.1" value="1">  
<button class="action" onclick="speak()">تشغيل</button>  
<button class="action" onclick="stop()">إيقاف</button>  
<button class="action" onclick="saveFav()">❤️ حفظ</button>  
</div>  
</section>  <!-- FAVORITES -->  <section id="fav">  
<div class="card">  
<h2>❤️ المفضلة</h2>  
<ul id="favList"></ul>  
</div>  
</section>  <!-- CHAT -->  <section id="chat">  
<div class="card">  
<h2>💬 Joudy AI</h2>  
<div id="chatBox"></div>  
<input id="userInput" placeholder="اكتب سؤالك...">  
<button class="action" onclick="sendMessage()">إرسال</button>  
</div>  
</section>  </div>  <script>  
  
/* LOGIN */  
function login(){  
if(username.value && password.value){  
localStorage.setItem("user",username.value);  
enter(username.value);  
}else alert("اكتب البيانات!");  
}  
  
function enter(user){  
loginPage.style.display="none";  
mainSite.style.display="block";  
  
userName.innerText="👤 "+user;  
welcomeText.innerText="أهلاً بيك يا "+user+" 💖";  
  
loadFav();  
}  
  
window.onload=function(){  
let user=localStorage.getItem("user");  
if(user) enter(user);  
}  
  
function logout(){  
localStorage.clear();  
location.reload();  
}  
  
/* NAVIGATION */  
function show(id){  
document.querySelectorAll("section").forEach(s=>s.classList.remove("active"));  
document.getElementById(id).classList.add("active");  
}  
  
/* VOICES */  
let voices=[];  
function loadVoices(){  
voices=speechSynthesis.getVoices();  
voiceSelect.innerHTML="";  
voices.forEach((v,i)=>{  
let o=document.createElement("option");  
o.value=i;  
o.textContent=v.name;  
voiceSelect.appendChild(o);  
});  
}  
speechSynthesis.onvoiceschanged=loadVoices;  
loadVoices();  
  
function speak(){  
let u=new SpeechSynthesisUtterance(text.value);  
u.voice=voices[voiceSelect.value];  
u.rate=rate.value;  
u.pitch=pitch.value;  
speechSynthesis.cancel();  
speechSynthesis.speak(u);  
}  
  
function stop(){speechSynthesis.cancel();}  
  
function startRecognition(){  
if(!('webkitSpeechRecognition' in window)){  
alert("مش مدعوم 😢"); return;  
}  
let rec=new webkitSpeechRecognition();  
rec.lang="ar-EG";  
rec.onresult=(e)=>{text.value=e.results[0][0].transcript;}  
rec.start();  
}  
  
/* FAVORITES */  
function saveFav(){  
let t=text.value;  
if(!t)return;  
let fav=JSON.parse(localStorage.getItem("fav")||"[]");  
fav.push(t);  
localStorage.setItem("fav",JSON.stringify(fav));  
loadFav();  
}  
  
function loadFav(){  
let fav=JSON.parse(localStorage.getItem("fav")||"[]");  
favList.innerHTML="";  
fav.forEach(item=>{  
let li=document.createElement("li");  
li.innerText=item;  
li.onclick=()=>text.value=item;  
favList.appendChild(li);  
});  
}  
  
/* CHAT & AI */  
let memory = JSON.parse(localStorage.getItem("aiMemory") || "{}");  
  
function smartReply(msg){  
msg = msg.toLowerCase();  
  
// الاسم بأي طريقة  
if(msg.match(/اسمك|انت مين|إيه اسمك|ايه اسمك/)) return "أنا Joudy AI 🤖💖";  
  
// الساعة  
if(msg.match(/الساعه|الوقت/)){  
let now = new Date();  
return "الساعة دلوقتي " + now.getHours() + ":" + now.getMinutes() + " ⏰";  
}  
  
// اليوم  
if(msg.match(/النهارده|اليوم/)){  
let days = ["الأحد","الاثنين","الثلاثاء","الأربعاء","الخميس","الجمعة","السبت"];  
let now = new Date();  
return "النهارده " + days[now.getDay()] + " 📅";  
}  
  
// العمر  
if(msg.match(/كام سنه|عمرك/)){  
return "أنا AI 🤖 معنديش عمر زي البشر 😄";  
}  
  
// ردود عامة  
if(msg.includes("ازيك")) return "أنا تمام الحمدلله 😎 وأنت؟";  
if(msg.includes("مذاكرة")) return "ذاكري بالفهم وقسمي وقتك 📚💪";  
if(msg.includes("برمجة")) return "البرمجة ممتعة جدًا 💻🔥";  
  
return null;  
}  
  
function sendMessage(){  
let msg=userInput.value.trim();  
if(!msg)return;  
  
addMessage("🧑",msg);  
  
// الرد من الذاكرة  
if(memory[msg]){  
addMessage("🤖",memory[msg]);  
reset();  
return;  
}  
  
// الرد الذكي  
let reply = smartReply(msg);  
if(reply){  
addMessage("🤖",reply);  
reset();  
return;  
}  
  
// لم يعرف الرد → يتعلم  
addMessage("🤖","مش عارف 😅 علمني الرد");  
userInput.placeholder="اكتب الرد...";  
window.lastQuestion=msg;  
  
let btn=document.querySelector("#chat button");  
btn.innerText="تعليم";  
btn.onclick=teachAI;  
}  
  
function teachAI(){  
let ans=userInput.value.trim();  
if(ans.length<2){ alert("قصير ❌"); return; }  
memory[lastQuestion]=ans;  
localStorage.setItem("aiMemory",JSON.stringify(memory));  
addMessage("🤖","اتعلمت 😎💖");  
reset();  
}  
  
function reset(){  
userInput.value="";  
userInput.placeholder="اكتب سؤالك...";  
let btn=document.querySelector("#chat button");  
btn.innerText="إرسال";  
btn.onclick=sendMessage;  
chatBox.scrollTop=chatBox.scrollHeight;  
}  
  
function addMessage(user,msg){  
let d=document.createElement("div");  
d.innerText=user+": "+msg;  
chatBox.appendChild(d);  
}  
</script>  </body>  
</html>
.
