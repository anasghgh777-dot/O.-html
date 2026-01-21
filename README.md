# O.-html
Web
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OM Platform</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;700;900&display=swap" rel="stylesheet">
<style>
:root{
--gold:#d4af37;
--bg:#050505;
--card:#1a1a1a;
}
*{box-sizing:border-box;font-family:'Cairo',sans-serif}
body{
margin:0;
background:radial-gradient(circle at top,#1f1f1f,#050505 70%);
color:#fff;
}
#google_translate_element{
position:fixed;
top:10px;
right:10px;
z-index:999;
}
.header{
text-align:center;
padding:30px;
}
.logo{
width:70px;height:70px;
background:linear-gradient(135deg,var(--gold),#fbeea7);
border-radius:20px;
display:flex;
align-items:center;
justify-content:center;
font-size:36px;
font-weight:900;
color:#000;
margin:auto;
}
.section{
padding:20px;
max-width:500px;
margin:auto;
}
.card{
background:var(--card);
border-radius:25px;
padding:20px;
margin-bottom:20px;
}
.btn{
background:var(--gold);
border:none;
padding:10px 20px;
border-radius:12px;
font-weight:800;
cursor:pointer;
}
.footer{
position:fixed;
bottom:15px;
left:50%;
transform:translateX(-50%);
background:rgba(20,20,20,0.9);
padding:15px 25px;
border-radius:25px;
display:flex;
gap:25px;
}
.footer span{font-size:20px;color:#aaa}
.footer .active{color:var(--gold)}
</style>
</head>

<body>

<div id="google_translate_element"></div>

<div class="header">
<div class="logo">OM</div>
<p style="color:var(--gold)">Elite Intelligence Platform</p>
</div>

<div class="section">

<div class="card">
<h3>🧠 OM AI Assistant</h3>
<p id="aiText">Hello, I'm OM AI</p>
<button class="btn" onclick="ai('trade')">Trading Analysis</button>
<button class="btn" onclick="ai('study')">Scholarships</button>
</div>

<div class="card">
<h3>💎 Your Invite</h3>
<div id="inviteCode" style="font-size:20px;color:var(--gold)">---</div>
<button class="btn" onclick="copyInvite()">Copy Link</button>
</div>

<div class="card">
<h3>👤 Login (Demo)</h3>
<input placeholder="Email" style="width:100%;padding:10px;border-radius:10px;border:none;margin-bottom:10px">
<button class="btn">Login</button>
</div>

</div>

<div class="footer">
<span>👤</span>
<span>💬</span>
<span class="active">💎</span>
<span>🏠</span>
</div>

<script>
function ai(type){
const t=document.getElementById('aiText');
if(type==='trade') t.innerText='📈 Market stable, gold is strong';
if(type==='study') t.innerText='🎓 Strong scholarship opportunities in Germany and Canada';
}

let code=localStorage.getItem('OM_INV');
if(!code){
code='OM-'+Math.random().toString(36).substring(2,7).toUpperCase();
localStorage.setItem('OM_INV',code);
}
document.getElementById('inviteCode').innerText=code;

function copyInvite(){
navigator.clipboard.writeText(location.origin+'/app.html?invite='+code);
alert('Copied!');
}
</script>

<script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({
    pageLanguage: 'en',
    layout: google.translate.TranslateElement.InlineLayout.SIMPLE
  }, 'google_translate_element');
}
</script>
<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

</body>
</html>
