<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>Mini Gacha</title>
<style>
body{background:#0f172a;color:#fff;font-family:sans-serif;text-align:center}
button,input{padding:6px;margin:4px;border-radius:6px;border:none}
#log{height:200px;overflow:auto;background:#000;padding:5px;font-size:12px}
.gold{color:gold} .win{color:#0f0} .salt{color:#777}
</style>
</head>
<body>

<h3>🎰 Gacha</h3>
<div>📦 เหลือ: <span id="box">4200</span></div>
<div>💰 พอยท์: <span id="p">100</span></div>

<input id="n" type="number" placeholder="จำนวนสุ่ม">
<button onclick="roll()">สุ่ม</button>

<div id="log"></div>

<script>
let p=100,box=4200,c=0;
let rewardPos=[100,250,500,730,1450];

function u(){
 document.getElementById("p").innerText=p;
 document.getElementById("box").innerText=box;
}

function log(t,cls){
 let d=document.createElement("div");
 d.className=cls;
 d.innerText=t;
 document.getElementById("log").prepend(d);
}

function roll(){
 let n=parseInt(document.getElementById("n").value);
 if(!n||n<=0)return alert("ใส่จำนวน");
 if(p<n)return alert("พอยท์ไม่พอ");
 if(box<=0)return alert("หมดแล้ว");

 p-=n;

 for(let i=0;i<n;i++){
  if(box<=0)break;
  c++; box--;

  if(rewardPos.includes(c)){
    if(c==1450){
      log("⭐ JACKPOT "+c,"gold");
    }else{
      log("💰 +10 ("+c+")","win");
      p+=10;
    }
  }else{
    log("เกลือ "+c,"salt");
  }
 }

 u();
}

u();
</script>

</body>
</html>
