<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Proposal ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ff7eb3,#ff758c,#ff9a44);
overflow:hidden;
}

.card{
background:rgba(255,255,255,.15);
backdrop-filter:blur(12px);
padding:30px;
border-radius:20px;
text-align:center;
color:#fff;
width:90%;
max-width:420px;
box-shadow:0 0 20px rgba(0,0,0,.2);
}

h1{
font-size:42px;
margin:15px 0;
}

h2{
font-size:34px;
margin-bottom:10px;
}

p{
margin:10px 0;
font-size:18px;
}

button{
padding:12px 28px;
font-size:18px;
border:none;
border-radius:30px;
cursor:pointer;
margin:15px;
}

#yes{
background:#fff;
color:#ff4081;
font-weight:bold;
}

#no{
position:absolute;
background:#4da6ff;
color:#fff;
}

img{
width:220px;
border-radius:20px;
margin-top:20px;
}

#page2{
display:none;
}
</style>
</head>

<body>

<div class="card" id="page1">

<p>From: <b>Shntnu ❤️</b></p>

<h1>Will you forever be mine?</h1>

<h2>Nainuu 🥰</h2>

<p>Babyyyyy, loveeee youuuu sooo muchhh ❤️</p>

<button id="yes">Yes ❤️</button>

<button id="no">No 💙</button>

</div>

<div class="card" id="page2">

<h1>Yay! I knew you'd say YES! 💖</h1>

<p>
You're the most amazing person I know.<br>
I love you endlessly. ❤️<br><br>

Forever Yours,<br>
<b>Shntnu</b>
</p>

<img src="cat.gif">

</div>

<script>

const no=document.getElementById("no");

no.addEventListener("mouseover",()=>{

no.style.left=Math.random()*(window.innerWidth-100)+"px";

no.style.top=Math.random()*(window.innerHeight-60)+"px";

});

document.getElementById("yes").onclick=()=>{

document.getElementById("page1").style.display="none";

document.getElementById("page2").style.display="block";

}

</script>

</body>
</html>
