<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<title>Vista previa del perfil</title>
<style>
  :root{--bg:#0d1117;--card:#0f1620;--line:#252f3a;--txt:#d6dde4;--mut:#8b98a5;
        --moss:#7FB069;--forest:#2F6B4F;--ochre:#E6AA68;--terra:#CA6B4A;--teal:#3A8E8E;--sand:#D9C7A0;--cream:#FFF8EC}
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--txt);font:15px/1.6 -apple-system,"Segoe UI",Helvetica,Arial,sans-serif;padding:28px 12px}
  .frame{max-width:900px;margin:0 auto;border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--bg)}
  .bar{padding:10px 16px;border-bottom:1px solid var(--line);color:var(--mut);font-size:13px;background:#10161d}
  .bar b{color:var(--txt)}
  .readme{padding:0 0 18px}
  .pad{padding:0 28px}
  svg{display:block;width:100%;height:auto}
  .typing{text-align:center;font:600 17px/1.2 "Fira Code",Consolas,monospace;color:var(--moss);height:30px;margin:14px 0 4px}
  .typing i{display:inline-block;width:2px;height:1.1em;background:var(--moss);vertical-align:-3px;margin-left:3px;animation:bl 1s steps(1) infinite}
  @keyframes bl{50%{opacity:0}}
  p{margin:10px 0}
  h2.t{font:600 21px/1.2 "Fira Code",Consolas,monospace;margin:6px 0 8px}
  .row{display:flex;gap:10px;align-items:baseline;margin:3px 0}
  .dot{flex:none;width:11px;height:11px;border-radius:50%;transform:translateY(1px)}
  .chips{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0}
  .chip{padding:5px 12px;border-radius:999px;font-size:13px;font-weight:600;color:#0d1117}
  .links{text-align:center;margin:12px 0 4px}
  .links a{color:var(--sand);text-decoration:none;margin:0 6px}
  .links a:hover{text-decoration:underline}
  b.k{color:var(--cream)}
  .sub{text-align:center;color:var(--mut);font-size:12.5px}
</style>
</head>
<body>
<div class="frame">
  <div class="bar"><b>breismam</b> / README.md</div>
  <div class="readme">

    <!-- BANNER -->
    <svg id="banner" viewBox="0 0 1000 250" role="img" aria-label="La técnica no domina la naturaleza: dialoga con ella"></svg>
    <div class="typing"><span id="tp"></span><i></i></div>

    <div class="pad">
      <p>Trabajo en toda la cadena que lleva una señal del mundo físico hasta una decisión: el electrodo que mide, la electrónica que la acondiciona, el firmware que la procesa, el enlace que la transporta y la app que la muestra.</p>
    </div>

    <svg class="div" viewBox="0 0 1000 34"></svg>

    <div class="pad"><h2 class="t" style="color:var(--ochre)">Mapa mental</h2></div>
    <svg id="mapa" viewBox="0 0 1000 640" role="img" aria-label="Mapa mental de áreas de trabajo"></svg>

    <svg class="div" viewBox="0 0 1000 34"></svg>

    <div class="pad">
      <h2 class="t" style="color:var(--moss)">Investigación</h2>
      <p><b class="k">BioHarvest.</b> Una planta y el suelo forman una celda electroquímica natural que entrega microvatios con impedancia alta. Pruebo electrodos biocompatibles y diseño la electrónica que acumula esa energía y la gasta por ráfagas en un nodo IoT sin baterías (tesis de maestría).</p>
      <p><b class="k">BioSwarm-Sense.</b> Red de sensores capacitivos para metales pesados en ríos amazónicos: nodos autónomos que se reparten la tarea de medir como un enjambre. Presentada en el Ideatón Oxford TIDE Centre - CAF 2026.</p>
      <p><b class="k">Instrumentación y robótica.</b> Espectroscopía de impedancia (EIS) con front-ends y potenciostatos de bajo costo, y marcha tolerante a fallas en robots con patas optimizada con el algoritmo de luciérnagas.</p>
    </div>

    <svg class="div" viewBox="0 0 1000 34"></svg>

    <div class="pad">
      <h2 class="t" style="color:var(--ochre)">Hardware, software e IA</h2>
      <p><b class="k">Hardware e IoT.</b> Placas y etapas de potencia en Altium y KiCad, firmware en C para STM32, ESP32 y Microchip, FPGA con VHDL, comunicaciones industriales y telemetría en la nube, validado en LTspice, NGSpice, Proteus y ANSYS.</p>
      <p><b class="k">Apps y plataformas.</b> Android nativo en Kotlin, web, APIs y sistemas a la medida. Proyectos: ALWAYSOPEN 24/7 · PCEC · LogisticStoreX · MALU · AMM-AGRO · LY Homes · DH Black Car · Ardurobotic.</p>
      <p><b class="k">IA e infraestructura.</b> Chatbots, asistentes y LLM aplicados a productos reales, aprendizaje por refuerzo para control, y soporte IT: redes, servidores y auditoría.</p>
    </div>

    <svg class="div" viewBox="0 0 1000 34"></svg>

    <div class="pad">
      <div class="chips" id="chips"></div>
      <div class="sub">Además: Altium · KiCad · LTspice · NGSpice · Proteus · ANSYS · STM32 · ESP32 · VHDL · Assembly</div>
      <div class="links">
        <a href="#">XiuaElectronics</a>·<a href="#">GitHub</a>·<a href="#">YouTube</a>·<a href="#">Instagram</a>·<a href="#">LinkedIn</a>
      </div>
    </div>
    <svg id="foot" viewBox="0 0 1000 80" style="margin-top:10px"></svg>
  </div>
</div>

<script>
const C={moss:"#7FB069",forest:"#2F6B4F",ochre:"#E6AA68",terra:"#CA6B4A",teal:"#3A8E8E",sand:"#D9C7A0",cream:"#FFF8EC"};
const NS="http://www.w3.org/2000/svg";
const F="font-family=\"'Segoe UI',Helvetica,Arial,sans-serif\"";
const rnd=(()=>{let s=7;return()=>{s=(s*16807)%2147483647;return(s-1)/2147483646}})();

/* ---------- BANNER ---------- */
(function(){
  const w1="M0 0H1000V205C850 245 700 165 520 205C340 245 170 175 0 215Z";
  const w2="M0 0H1000V225C830 170 690 240 510 190C330 150 160 230 0 195Z";
  let s=`<defs>
  <linearGradient id="bg" x1="0" y1="0" x2="1" y2="0.3"><stop offset="0" stop-color="${C.forest}"/><stop offset=".4" stop-color="${C.moss}"/><stop offset=".75" stop-color="${C.ochre}"/><stop offset="1" stop-color="${C.terra}"/></linearGradient>
  <filter id="gl" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="3" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>
  <path fill="url(#bg)" d="${w1}"><animate attributeName="d" dur="9s" repeatCount="indefinite" calcMode="spline" keySplines=".45 0 .55 1;.45 0 .55 1" values="${w1};${w2};${w1}"/></path>
  <path fill="#fff" fill-opacity=".12" d="${w2}"><animate attributeName="d" dur="11s" repeatCount="indefinite" calcMode="spline" keySplines=".45 0 .55 1;.45 0 .55 1" values="${w2};${w1};${w2}"/></path>`;
  // luciérnagas
  for(let i=0;i<16;i++){
    const x=40+rnd()*920,y=20+rnd()*170,dx=(rnd()-.5)*50,dy=(rnd()-.5)*30,d=5+rnd()*5;
    s+=`<circle cx="${x.toFixed(0)}" cy="${y.toFixed(0)}" r="${(1.6+rnd()*1.6).toFixed(1)}" fill="${C.cream}" filter="url(#gl)"><animate attributeName="cx" values="${x};${x+dx};${x}" dur="${d}s" repeatCount="indefinite"/><animate attributeName="cy" values="${y};${y+dy};${y}" dur="${d*1.3}s" repeatCount="indefinite"/><animate attributeName="opacity" values=".15;1;.15" dur="${2+rnd()*3}s" repeatCount="indefinite"/></circle>`;
  }
  // átomo
  const cx=835,cy=100;
  [[0,5.5,"#fff"],[60,7,C.cream],[120,4.5,C.sand]].forEach(([ang,dur,col],i)=>{
    s+=`<g transform="translate(${cx} ${cy}) rotate(${ang})"><path id="ob${i}" d="M-88 0A88 30 0 1 1 88 0A88 30 0 1 1 -88 0" fill="none" stroke="#fff" stroke-opacity=".35"/>
    <circle r="5" fill="${col}" filter="url(#gl)"><animateMotion dur="${dur}s" repeatCount="indefinite"><mpath href="#ob${i}"/></animateMotion></circle></g>`;
  });
  s+=`<circle cx="${cx}" cy="${cy}" r="11" fill="${C.cream}" filter="url(#gl)"><animate attributeName="r" values="10;13;10" dur="3s" repeatCount="indefinite"/></circle>`;
  s+=`<text x="50" y="92" ${F} font-size="35" font-weight="700" fill="${C.cream}">La técnica no domina la naturaleza:</text>
      <text x="50" y="136" ${F} font-size="35" font-weight="700" fill="${C.cream}">dialoga con ella.</text>
      <text x="52" y="172" ${F} font-size="16" fill="${C.cream}" fill-opacity=".9" letter-spacing="1">Investigación  ·  Hardware  ·  IoT  ·  Apps  ·  IA</text>`;
  document.getElementById("banner").innerHTML=s;
})();

/* ---------- DIVISORES ---------- */
document.querySelectorAll("svg.div").forEach((el,k)=>{
  const a="M0 17C125 2 250 32 375 17S625 2 750 17S875 32 1000 17";
  const b="M0 17C125 32 250 2 375 17S625 32 750 17S875 2 1000 17";
  el.innerHTML=`<defs><linearGradient id="dg${k}" x1="0" x2="1"><stop offset="0" stop-color="${C.forest}"/><stop offset=".4" stop-color="${C.moss}"/><stop offset=".75" stop-color="${C.ochre}"/><stop offset="1" stop-color="${C.terra}"/></linearGradient></defs>
  <path id="dp${k}" d="${a}" fill="none" stroke="url(#dg${k})" stroke-width="3.5" stroke-linecap="round"><animate attributeName="d" values="${a};${b};${a}" dur="8s" repeatCount="indefinite" calcMode="spline" keySplines=".45 0 .55 1;.45 0 .55 1"/></path>
  <circle r="4" fill="${C.cream}"><animateMotion dur="${5+k}s" repeatCount="indefinite" path="${a}"/></circle>`;
});

/* ---------- PIE ---------- */
(function(){
  const a="M0 40C150 10 300 70 500 40S850 10 1000 40V80H0Z",b="M0 40C150 70 300 10 500 40S850 70 1000 40V80H0Z";
  document.getElementById("foot").innerHTML=`<defs><linearGradient id="fg" x1="0" x2="1"><stop offset="0" stop-color="${C.forest}"/><stop offset=".4" stop-color="${C.moss}"/><stop offset=".75" stop-color="${C.ochre}"/><stop offset="1" stop-color="${C.terra}"/></linearGradient></defs>
  <path fill="url(#fg)" d="${a}"><animate attributeName="d" values="${a};${b};${a}" dur="9s" repeatCount="indefinite" calcMode="spline" keySplines=".45 0 .55 1;.45 0 .55 1"/></path>`;
})();

/* ---------- MAPA MENTAL ---------- */
(function(){
  const cx=500,cy=320,W=250,H=108,ys=[120,320,520];
  const L=[["Energía",C.moss,["BioHarvest","Cosecha en plantas","Ultrabajo consumo"]],
           ["Sensores",C.teal,["BioSwarm-Sense","Metales pesados","Enjambre descentralizado"]],
           ["Instrumentación",C.sand,["EIS","Potenciostatos","Adquisición de datos"]]];
  const R=[["Hardware e IoT",C.ochre,["Altium · KiCad · STM32","ESP32 · FPGA · LoRa · 4G","RS485 · CAN"]],
           ["Software e IA",C.terra,["Android · Kotlin","Plataformas web","LLM y asistentes"]],
           ["Robótica",C.forest,["Firefly Algorithm","Marcha tolerante a fallas","Control"]]];
  const leaf=(x,y)=>{const x0=x-W/2,y0=y-H/2;return `M${x0} ${y}C${x0+W*.16} ${y0-H*.08},${x0+W*.84} ${y0-H*.08},${x0+W} ${y}C${x0+W*.84} ${y0+H*1.08},${x0+W*.16} ${y0+H*1.08},${x0} ${y}Z`};
  let s=`<defs>
   <radialGradient id="cg" cx=".35" cy=".3" r=".9"><stop offset="0" stop-color="${C.sand}"/><stop offset=".5" stop-color="${C.moss}"/><stop offset="1" stop-color="${C.forest}"/></radialGradient>
   <filter id="g2" x="-60%" y="-60%" width="220%" height="220%"><feGaussianBlur stdDeviation="3.2" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
   <filter id="g3"><feGaussianBlur stdDeviation="10"/></filter></defs>`;
  // fireflies de fondo
  for(let i=0;i<18;i++){const x=rnd()*1000,y=rnd()*640,d=6+rnd()*6;
    s+=`<circle cx="${x.toFixed(0)}" cy="${y.toFixed(0)}" r="1.8" fill="${C.sand}"><animate attributeName="opacity" values=".1;.9;.1" dur="${2+rnd()*4}s" repeatCount="indefinite"/><animate attributeName="cy" values="${y};${y-18};${y}" dur="${d}s" repeatCount="indefinite"/></circle>`}
  // órbitas traseras
  const orbs=[[0.35,5.2,C.cream],[0.35+Math.PI/3,6.4,C.ochre],[0.35+2*Math.PI/3,7.6,C.sand]];
  orbs.forEach(([a,d,col],i)=>{
    s+=`<g transform="translate(${cx} ${cy}) rotate(${(a*180/Math.PI).toFixed(1)})"><path id="o${i}" d="M-150 0A150 52 0 1 1 150 0A150 52 0 1 1 -150 0" fill="none" stroke="${C.sand}" stroke-opacity=".4"/></g>`});
  // ramas
  const br=[];
  L.forEach((n,k)=>{const y=ys[k],tip=[175+W/2,y];
    br.push([k==1?`M430 ${cy}C370 ${cy-45},${tip[0]+100} ${y+45},${tip[0]} ${y}`:`M430 ${cy}C360 ${cy+(y-cy)*.15},${tip[0]+110} ${y},${tip[0]} ${y}`,n[1]])});
  R.forEach((n,k)=>{const y=ys[k],tip=[825-W/2,y];
    br.push([k==1?`M570 ${cy}C630 ${cy+45},${tip[0]-100} ${y-45},${tip[0]} ${y}`:`M570 ${cy}C640 ${cy+(y-cy)*.15},${tip[0]-110} ${y},${tip[0]} ${y}`,n[1]])});
  br.forEach(([d,c],i)=>{
    s+=`<path d="${d}" fill="none" stroke="${c}" stroke-opacity=".5" stroke-width="12" stroke-linecap="round" filter="url(#g3)"/>
        <path id="b${i}" d="${d}" fill="none" stroke="${c}" stroke-width="4.5" stroke-linecap="round"/>`;
    for(let k=0;k<3;k++) s+=`<circle r="4.2" fill="#fff" filter="url(#g2)"><animateMotion dur="${3.2+i*.25}s" begin="${-k*(3.2+i*.25)/3}s" repeatCount="indefinite"><mpath href="#b${i}"/></animateMotion></circle>`;
  });
  // hojas
  const drawLeaf=(x,y,[t,c,sub])=>{const tc=(c===C.forest)?C.cream:"#10170f";
    s+=`<path d="${leaf(x,y)}" fill="${c}" stroke="#fff" stroke-opacity=".5"/>
        <text x="${x}" y="${y-H/2+27}" text-anchor="middle" ${F} font-size="16.5" font-weight="700" fill="${tc}">${t}</text>`;
    sub.forEach((l,j)=>s+=`<text x="${x}" y="${y-H/2+52+j*18}" text-anchor="middle" ${F} font-size="12.3" fill="${tc}" fill-opacity=".9">${l}</text>`);
  };
  L.forEach((n,k)=>drawLeaf(175,ys[k],n)); R.forEach((n,k)=>drawLeaf(825,ys[k],n));
  // blob central
  const b1="M500 236C562 234 600 278 596 328C592 380 548 412 498 410C444 408 404 366 406 322C408 272 446 238 500 236Z";
  const b2="M500 242C556 246 598 286 594 332C590 378 540 406 496 404C448 402 410 362 412 318C414 276 452 232 500 242Z";
  s+=`<circle cx="${cx}" cy="${cy}" r="92" fill="${C.moss}" opacity=".35" filter="url(#g3)"><animate attributeName="r" values="86;100;86" dur="4s" repeatCount="indefinite"/></circle>
      <path fill="url(#cg)" d="${b1}"><animate attributeName="d" values="${b1};${b2};${b1}" dur="7s" repeatCount="indefinite" calcMode="spline" keySplines=".45 0 .55 1;.45 0 .55 1"/></path>
      <text x="500" y="312" text-anchor="middle" ${F} font-size="24" font-weight="700" fill="#10170f">Técnica</text>
      <text x="500" y="335" text-anchor="middle" ${F} font-size="13.5" font-style="italic" fill="#10170f" fill-opacity=".8">dialoga con</text>
      <text x="500" y="362" text-anchor="middle" ${F} font-size="24" font-weight="700" fill="#10170f">Naturaleza</text>`;
  // electrones delanteros (sobre el blob)
  orbs.forEach(([a,d,col],i)=>{
    s+=`<g transform="translate(${cx} ${cy}) rotate(${(a*180/Math.PI).toFixed(1)})">`;
    for(let k=0;k<2;k++) s+=`<circle r="5.2" fill="${col}" filter="url(#g2)"><animateMotion dur="${d}s" begin="${-k*d/2}s" repeatCount="indefinite"><mpath href="#o${i}"/></animateMotion></circle>`;
    s+=`</g>`;
  });
  document.getElementById("mapa").innerHTML=s;
})();

/* ---------- ÍCONOS DE TECNOLOGÍAS (sin recursos externos) ---------- */
(function(){
  const t=[["C",C.sand],["C++",C.teal],["C#",C.terra],["Python",C.moss],["Kotlin",C.ochre],["Android",C.moss],["JavaScript",C.ochre],["HTML",C.terra],["CSS",C.teal],["Git",C.terra],["Linux",C.sand],["Raspberry Pi",C.terra],["Arduino",C.teal],["MATLAB",C.ochre],["LaTeX",C.moss]];
  document.getElementById("chips").innerHTML=t.map(([n,c])=>`<span class="chip" style="background:${c}">${n}</span>`).join("");
})();

/* ---------- TEXTO QUE SE ESCRIBE ---------- */
(function(){
  const L=["Energía que sale de las plantas","Potenciostatos y espectroscopía de impedancia","Redes de sensores como un enjambre","Placas en Altium, firmware en C, enlaces LoRa y 4G","Robots que se reconfiguran cuando una pata falla","Apps Android, plataformas web y asistentes con IA"];
  const el=document.getElementById("tp");let i=0,j=0,del=false;
  (function tick(){
    const t=L[i];
    if(!del){el.textContent=t.slice(0,++j);if(j===t.length){del=true;return setTimeout(tick,1400)}}
    else{el.textContent=t.slice(0,--j);if(j===0){del=false;i=(i+1)%L.length}}
    setTimeout(tick,del?22:48);
  })();
})();
</script>
</body>
</html>
