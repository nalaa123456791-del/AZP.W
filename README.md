<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>AZP.W</title>
<style>
@import url(https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;800&display=swap);
:root{--bg:#171c45;--panel:#262e68;--ink:#eef1ff;--edge:#080b24;--a:#ffc53d;--b:#4fe0d0}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px Outfit,system-ui,sans-serif}
body.light{--bg:#dfe4ff;--panel:#fff;--ink:#171c45;--edge:#8d98d6}
header{display:flex;gap:8px;flex-wrap:wrap;align-items:center;padding:12px}
h1{margin:0 auto 0 0;font-size:34px;font-weight:800;text-shadow:1px 1px var(--a),2px 2px var(--a),3px 3px #b98612,4px 4px #b98612,7px 9px 8px #0007}
button,.btn{font:600 14px Outfit,system-ui;background:var(--a);color:#171c45;border:0;border-radius:10px;padding:8px 13px;box-shadow:0 5px 0 #a87608,0 9px 12px #0005;cursor:pointer;margin-bottom:5px}
button:active{transform:translateY(4px);box-shadow:0 1px 0 #a87608}
input,textarea,select{font:inherit;width:100%;padding:7px;border-radius:8px;border:2px solid var(--edge);background:var(--bg);color:var(--ink)}
#grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:28px;padding:20px;perspective:900px}
.card{background:var(--panel);border-radius:16px;padding:16px;box-shadow:8px 10px 0 var(--edge);transition:transform .15s}
.card h3{margin:0 0 12px;overflow-wrap:anywhere}
#editor{display:none;grid-template-columns:150px minmax(0,1fr) 220px;gap:14px;padding:0 12px}
aside{background:var(--panel);border-radius:14px;padding:10px;box-shadow:5px 7px 0 var(--edge);align-self:start}
aside button{width:100%}label{display:block;margin:6px 0 2px}
#wrap{overflow:auto;perspective:1400px;padding:10px}
#cv{position:relative;width:800px;height:600px;margin:auto;box-shadow:12px 16px 0 var(--edge);transition:transform .4s}
#cv.tilt{transform:rotateX(18deg) rotateZ(-3deg)}
#cv>div{position:absolute;cursor:move;touch-action:none}#cv>.sel{outline:2px solid #8b3dff}.grip{position:absolute;right:-8px;bottom:-8px;width:16px;height:16px;border-radius:50%;background:#fff;border:2px solid #8b3dff;cursor:nwse-resize;touch-action:none}#cv>u,#cr>u{position:absolute;background:#8b3dff33;border:1px solid #8b3dff;pointer-events:none}
dialog{width:min(900px,96vw);background:var(--panel);color:var(--ink);border:0;border-radius:14px}
iframe{width:100%;height:65vh;background:#fff;border:0}
@media(max-width:760px){#editor{grid-template-columns:minmax(0,1fr)}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
#editor{grid-template-columns:170px minmax(0,1fr)}#props{grid-column:1/-1;order:-1;display:flex;flex-wrap:wrap;gap:8px;align-items:end;max-height:200px;overflow:auto}#props>input,#props>select{width:130px}#props>label{margin:0 -4px 0 0;align-self:center}aside#props>button{width:auto}summary{cursor:pointer;font-weight:800;font-size:17px;padding:10px 0}@media(max-width:760px){#editor{grid-template-columns:minmax(0,1fr)}}
#mn{position:fixed;z-index:20;width:210px;max-height:90vh;overflow:auto;background:var(--panel);padding:8px;border-radius:12px;box-shadow:6px 8px 0 #0008}#mn[hidden]{display:none}#mn button{width:100%}
.grip.rot{right:auto;bottom:auto;left:calc(50% - 12px);top:-32px;width:24px;height:24px;color:#8b3dff;font:700 16px/20px system-ui;text-align:center;cursor:grab}
#chat{position:fixed;left:8px;bottom:8px;z-index:15;width:min(320px,94vw);background:var(--panel);padding:10px;border-radius:14px;box-shadow:6px 8px 0 #0008}#chat[hidden]{display:none}#log{max-height:40vh;overflow:auto;overflow-wrap:anywhere}
.tag{position:absolute;left:0;top:-22px;background:#8b3dff;color:#fff;font:700 12px/20px system-ui;padding:0 8px;border-radius:5px;white-space:nowrap;pointer-events:none;text-shadow:none}
</style></head><body>
<header><h1 id="ttl">AZP.W</h1><span id="bar"></span><button id="theme">Theme</button></header>
<div id="adslot" style="padding:0 12px"></div>
<main id="dash"><div style="padding:0 20px"><input id="q" placeholder="Search websites"></div><div id="grid"></div></main>
<main id="editor"><aside id="lib"></aside><div id="wrap"><div id="cv"></div></div><aside id="props"></aside></main>
<dialog id="dlg"><div id="dbody"></div><button onclick="dlg.close()">Close</button></dialog>
<main id="visual" style="display:none;padding:0 12px"><aside id="vp" style="display:flex;flex-wrap:wrap;gap:8px;align-items:end;max-height:220px;overflow:auto;margin-bottom:12px"></aside><iframe id="vf" sandbox="allow-same-origin" style="height:70vh"></iframe></main>
<div id="chat" hidden><b>AI chat</b><div id="log"></div><input id="ck" type="password" placeholder="Claude API key" autocomplete="off"><textarea id="cm" rows="3" placeholder="Website mein kya badalna hai?"></textarea><button id="send">Send</button> <button id="cc">Close</button></div>
<div id="adbottom" style="padding:12px"></div>
<input type="file" id="file" accept=".html,.htm" hidden>
<script>
const $=id=>document.getElementById(id),KEY='azpw';
let db=[],cur=null,sel=null,hist=[],redo=[];
try{db=JSON.parse(localStorage.getItem(KEY))||[]}catch(e){}
const esc=s=>String(s).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
let idb=null,warned=false;
const openStore=()=>new Promise(ok=>{try{const q=indexedDB.open('azpw',1);q.onupgradeneeded=()=>q.result.createObjectStore('s');q.onsuccess=()=>ok(q.result);q.onerror=()=>ok(null)}catch(e){ok(null)}});
function fail(){if(!warned){warned=true;alert('Saving failed in this browser. Use Download to keep a copy.')}}
function save(){try{if(idb){const t=idb.transaction('s','readwrite');t.objectStore('s').put(db,'db');t.onabort=fail}else localStorage.setItem(KEY,JSON.stringify(db))}catch(e){fail()}}
const last=v=>{try{if(v===undefined)return localStorage.getItem('azpw-last');localStorage.setItem('azpw-last',v)}catch(e){}};
async function start(){idb=await openStore();if(idb){const v=await new Promise(ok=>{const q=idb.transaction('s').objectStore('s').get('db');q.onsuccess=()=>ok(q.result);q.onerror=()=>ok()});if(v)db=v;else if(db.length)save();navigator.storage?.persist?.()}
 const p=db.find(x=>String(x.id)===last());dash();if(p)open_(p)}
function btn(t,f,p){const b=document.createElement('button');b.textContent=t;b.onclick=f;p.append(b,' ');return b}
function snap(){hist.push(JSON.stringify(cur));if(hist.length>50)hist.shift();redo=[]}
function step(from,to){if(!from.length)return;to.push(JSON.stringify(cur));Object.assign(cur,JSON.parse(from.pop()));sel=null;save();draw()}

const PAL='#e63946 #f3722c #f8961e #f9c74f #90be6d #43aa8b #4d908e #277da1 #3a86ff #5f0f9f #8338ec #ff006e #6d4c41 #111827 #64748b #ffffff'.split(' ');
const DS={'3D press':c=>`background:${c};border-radius:12px;box-shadow:0 9px 0 #0006`,Outline:c=>`background:transparent;border:4px solid ${c};border-radius:8px;color:${c}`,Pill:c=>`background:${c};border-radius:999px`,Glass:c=>`background:${c}44;border:1px solid #fff9;border-radius:18px;backdrop-filter:blur(8px)`,Neon:c=>`background:#0b0f2e;color:${c};border:2px solid ${c};box-shadow:0 0 22px ${c};text-shadow:0 0 8px ${c}`,Gradient:c=>`background:linear-gradient(135deg,${c},#171c45);color:#fff;border-radius:14px`,Stacked:c=>`background:${c};box-shadow:8px 8px 0 #0004,16px 16px 0 ${c}66`,Underline:c=>`background:transparent;border-bottom:7px solid ${c}`,Soft:c=>`background:${c}33;border-radius:20px;box-shadow:0 12px 28px #0003`,Ticket:c=>`background:${c};border:3px dashed #fff;border-radius:6px`,'3D text':c=>`background:transparent;text-shadow:1px 1px ${c},2px 2px ${c},3px 3px ${c},4px 4px ${c},6px 7px 6px #0006`};
const FONTS=['system-ui','Arial','Verdana','Tahoma','Trebuchet MS','Georgia','Times New Roman','Courier New','Impact','Comic Sans MS','cursive','fantasy'];
const SH={square:'none',circle:'circle(50%)',oval:'ellipse(50% 40%)',triangle:'polygon(50% 0,100% 100%,0 100%)',diamond:'polygon(50% 0,100% 50%,50% 100%,0 50%)',pentagon:'polygon(50% 0,100% 38%,82% 100%,18% 100%,0 38%)',hexagon:'polygon(25% 0,75% 0,100% 50%,75% 100%,25% 100%,0 50%)',star:'polygon(50% 0,61% 35%,98% 35%,68% 57%,79% 91%,50% 70%,21% 91%,32% 57%,2% 35%,39% 35%)',arrow:'polygon(0 30%,60% 30%,60% 0,100% 50%,60% 100%,60% 70%,0 70%)',cross:'polygon(35% 0,65% 0,65% 35%,100% 35%,100% 65%,65% 65%,65% 100%,35% 100%,35% 65%,0 65%,0 35%,35% 35%)',chevron:'polygon(0 0,70% 0,100% 50%,70% 100%,0 100%,30% 50%)',message:'polygon(0 0,100% 0,100% 75%,40% 75%,20% 100%,22% 75%,0 75%)'};
const FIL={'':'',grayscale:'grayscale(1)',sepia:'sepia(1)',bright:'brightness(1.35)',dark:'brightness(.65)',contrast:'contrast(1.6)',blur:'blur(3px)',vivid:'saturate(2)',invert:'invert(1)',warm:'sepia(.4) saturate(1.5)',cool:'hue-rotate(30deg)',shadow:'drop-shadow(10px 12px 6px #0008)'};
function extra(e){return (e.flat?';box-shadow:none;border-radius:0':'')+(e.mix&&!e.img&&!['shape','cube'].includes(e.t)?`;background:${e.mix}`:'')+(e.rad?`;border-radius:${+e.rad}px`:'')+(e.bd?`;border:${+e.bd}px solid ${e.c}`:'')+(e.sd?`;box-shadow:${+e.sd}px ${+e.sd}px ${+e.sd}px #0007`:'')+(e.fx||e.sc?`;scale:${(e.fx?-1:1)*(e.sc||1)} ${e.sc||1}`:'')+`;font-family:'${e.f||'system-ui'}';font-weight:${e.fw||400};font-style:${e.it||'normal'};text-align:${e.al||'left'};opacity:${(e.op??100)/100};rotate:${+e.rz||0}deg;filter:${FIL[e.fl]||'none'};letter-spacing:${+e.ls||0}px`+(e.ds&&DS[e.ds]?';'+DS[e.ds](PAL[e.pc||0]):'')+(e.img&&!['shape','cube','image','box'].includes(e.t)?`;background:${url(e.img)}`:'')}
const frames=e=>e.kf.map((k,i)=>`${i*100/(e.kf.length-1)}%{left:${+k.x}px;top:${+k.y}px;rotate:${+k.rz}deg;scale:${+k.sc};opacity:${+k.op/100}}`).join('');
const kname=e=>'k'+[...frames(e)].reduce((a,c)=>(a*31+c.charCodeAt(0))>>>0,7);
const kcss=els=>els.filter(e=>e.kf?.length>1).map(e=>`@keyframes ${kname(e)}{${frames(e)}}`).join('');
function css(e,an){return (an&&e.kf?.length>1?`animation:${kname(e)} ${+e.kt||4}s ease-in-out infinite;`:'')+(an&&e.an&&!(e.kf?.length>1)?`animation:${e.an} .9s ease ${+e.dl||0}s both;`:'')+`left:${+e.x}px;top:${+e.y}px;width:${+e.w}px;height:${+e.h}px;color:${e.c};font-size:${+e.s}px;transform:perspective(600px) rotateY(${+e.r}deg)`+(['button','box'].includes(e.t)?`;background:${e.bg};border-radius:12px;box-shadow:7px 8px 0 #0004;padding:10px`:'')+extra(e)}
const url=u=>`url('${String(u).replace(/['"()\\\s]/g,c=>'%'+c.charCodeAt(0).toString(16))}') center/cover`;
const pos=e=>`object-position:${e.px??50}% ${e.py??50}%;transform-origin:${e.px??50}% ${e.py??50}%;scale:${+e.pz||1};rotate:${+e.pr||0}deg`;
const ph=(e,clip)=>`<div style="position:absolute;inset:0;overflow:hidden;border-radius:inherit;clip-path:${clip||'none'}"><img src="${esc(e.img||e.v)}" alt="" draggable="false" style="width:100%;height:100%;object-fit:cover;${pos(e)}"></div>`;
function inner(e){let h=base(e);
 if(e.img&&['box','shape'].includes(e.t))h+=ph(e,SH[e.sh]);
 if(e.vd&&e.t!=='cube')h+=`<video src="${esc(e.vd)}" autoplay muted loop playsinline style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;clip-path:${SH[e.sh]||'none'};border-radius:inherit"></video>`;
 if(e.tx&&e.t!=='cube')h+=`<div style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;text-align:center">${esc(e.tx)}</div>`;
 return e.loop?`<div style="width:100%;height:100%;border-radius:inherit;transform-style:preserve-3d;animation:L-${e.loop} 5s linear infinite">${h}</div>`:h}
function base(e){
 if(e.t==='image'){const k=e.k;return `<div style="width:100%;height:100%;overflow:hidden;position:relative;${e.cut?'':'box-shadow:10px 10px 0 #0003'}"><img src="${esc(e.v)}" alt="" draggable="false" style="position:absolute;max-width:none;${k?`width:${100/k.w}%;height:${100/k.h}%;left:${-k.x/k.w*100}%;top:${-k.y/k.h*100}%`:'width:100%;height:100%;object-fit:cover;'+pos(e)}"></div>`}
 if(e.t==='shape')return `<div style="width:100%;height:100%;background:${e.img?'none':e.bg};clip-path:${SH[e.sh]||'none'}"></div>`;
 if(e.t==='cube'){const h=e.w/2;return `<div class="cube" style="width:${+e.w}px;height:${+e.w}px${e.sp==='0'?';animation:none;transform:rotateX(-20deg) rotateY(30deg)':''}">`+['0','90','180','270'].map(a=>`<i style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;overflow:hidden;background:${esc(e.img?'none':e.bg)};border:2px solid #fff;transform:rotateY(${a}deg) translateZ(${h}px)">${e.img?ph(e):''}${e.vd?`<video src="${esc(e.vd)}" autoplay muted loop playsinline style="position:absolute;width:100%;height:100%;object-fit:cover"></video>`:''}<span style="position:relative">${esc(e.tx||'')}</span></i>`).join('')+'</div>'}
 return esc(e.v)}
const FX={fade:'opacity:0',rise:'opacity:0;translate:0 80px',slide:'opacity:0;translate:-120px 0',zoom:'opacity:0;scale:.3',flip:'opacity:0;rotate:y 90deg',spin:'opacity:0;rotate:-180deg;scale:.4'};
const CUBE='@keyframes L-flipx{to{transform:perspective(700px) rotateX(360deg)}}@keyframes L-swing{0%,100%{transform:perspective(700px) rotateY(-35deg)}50%{transform:perspective(700px) rotateY(35deg)}}@keyframes L-tumble{to{transform:perspective(700px) rotate3d(1,1,1,360deg)}}@keyframes L-depth{50%{transform:perspective(700px) translateZ(180px)}}@keyframes L-wobble{25%{transform:perspective(700px) rotateX(25deg) rotateY(-25deg)}75%{transform:perspective(700px) rotateX(-25deg) rotateY(25deg)}}'+'@keyframes L-spin{to{transform:rotate(360deg)}}@keyframes L-flip{to{transform:rotateY(360deg)}}@keyframes L-float{50%{transform:translateY(-20px)}}@keyframes L-pulse{50%{transform:scale(1.1)}}'+Object.entries(FX).map(([n,v])=>`@keyframes ${n}{from{${v}}}`).join('')+'.cube{position:relative;transform-style:preserve-3d;animation:spin 8s linear infinite}@keyframes spin{from{transform:rotateX(-20deg) rotateY(0)}to{transform:rotateX(-20deg) rotateY(360deg)}}@media(prefers-reduced-motion:reduce){.cube{animation:none}}';
document.head.insertAdjacentHTML('beforeend','<style>'+CUBE+'</style>');
function html(p,noAd){const ad=noAd?'':siteAds();if(p.raw!=null)return ad&&!p.raw.includes('id="azp-ads"')?p.raw.replace(/<\/body>|$/i,m=>ad+m):p.raw;const pages=(p.pages||[null]).map((g,i)=>i===(p.pg||0)?p:g);
 const nav=pages.length>1?'<nav style="text-align:center;padding:8px">'+pages.map((g,i)=>`<button onclick="go(${i})">Page ${i+1}</button> `).join('')+'</nav>':'';
 return `<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>${esc(p.name)}</title><style>body{margin:0;font-family:system-ui}main{position:relative;width:800px;margin:auto;overflow:hidden}main>div{position:absolute}${CUBE}${kcss(pages.flatMap(g=>g.els))}${p.css}</style></head><body>${nav}${pages.map((g,n)=>`<main ${n?'hidden':''} style="height:${+g.h||600}px;background:${esc(g.bg)}">${g.els.map(e=>`<div ${e.href?`data-u="${esc(e.href)}" onclick="location.href=this.dataset.u"`:e.go?`onclick="go(${e.go-1})"`:''} style="${esc(css(e,1))}">${inner(e)}</div>`).join('')}</main>`).join('')}${ad}<script>function fit(){document.querySelectorAll('main').forEach(function(x){x.style.zoom=Math.min(1,document.documentElement.clientWidth/800)})}addEventListener('resize',fit);fit();function go(n){var m=document.querySelectorAll('main');if(m[n])m.forEach(function(x,i){x.hidden=i!==n})}<\/script></body></html>`}

function dash(){cur=null;$('chat').hidden=true;$('dash').style.display='block';$('editor').style.display='none';$('visual').style.display='none';$('bar').innerHTML='';
 common($('bar'));list()}
const AD_CODE=``; // Optional extra ad code: use the Ads button to add or replace it
const adCode=()=>{try{return localStorage.getItem('azpw-ad')||AD_CODE}catch(e){return AD_CODE}};
const js=(src,x='')=>`<script ${x} data-cfasync="false" src="${src}"><\/script>`;
const banner=(key,w,h)=>`<script>atOptions={'key':'${key}','format':'iframe','height':${h},'width':${w},'params':{}};<\/script>`+js('https://bauval.org/22/'+key);
const B250=banner('5d9335dacc0842f3443e035808cc6142',300,250);
const B50=banner('70099f985104c7f8df3ed5299dd47189',320,50);
const NATIVE=js('https://bauval.org/21/3f540138272c92d5756014a2f7f18966','async fetchpriority="high"')+'<div id="container-3f540138272c92d5756014a2f7f18966"></div>';
const POP_LINK='<a href="https://araplhn.org/4/797b4c11bb204a11bcfd30898a373375" target="_blank" rel="noopener sponsored">Sponsored link</a>';
const EXTRA_ADS=js('https://bauval.org/14/8715ce02ae73f3192bd6d471a45e1086')+js('https://abscloud.org/1/7c076aee528d793a000f0b53794ed0df');
function frame(box,code,w,h,safe){const f=document.createElement('iframe');if(safe)f.sandbox='allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox';f.style.cssText=`width:${w}px;max-width:100%;height:${h}px;background:transparent;border:0;display:block;margin:8px auto`;f.scrolling='no';f.srcdoc='<!doctype html><html><head><meta name="viewport" content="width=device-width,initial-scale=1"></head><body style="margin:0;text-align:center">'+code+'</body></html>';box.append(f)}
function showAd(){const top=$('adslot'),low=$('adbottom');top.innerHTML=low.innerHTML='';
 frame(top,B50,320,58,1);
 frame(low,B250,300,258,1);
 frame(low,NATIVE,728,270,1);
 low.insertAdjacentHTML('beforeend','<p style="text-align:center;margin:8px">'+POP_LINK+'</p>');
 frame(low,EXTRA_ADS,320,110,1);
 if(adCode())frame(low,adCode(),728,140,1);
}
function siteAds(){return `<div id="azp-ads" style="width:100%;text-align:center;clear:both;padding:8px 0">
 <iframe sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" scrolling="no" style="width:320px;max-width:100%;height:58px;border:0;display:block;margin:8px auto" srcdoc="${esc('<body style=&quot;margin:0;text-align:center&quot;>'+B50+'</body>')}"></iframe>
 <iframe sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" scrolling="no" style="width:300px;max-width:100%;height:258px;border:0;display:block;margin:8px auto" srcdoc="${esc('<body style=&quot;margin:0;text-align:center&quot;>'+B250+'</body>')}"></iframe>
 <iframe sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" scrolling="no" style="width:100%;max-width:728px;height:270px;border:0;display:block;margin:8px auto" srcdoc="${esc('<body style=&quot;margin:0;text-align:center&quot;>'+NATIVE+'</body>')}"></iframe>
 <p>${POP_LINK}</p>
 <iframe sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" scrolling="no" style="width:320px;max-width:100%;height:110px;border:0;display:block;margin:8px auto" srcdoc="${esc('<body style=&quot;margin:0;text-align:center&quot;>'+EXTRA_ADS+'</body>')}"></iframe>
 ${adCode()?`<iframe sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox" style="width:100%;max-width:728px;height:140px;border:0;display:block;margin:8px auto" srcdoc="${esc('<body style=&quot;margin:0;text-align:center&quot;>'+adCode()+'</body>')}"></iframe>`:''}
 </div>`}
function common(b){
 btn('New website',()=>{const n=prompt('Website name','My website');if(n){db.unshift({id:Date.now(),name:n,bg:'#ffffff',css:'',els:[]});save();open_(db[0])}},b);
 btn('? AI create',aiDialog,b);btn('Import HTML',()=>$('file').click(),b);
 btn('?? Ads',()=>{$('dbody').innerHTML='<p>Apna extra ad code paste karein. Save karne ke baad ye AZP.W dashboard, editor aur exported website pages ke ads ke saath dikhaya jayega.</p><textarea id="adc" rows="8"></textarea><button id="ads">Save ad</button>';$('adc').value=adCode();$('ads').onclick=()=>{try{localStorage.setItem('azpw-ad',$('adc').value.trim())}catch(e){alert('Ad save nahi hua.')}dlg.close();showAd()};$('dlg').showModal()},b);
 btn('Backup',()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(db)],{type:'application/json'}));a.download='azpw-backup.json';a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)},b);
 btn('Restore',()=>{const i=document.createElement('input');i.type='file';i.accept='.json';i.onchange=async()=>{try{const d=JSON.parse(await i.files[0].text(),(k,v)=>typeof v==='string'&&!['v','tx','raw','css','t','name'].includes(k)?v.replace(/[<>"]/g,''):v);
  if(!Array.isArray(d)||!d.every(p=>p&&typeof p.name==='string'&&Array.isArray(p.els)))throw 0;d.forEach((p,n)=>p.id=Date.now()+n);db.unshift(...d);save();last('');dash()}catch(e){alert('Ye backup file sahi nahi hai.')}};i.click()},b)}
function list(){const g=$('grid');g.innerHTML='';
 const items=db.filter(p=>p.name.toLowerCase().includes($('q').value.toLowerCase()));
 if(!items.length)g.textContent='No websites here. Press "New website" to start one.';
 items.forEach(p=>{const c=document.createElement('div');c.className='card';c.innerHTML=`<h3>${esc(p.name)}</h3>`;
  btn('Open',()=>open_(p),c);btn('Rename',()=>{const n=prompt('New name',p.name);if(n){p.name=n;save();list()}},c);
  btn('Copy',()=>{db.unshift({...structuredClone(p),id:Date.now(),name:p.name+' copy'});save();list()},c);
  btn('Delete',()=>{if(confirm('Delete '+p.name+'?')){db=db.filter(x=>x!==p);save();list()}},c);
  c.onpointermove=e=>{const r=c.getBoundingClientRect();c.style.transform=`rotateY(${(e.clientX-r.left-r.width/2)/14}deg) rotateX(${-(e.clientY-r.top-r.height/2)/10}deg)`};
  c.onpointerleave=()=>c.style.transform='';g.append(c)})}

function open_(p){if(cur!==p)$('chat').hidden=true;cur=p;last(p.id);p.pages||=[null];p.pg||=0;p.h||=600;sel=null;hist=[];redo=[];$('visual').style.display=p.raw!=null?'block':'none';if(p.raw!=null){$('dash').style.display='none';$('editor').style.display='none';$('bar').innerHTML='';tools();vdraw();return}
 $('dash').style.display='none';$('editor').style.display='grid';$('bar').innerHTML='';tools();draw()}
function tools(){const b=$('bar');common(b);btn('Dashboard',()=>{last('');dash()},b);if(cur.raw!=null)btn('?? Chat',toggleChat,b);
 btn('Undo',()=>step(hist,redo),b);btn('Redo',()=>step(redo,hist),b);if(cur.raw==null){btn('3D view',()=>$('cv').classList.toggle('tilt'),b)}
 btn('Code',code,b);
 btn('Preview',()=>{$('dbody').innerHTML='<p><button id="m">Mobile</button> <button id="d">Desktop</button></p><iframe sandbox="allow-scripts"></iframe>';const f=$('dbody').querySelector('iframe');f.srcdoc=html(cur,1);$('m').onclick=()=>f.style.width='390px';$('d').onclick=()=>f.style.width='100%';$('dlg').showModal()},b);
 btn('Download',()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([html(cur)],{type:'text/html'}));a.download='index.html';a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)},b)}
function code(){const raw=cur.raw!=null;$('dbody').innerHTML=`<p>${raw?'HTML source':'Custom CSS'}</p><textarea rows="18" spellcheck="false"></textarea><button id="ok">Save code</button>`;
 const t=$('dbody').querySelector('textarea');t.value=raw?cur.raw:cur.css;$('ok').onclick=()=>{snap();cur[raw?'raw':'css']=t.value;save();$('dlg').close();draw()};$('dlg').showModal()}

['heading','text','button','image','box','cube'].forEach(t=>btn('Add '+t,()=>{snap();
 const e={t,x:60,y:60,w:t==='cube'?120:260,h:t==='image'?170:t==='box'?150:t==='cube'?120:60,s:t==='heading'?36:18,r:0,c:'#171c45',bg:t==='box'?'#4fe0d0':'#ffc53d',v:{heading:'Your heading',text:'Write something here',button:'Click me'}[t]||''};
 if(t==='image'){e.v=prompt('Image link (https://...)')||'';if(!e.v)return}
 cur.els.push(e);sel=e;save();draw()},$('lib')));

let picked=[];
function drag(el,ev,move){let moved=false;el.setPointerCapture(ev.pointerId);const x=ev.clientX,y=ev.clientY;
 el.onpointermove=m=>{const dx=m.clientX-x,dy=m.clientY-y;if(!moved){if(Math.abs(dx)+Math.abs(dy)<4)return;snap();moved=true}move(dx,dy)};
 el.onpointerup=()=>{el.onpointermove=el.onpointerup=null;if(moved)save();draw()}}
function draw(play){if(cur.raw!=null)return vdraw();const cv=$('cv'),nodes=new Map;cv.innerHTML='';cv.style.background=cur.bg;cv.style.height=cur.h+'px';pageBar();
 if(!sel)picked=[];else if(!picked.includes(sel))picked=[sel];
 cur.els.forEach(e=>{const d=document.createElement('div');d.style.cssText=css(e,play);d.innerHTML=inner(e);nodes.set(e,d);
  if(picked.includes(e)&&!play)d.className='sel';
  d.ondblclick=()=>{if(e.img||e.t==='image')adjust(e);else if(['box','shape','cube'].includes(e.t))replacePhoto(e)};
  d.oncontextmenu=ev=>{ev.preventDefault();if(!picked.includes(e))picked=[e];sel=e;draw();objectMenu(ev.clientX,ev.clientY)};
  d.onpointerdown=ev=>{if(ev.button)return;if(ev.shiftKey){picked=picked.includes(e)?picked.filter(x=>x!==e):[...picked,e];sel=picked.at(-1)||null;return draw()}
   if(!picked.includes(e))picked=[e];sel=e;picked.forEach(x=>nodes.get(x).className='sel');
   const from=picked.filter(o=>!o.lk).map(x=>[x,x.x,x.y]);
   drag(d,ev,(dx,dy)=>from.forEach(([o,x,y])=>{o.x=x+dx;o.y=y+dy;nodes.get(o).style.left=o.x+'px';nodes.get(o).style.top=o.y+'px'}))};
  if(e===sel&&picked.length===1&&!play&&!e.lk){const h=document.createElement('b');h.className='grip';
   h.onpointerdown=ev=>{ev.stopPropagation();const w=e.w,t=e.h;drag(h,ev,(dx,dy)=>{e.w=Math.max(30,w+dx);e.h=Math.max(20,t+dy);d.style.width=e.w+'px';d.style.height=e.h+'px'})};d.append(h)}
  cv.append(d)});
 if(play){const t=document.createElement('style');t.textContent=kcss(cur.els);cv.append(t)}
 else if(sel&&picked.length===1&&!sel.lk){const e=sel,d=nodes.get(e),h=document.createElement('b');h.className='grip rot';h.textContent='?';
  h.onpointerdown=ev=>{ev.stopPropagation();const q=d.getBoundingClientRect(),cx=q.left+q.width/2,cy=q.top+q.height/2,sx=ev.clientX,sy=ev.clientY,a=Math.atan2(sy-cy,sx-cx),start=+e.rz||0;
   drag(h,ev,(dx,dy)=>{e.rz=Math.round(start+(Math.atan2(sy+dy-cy,sx+dx-cx)-a)*180/Math.PI);d.style.rotate=e.rz+'deg'})};d.append(h)}
 if(sel&&!play){const n=document.createElement('b');n.className='tag';n.textContent=nameOf(sel);nodes.get(sel).append(n)}
 props()}
const NAMES={heading:'Heading',text:'Text',button:'Button',image:'Photo',box:'Box',cube:'3D Cube',shape:'Shape'};
const nameOf=e=>NAMES[e.t]+(e.sh?' ('+e.sh+')':'');
function replacePhoto(e){target={set img(v){delete e.px;delete e.py;delete e.pz;delete e.pr;setTimeout(()=>adjust(e));if(e.t==='image'){e.v=v;delete e.k;delete e.cut}else{e.img=v;delete e.vd;if(e.ph)e.tx=''}}};up.click()}
$('cv').onpointerdown=ev=>{const cv=$('cv');if(ev.target!==cv)return;sel=null;picked=[];
 if(ev.pointerType==='touch')return draw();
 const x=ev.offsetX,y=ev.offsetY,c=cv.getBoundingClientRect(),m=document.createElement('u');cv.querySelectorAll('.sel').forEach(n=>n.className='');cv.append(m);cv.setPointerCapture(ev.pointerId);let box=[x,y,x,y];
 cv.onpointermove=v=>{const X=v.clientX-c.left,Y=v.clientY-c.top;box=[Math.min(x,X),Math.min(y,Y),Math.max(x,X),Math.max(y,Y)];m.style.cssText=`left:${box[0]}px;top:${box[1]}px;width:${box[2]-box[0]}px;height:${box[3]-box[1]}px`};
 cv.onpointerup=()=>{cv.onpointermove=cv.onpointerup=null;const [l,t,R,B]=box;picked=cur.els.filter(e=>e.x<R&&e.x+e.w>l&&e.y<B&&e.y+e.h>t);sel=picked.at(-1)||null;draw()}};
const remove=()=>{if(!picked.length)return;snap();cur.els=cur.els.filter(e=>!picked.includes(e));sel=null;save();draw()};
document.onkeydown=ev=>{if(!cur||cur.raw!=null||dlg.open||/INPUT|SELECT|TEXTAREA/.test(ev.target.tagName))return;
 const a={ArrowLeft:[-1,0],ArrowRight:[1,0],ArrowUp:[0,-1],ArrowDown:[0,1]}[ev.key];
 if(ev.key==='Delete'||ev.key==='Backspace'){ev.preventDefault();remove()}
 else if(a&&picked.length){ev.preventDefault();snap();picked.forEach(e=>{e.x+=a[0]*(ev.shiftKey?10:1);e.y+=a[1]*(ev.shiftKey?10:1)});save();draw()}
 else if((ev.ctrlKey||ev.metaKey)&&ev.key==='a'){ev.preventDefault();picked=[...cur.els];sel=picked.at(-1)||null;draw()}};
function crop(e){$('dbody').innerHTML=`<p>Photo par drag karke wo hissa select karein jo rakhna hai.</p><div id="cr" style="position:relative;display:inline-block;touch-action:none;cursor:crosshair;overflow:hidden"><img src="${esc(e.v)}" draggable="false" style="max-width:100%;max-height:60vh;display:block"><u></u></div><br><button id="ca">Apply crop</button> <button id="cx">Reset crop</button>`;
 const c=$('cr'),m=c.querySelector('u');let k=null;
 c.onpointerdown=ev=>{const R=c.getBoundingClientRect(),at=v=>[Math.min(1,Math.max(0,(v.clientX-R.left)/R.width)),Math.min(1,Math.max(0,(v.clientY-R.top)/R.height))],p=at(ev);c.setPointerCapture(ev.pointerId);
  c.onpointermove=v=>{const q=at(v);k={x:Math.min(p[0],q[0]),y:Math.min(p[1],q[1]),w:Math.abs(q[0]-p[0]),h:Math.abs(q[1]-p[1])};m.style.cssText=`left:${k.x*100}%;top:${k.y*100}%;width:${k.w*100}%;height:${k.h*100}%`};
  c.onpointerup=()=>c.onpointermove=null};
 const done=v=>{snap();if(v){e.k=v;e.h=Math.round(e.w*(v.h*c.offsetHeight)/(v.w*c.offsetWidth))}else delete e.k;save();dlg.close();draw()};
 $('ca').onclick=()=>{if(k&&k.w>.02&&k.h>.02)done(k)};$('cx').onclick=()=>done();$('dlg').showModal()}
const up=document.createElement('input');up.type='file';up.accept='image/*';
let target=null;up.oncancel=()=>target=null;
up.onchange=async()=>{const f=up.files[0];if(!f)return;const i=await createImageBitmap(f),z=Math.min(1,1000/Math.max(i.width,i.height)),c=document.createElement('canvas');c.width=i.width*z;c.height=i.height*z;c.getContext('2d').drawImage(i,0,0,c.width,c.height);
 snap();if(target){target.img=c.toDataURL('image/webp',.85);target=null;up.value='';save();return draw()}
 sel={t:'image',x:60,y:60,w:300,h:Math.round(300*i.height/i.width),s:18,r:0,c:'#171c45',bg:'#ffc53d',v:c.toDataURL('image/webp',.85)};cur.els.push(sel);up.value='';save();draw()};
btn('Upload photo',()=>{target=null;up.click()},$('lib'));
btn('Select all',()=>{picked=[...cur.els];sel=picked.at(-1)||null;draw()},$('lib'));
btn('Play effects',()=>draw(true),$('lib'));
function field(label,obj,k,type){const p=$('props'),l=document.createElement('label'),i=document.createElement('input');l.textContent=label;i.type=type;i.value=obj[k];
 i.onchange=()=>{snap();obj[k]=type==='number'?+i.value:i.value;save();draw()};p.append(l,i)}
function props(){const p=$('props');p.innerHTML='';field('Page color',cur,'bg','color');field('Page length (px)',cur,'h','number');btn('Make page longer',()=>{snap();cur.h+=400;save();draw()},p);
 if(!sel){p.append('Select an object to edit it.');return}
 if(!['box','cube','shape'].includes(sel.t))field(sel.t==='image'?'Image link':'Text',sel,'v','text');
 [['Left','x'],['Top','y'],['Width','w'],['Height','h'],['Text size','s'],['3D rotation','r']].forEach(([a,k])=>field(a,sel,k,'number'));
 field('Text color',sel,'c','color');field('Fill color',sel,'bg','color');
 const l=document.createElement('label'),o=document.createElement('select');l.textContent='Enter effect';
 o.innerHTML='<option value="">None</option>'+Object.keys(FX).map(n=>`<option>${n}</option>`).join('');o.value=sel.an||'';
 o.onchange=()=>{snap();picked.forEach(e=>e.an=o.value);save();draw(true)};p.append(l,o);
 field('Effect delay (seconds)',sel,'dl','number');if(sel.dl==null)p.querySelector('input:last-of-type').value=0;
 extras(p);
 p.append(document.createElement('br'));
 if(sel.t==='image')btn('Crop photo',()=>crop(sel),p);
 btn('More options ?',ev=>objectMenu(innerWidth/2-100,120),p);
 btn('Duplicate',()=>{snap();picked=picked.map(e=>({...e,x:e.x+20,y:e.y+20}));cur.els.push(...picked);sel=picked.at(-1);save();draw()},p);
 btn('To front',()=>{snap();cur.els=[...cur.els.filter(e=>!picked.includes(e)),...picked];save();draw()},p);
 btn('Delete',remove,p)}

function pick(p,label,k,opts){const l=document.createElement('label'),o=document.createElement('select');l.textContent=label;
 opts.forEach(([v,t])=>o.add(new Option(t,v)));o.value=sel[k]??opts[0][0];o.onchange=()=>{snap();picked.forEach(e=>e[k]=o.value);save();draw()};p.append(l,o)}
function extras(p){const same=a=>a.map(x=>[x,x||'none']);
 if(sel.img||sel.t==='image'){const o=sel;btn('?? Photo adjust karein',()=>adjust(o),p);p.prepend(p.lastElementChild)}
 const t=document.createElement('b');t.textContent='Selected: '+nameOf(sel);t.style.width='100%';p.prepend(t);
 if(!['text','heading','button'].includes(sel.t)){const o=sel;btn('?? Gallery se photo lagayein',()=>replacePhoto(o),p);p.insertBefore(p.lastElementChild||p.lastChild,t.nextSibling)}
 if(!['text','button','heading'].includes(sel.t)){field('Text on object',sel,'tx','text');if(sel.img)btn('Remove photo',()=>{snap();delete sel.img;save();draw()},p)}
 if(sel.t==='cube')pick(p,'Cube turning','sp',[['1','On'],['0','Off']]);
 pick(p,'Moving effect','loop',same(MOVES));
 pick(p,'Corner round','rad',[0,8,16,32,64,200].map(n=>[n,n+'px']));
 pick(p,'Border','bd',[0,2,4,8,12].map(n=>[n,n+'px']));
 pick(p,'Shadow','sd',[0,6,12,24].map(n=>[n,n+'px']));
 pick(p,'Mirror','fx',[['','Off'],['1','On']]);
 pick(p,'Click opens page','go',[['','none'],...cur.pages.map((g,i)=>[i+1,'Page '+(i+1)])]);
 pick(p,'Design style','ds',same(['',...Object.keys(DS)]));
 pick(p,'Design color','pc',PAL.map((c,i)=>[i,c]));
 pick(p,'Font','f',same(FONTS));
 pick(p,'Bold','fw',[[400,'Normal'],[700,'Bold'],[900,'Extra bold']]);
 pick(p,'Italic','it',[['normal','Off'],['italic','On']]);
 pick(p,'Text align','al',same(['left','center','right']));
 pick(p,'Opacity','op',[100,90,75,50,25,10].map(n=>[n,n+'%']));
 pick(p,'Tilt angle','rz',[0,5,15,45,90,180,-5,-15,-45,-90].map(n=>[n,n+'°']));
 pick(p,'Letter spacing','ls',[0,1,2,4,8,12].map(n=>[n,n+'px']));
 pick(p,'Filter','fl',same(Object.keys(FIL)));
 pick(p,'Lock','lk',[['','Unlocked'],['1','Locked']]);
 const at=(label,f)=>btn(label,()=>{snap();picked.filter(e=>!e.lk).forEach(f);save();draw()},p);
 at('Center across',e=>e.x=(800-e.w)/2);at('Center down',e=>e.y=(cur.h-e.h)/2);
 at('Align left',e=>e.x=sel.x);at('Align top',e=>e.y=sel.y);
 at('To back',e=>{cur.els.splice(cur.els.indexOf(e),1);cur.els.unshift(e)})}
const make=(t,x,y,w,h,v,more)=>({t,x,y,w,h,v,s:18,r:0,c:'#171c45',bg:'#ffc53d',...more});
Object.keys(SH).forEach(n=>btn('Shape: '+n,()=>{snap();sel=make('shape',80,80,140,140,'',{sh:n});cur.els.push(sel);save();draw()},$('lib')));
[['Business','Grow your business',8],['Portfolio','My creative work',10],['Shop','New arrivals are here',0],['Invitation','You are invited',11]].forEach(([n,title,pc])=>btn(n+' template',()=>{if(cur.els.length&&!confirm('Replace this page with the template?'))return;snap();
 cur.els=[make('box',0,0,800,90,'',{ds:'Gradient',pc}),make('heading',30,18,400,60,n,{s:34,c:'#ffffff',fw:900,ds:''}),make('heading',100,140,600,80,title,{s:48,al:'center',fw:900,ds:'3D text',pc}),make('text',150,240,500,60,'Write a short introduction here',{al:'center'}),make('button',300,320,200,60,'Get started',{al:'center',fw:700,ds:'3D press',pc}),...[60,300,540].map((x,i)=>make('box',x,420,200,130,'',{ds:'Soft',pc,an:'rise',dl:i*.2}))];sel=null;save();draw()},$('lib')));
const bar2=document.createElement('div');$('wrap').prepend(bar2);
function openPage(i){Object.assign(cur,cur.pages[i]);cur.pages[i]=null;cur.pg=i;sel=null;save();draw()}
function goPage(i){if(i===cur.pg)return;cur.pages[cur.pg]={els:cur.els,bg:cur.bg,h:cur.h};openPage(i)}
function pageBar(){bar2.innerHTML='';cur.pages.forEach((g,i)=>btn((i===cur.pg?'? ':'')+'Page '+(i+1),()=>goPage(i),bar2));
 btn('+ Add page',()=>{snap();cur.pages.push({els:[],bg:'#ffffff',h:600});goPage(cur.pages.length-1)},bar2);
 if(cur.pages.length>1)btn('Delete page',()=>{if(!confirm('Delete this page?'))return;snap();cur.pages.splice(cur.pg,1);openPage(0)},bar2)}
[['Add',/^(Add|Upload)/],['Shapes',/^Shape/],['Templates',/template$/],['Tools',/./]].map(([n,x])=>{const d=document.createElement('details'),m=document.createElement('summary');d.name='lib';m.textContent=n;d.append(m,...[...$('lib').querySelectorAll(':scope>button')].filter(b=>x.test(b.textContent)));return d}).forEach(d=>$('lib').append(d));
let ve=null;
const doc=()=>$('vf').contentDocument;
function ser(){const c=doc().documentElement.cloneNode(true);c.querySelectorAll('#azp-edit').forEach(n=>n.remove());c.querySelectorAll('[data-azp]').forEach(n=>{n.removeAttribute('data-azp');n.removeAttribute('contenteditable')});return '<!DOCTYPE html>\n'+c.outerHTML}
function commit(){cur.raw=ser();save()}
function choose(el){const d=doc();d.querySelectorAll('[data-azp]').forEach(n=>{n.removeAttribute('data-azp');n.removeAttribute('contenteditable')});ve=el;
 if(el){el.setAttribute('data-azp','');if(el!==d.body&&!/^(IMG|INPUT|VIDEO|IFRAME)$/.test(el.tagName))el.setAttribute('contenteditable','true')}vprops()}
function vdraw(){ve=null;$('vp').textContent='Loading...';const f=$('vf');
 f.onload=()=>{const d=doc();d.head.insertAdjacentHTML('beforeend','<style id="azp-edit">[data-azp]{outline:3px solid #8b3dff!important;cursor:text}</style>');let typed=false;
  d.addEventListener('click',e=>{e.preventDefault();const t=e.target===d.documentElement?d.body:e.target;if(t!==ve){typed=false;choose(t)}},true);
  d.addEventListener('contextmenu',e=>{e.preventDefault();choose(e.target===d.documentElement?d.body:e.target);const q=f.getBoundingClientRect();htmlMenu(q.left+e.clientX,q.top+e.clientY)},true);d.addEventListener('pointerdown',closeMenu,true);
  d.addEventListener('submit',e=>e.preventDefault(),true);
  d.addEventListener('beforeinput',()=>{if(!typed){snap();typed=true}},true);
  d.addEventListener('input',commit);choose(null)};
 f.srcdoc=cur.raw}
function vprops(){const p=$('vp');p.innerHTML='';
 if(!ve){p.textContent='Click anything on the page to edit it. Type directly to change text.';return}
 const tn=document.createElement('b');tn.style.width='100%';tn.textContent='Selected: '+({BODY:'Page',DIV:'Box',SECTION:'Section',HEADER:'Header',FOOTER:'Footer',NAV:'Menu',IMG:'Photo',A:'Link',BUTTON:'Button',P:'Text',SPAN:'Text',H1:'Heading',H2:'Heading',H3:'Heading',VIDEO:'Video',UL:'List',LI:'List item'}[ve.tagName]||ve.tagName.toLowerCase());p.append(tn);
 const el=ve,d=doc(),change=f=>{snap();f();commit()};
 const input=(label,val,set,type='text')=>{const l=document.createElement('label'),i=document.createElement('input');l.textContent=label;i.type=type;i.value=val;i.style.width=type==='color'?'60px':'120px';i.onchange=()=>change(()=>set(i.value));l.append(i);p.append(l)};
 const style=(label,k,type)=>input(label,type==='color'?'#000000':el.style.getPropertyValue(k),v=>el.style.setProperty(k,v,'important'),type);
 style('Text color','color','color');style('Background','background','color');style('Text size (e.g. 24px)','font-size');style('Font','font-family');style('Align (left/center)','text-align');
 style('Width','width');style('Height','height');style('Space inside','padding');style('Space outside','margin');style('Corner round','border-radius');style('Move (x y, e.g. 20px 10px)','translate');style('Rotate (e.g. 15deg)','rotate');
 if(el.tagName==='IMG')input('Image link',el.getAttribute('src')||'',v=>el.src=v);
 const a=el.closest('a');if(a)input('Link address',a.getAttribute('href')||'',v=>a.setAttribute('href',v));
 btn('Photo',()=>{target={set img(v){if(el.tagName==='IMG'){el.removeAttribute('srcset');el.src=v}else el.style.background=url(v);commit()}};up.click()},p);
 btn('Select outer box',()=>{if(el.parentElement&&el!==d.body)choose(el.parentElement)},p);
 const add=(name,tag,text)=>btn(name,()=>change(()=>{const n=d.createElement(tag);n.textContent=text;el===d.body?el.append(n):el.after(n);choose(n)}),p);
 add('Add heading','h2','New heading');add('Add text','p','New text');add('Add button','button','Button');
 if(el===d.body)return;
 btn('Duplicate',()=>change(()=>{const n=el.cloneNode(true);n.removeAttribute('data-azp');n.removeAttribute('contenteditable');n.removeAttribute('id');el.after(n)}),p);
 btn('Move up',()=>change(()=>el.previousElementSibling?.before(el)),p);
 btn('Move down',()=>change(()=>el.nextElementSibling?.after(el)),p);
 btn('Delete',()=>change(()=>{el.remove();choose(null)}),p)}
const mn=document.createElement('div');mn.id='mn';mn.hidden=true;document.body.append(mn);
function closeMenu(){mn.hidden=true}
document.addEventListener('pointerdown',e=>{if(!mn.contains(e.target))closeMenu()});
function menu(x,y,items){mn.innerHTML='';items.filter(Boolean).forEach(([t,f])=>btn(t,()=>{closeMenu();f()},mn));mn.hidden=false;
 mn.style.left=Math.max(4,Math.min(x,innerWidth-mn.offsetWidth-4))+'px';mn.style.top=Math.max(4,Math.min(y,innerHeight-mn.offsetHeight-4))+'px'}
const safe=u=>/^(https?:\/\/|mailto:|tel:|#)/i.test(u)?u:'https://'+u;
function mixer(apply){$('dbody').innerHTML='<p>Mix colors</p>Color 1 <input type="color" id="m1" value="#ff006e"> Color 2 <input type="color" id="m2" value="#3a86ff"> Color 3 <input type="color" id="m3" value="#ffc53d"> Angle <input type="number" id="ma" value="135"><button id="m2c">Mix 2 colors</button> <button id="m3c">Mix 3 colors</button> <button id="mr">Circle mix</button>';
 const go=f=>{apply(f($('m1').value,$('m2').value,$('m3').value,+$('ma').value));dlg.close()};
 $('m2c').onclick=()=>go((a,b,c,g)=>`linear-gradient(${g}deg,${a},${b})`);$('m3c').onclick=()=>go((a,b,c,g)=>`linear-gradient(${g}deg,${a},${b},${c})`);$('mr').onclick=()=>go((a,b,c)=>`radial-gradient(circle,${a},${b},${c})`);$('dlg').showModal()}
let style=null;const STYLE=['bg','c','s','f','fw','it','al','ds','pc','rad','bd','sd','mix','loop','an'];
function objectMenu(x,y){const e=sel;if(!e)return;const change=f=>{snap();f();save();draw()};
 menu(x,y,[['3D animation ?',()=>menu(x,y,MOVES.map(m=>[m||'No animation',()=>change(()=>picked.forEach(o=>o.loop=m))]))],
 ['? Add keyframe',()=>change(()=>{(e.kf||=[]).push({x:e.x,y:e.y,rz:+e.rz||0,sc:e.sc||1,op:e.op??100});alert('Keyframe '+e.kf.length+' saved. Move or rotate the object, then add the next one.')})],
 ['Size at keyframe',()=>{const n=+prompt('Scale (1 = normal, 2 = double)',e.sc||1);if(n>0)change(()=>e.sc=n)}],
 e.kf&&['? Play keyframes',()=>draw(true)],
 e.kf&&['Animation seconds',()=>{const n=+prompt('Seconds',e.kt||4);if(n>0)change(()=>e.kt=n)}],
 e.kf&&['Clear keyframes',()=>change(()=>delete e.kf)],
 ['Rotate by angle',()=>{const n=prompt('Degrees',e.rz||0);if(n!==null)change(()=>e.rz=+n||0)}],
 (e.img||e.t==='image')&&['Adjust photo',()=>adjust(e)],
 (e.img||e.t==='image')&&['Remove background',()=>cutout(e)],
 !['text','heading','button'].includes(e.t)&&['Text on object',()=>{const t=prompt('Text',e.tx||'');if(t!==null)change(()=>e.tx=t)}],
 ['Video link (.mp4)',()=>{const u=prompt('Direct video file link (https://...mp4). Empty removes it.',e.vd||'');if(u!==null)change(()=>e.vd=u?safe(u):'')}],
 ['Upload short video',()=>{const i=document.createElement('input');i.type='file';i.accept='video/*';i.onchange=()=>{const f=i.files[0];if(f.size>1.5e6)return alert('Video must be under 1.5 MB. Use a video link for bigger files.');const rd=new FileReader;rd.onload=()=>change(()=>e.vd=rd.result);rd.readAsDataURL(f)};i.click()}],
 ['Add link',()=>{const u=prompt('Link address (leave empty to remove)',e.href||'');if(u!==null)change(()=>{e.href=u?safe(u):'';delete e.go})}],
 ['Add page link',()=>{const n=+prompt('Page number (1 to '+cur.pages.length+')','1');if(n>=1&&n<=cur.pages.length)change(()=>{e.go=n;delete e.href})}],
 e.t==='image'&&['Crop photo',()=>crop(e)],
 ['Replace photo',()=>{target={set img(v){if(e.t==='image'){e.v=v;delete e.k}else e.img=v}};up.click()}],
 ['Import index.html',()=>$('file').click()],
 ['Mix colors',()=>mixer(g=>change(()=>{e.mix=e.bg=g;delete e.ds}))],
 ['Copy style',()=>style=Object.fromEntries(STYLE.map(k=>[k,e[k]]))],
 style&&['Paste style',()=>change(()=>picked.forEach(o=>Object.assign(o,style)))],
 [e.lk?'Unlock':'Lock',()=>change(()=>e.lk=e.lk?'':'1')],
 ['Duplicate',()=>change(()=>{sel={...e,x:e.x+20,y:e.y+20};cur.els.push(sel)})],
 ['Delete',remove]])}
function htmlMenu(x,y){const el=ve,d=doc();if(!el)return;const change=f=>{snap();f();commit()},body=el===d.body;
 menu(x,y,[!body&&['Add link / page link',()=>{let a=el.closest('a');const u=prompt('Link address, or #section-id',a?.getAttribute('href')||'');if(!u)return;change(()=>{if(!a){a=d.createElement('a');el.before(a);a.append(el)}a.setAttribute('href',safe(u))})}],
 ['Replace photo',()=>{target={set img(v){if(el.tagName==='IMG'){el.removeAttribute('srcset');el.src=v}else el.style.background=url(v);commit()}};up.click()}],
 ['Import index.html',()=>$('file').click()],
 ['Mix colors',()=>mixer(g=>change(()=>el.style.setProperty('background',g,'important')))],
 !body&&['Duplicate',()=>change(()=>{const n=el.cloneNode(true);n.removeAttribute('data-azp');n.removeAttribute('contenteditable');n.removeAttribute('id');el.after(n)})],
 !body&&['Delete',()=>change(()=>{el.remove();choose(null)})]])}
const MOVES=['','spin','flip','flipx','swing','tumble','depth','wobble','float','pulse'];
async function cutout(e){const tol=+prompt('Background strength (10 to 150). Works best on a plain background.',50);if(!tol)return;
 try{const i=new Image;i.crossOrigin='anonymous';i.src=e.t==='image'?e.v:e.img;await i.decode();const c=document.createElement('canvas'),W=c.width=i.naturalWidth,H=c.height=i.naturalHeight,g=c.getContext('2d');g.drawImage(i,0,0);
  const im=g.getImageData(0,0,W,H),p=im.data,bg=[p[0],p[1],p[2]],seen=new Uint8Array(W*H),q=[];
  const add=n=>{if(!seen[n]){seen[n]=1;const j=n*4;if(Math.hypot(p[j]-bg[0],p[j+1]-bg[1],p[j+2]-bg[2])<=tol){p[j+3]=0;q.push(n)}}};
  for(let x=0;x<W;x++){add(x);add((H-1)*W+x)}for(let y=0;y<H;y++){add(y*W);add(y*W+W-1)}
  while(q.length){const n=q.pop(),x=n%W;if(x)add(n-1);if(x<W-1)add(n+1);if(n>=W)add(n-W);if(n<W*(H-1))add(n+W)}
  g.putImageData(im,0,0);const out=c.toDataURL('image/webp',.9);snap();if(e.t==='image'){e.v=out;e.cut=1}else{e.img=out;e.bg='transparent'}save();draw()}
 catch(x){alert('This photo link does not allow editing. Upload the photo from your device instead.')}}
let apiKey='';
function aiDialog(){$('dbody').innerHTML='<p>AI website builder (Claude API). Your key stays only in this open tab. Requests are billed to your API account.</p><label>API key</label><input id="ak" type="password" autocomplete="off"><label>Model</label><input id="am" value="claude-sonnet-5-6"><label>Describe your website</label><textarea id="ap" rows="5"></textarea><button id="ag">Create website</button> <span id="as"></span>';
 $('ak').value=apiKey;$('dlg').showModal();
 $('ag').onclick=async()=>{const b=$('ag'),st=$('as'),want=$('ap').value.trim();apiKey=$('ak').value.trim();if(!apiKey||!want){st.textContent='Enter the key and a description.';return}
  b.disabled=true;st.textContent='Creating...';
  try{const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'content-type':'application/json','x-api-key':apiKey,'anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:$('am').value.trim(),max_tokens:16000,messages:[{role:'user',content:'Create a complete responsive single-file HTML website with inline CSS. Reply with only the HTML. Request: '+want}]})});
   const data=await res.json();if(!res.ok)throw Error(data.error?.message||res.status);
   let out=data.content.map(c=>c.text||'').join('');const a=out.search(/<!doctype|<html/i),z=out.lastIndexOf('</html>');if(a<0||z<0)throw Error('The website came back incomplete. Ask for a smaller one.');
   db.unshift({id:Date.now(),name:want.slice(0,30),raw:out.slice(a,z+7),els:[],css:''});save();dlg.close();open_(db[0])}
  catch(x){st.textContent='Failed: '+x.message;b.disabled=false}}}
function toggleChat(){$('chat').hidden=!$('chat').hidden;$('ck').value=apiKey;showChat()}
function showChat(note){$('log').innerHTML=(cur.chat||[]).map(m=>`<p><b>${m.me?'You':'AI'}:</b> ${esc(m.t)}</p>`).join('')+(note?`<p>${esc(note)}</p>`:'');$('log').scrollTop=1e6}
$('cc').onclick=()=>$('chat').hidden=true;
$('send').onclick=async()=>{const p=cur,ask=$('cm').value.trim();apiKey=$('ck').value.trim();if(!apiKey||!ask)return showChat('API key aur message dono likhein.');
 const raw=p.raw!=null,keep=[],hide=t=>t.replace(/data:[^"'\\)\s]+/g,m=>'FILE'+(keep.push(m)-1)+'_'),show=t=>t.replace(/FILE(\d+)_/g,(m,n)=>keep[n]??m);
 const before=raw?p.raw:JSON.stringify({bg:p.bg,h:p.h,els:p.els});$('send').disabled=true;showChat('Soch raha hai...');
 try{const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'content-type':'application/json','x-api-key':apiKey,'anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-5-6',max_tokens:16000,system:'You edit a website. Keep FILEn_ tokens unchanged. Reply with a short answer in the user\'s language. If a change is needed, then add <site>the complete updated '+(raw?'HTML':'JSON with keys bg, h, els. Page is 800px wide. Each el has t (heading,text,button,box,shape), x,y,w,h,s (font size),r,c,bg,v (text)')+'</site>.',messages:[{role:'user',content:'Current site:\n'+hide(before)+'\n\nRecent chat: '+JSON.stringify((p.chat||[]).slice(-6))+'\n\nRequest: '+ask}]})});
  const data=await res.json();if(!res.ok)throw Error(data.error?.message||res.status);
  if(data.stop_reason==='max_tokens')throw Error('Jawab adhoora aaya, chhoti tabdeeli mangein.');
  if(cur!==p||before!==(raw?p.raw:JSON.stringify({bg:p.bg,h:p.h,els:p.els})))throw Error('Is dauran website badal gayi, dobara bhejein.');
  const out=data.content.map(c=>c.text||'').join(''),m=out.match(/<site>([\s\S]*)<\/site>/);
  if(m){snap();if(raw)p.raw=show(m[1].trim());else{const j=JSON.parse(show(m[1].trim()),(k,v)=>typeof v==='string'&&!['v','tx'].includes(k)?v.replace(/[<>"]/g,''):v);if(!Array.isArray(j.els))throw Error('Jawab samajh nahi aaya.');p.els=j.els;p.bg=j.bg||p.bg;p.h=+j.h||p.h;sel=null}}
  p.chat=[...(p.chat||[]),{me:1,t:ask},{t:out.replace(/<site>[\s\S]*<\/site>/,'').trim()||'Ho gaya.'}].slice(-20);save();if(m)draw();$('cm').value='';showChat()}
 catch(x){showChat('Nahi hua: '+x.message)}$('send').disabled=false};
btn('?? Chat',toggleChat,$('lib'));
const H=(x,y,w,v,s,c,o)=>make('heading',x,y,w,Math.round(s*1.3*v.split('\n').length),v,{s,c,fw:900,...o,v:v.replace(/\n/g,' ')});
const P=(x,y,w,v,c,o)=>make('text',x,y,w,60,v,{s:15,c,...o});
const B=(x,y,v,bg,c,o)=>make('button',x,y,160,46,v,{s:15,bg,c,al:'center',fw:700,rad:30,...o});
const X=(x,y,w,h,bg,o)=>make('box',x,y,w,h,'',{bg,flat:1,...o});
const F=(x,y,w,h,o)=>X(x,y,w,h,'#c5c9d6',{tx:'?? Photo',ph:1,rad:12,...o});
const nav=(brand,c)=>[H(30,18,260,brand,22,c),P(420,22,360,'Home    About    Work    Contact',c,{al:'right'})];
const row=(y,h,titles,c,bg)=>titles.flatMap((t,i)=>[F(40+i*250,y,220,h),P(40+i*250,y+h+10,220,t,c,{al:'center',fw:700,bg})]);
const TEMPLATES={
'Designer Portfolio':['#f4ffe8',1000,()=>[X(0,0,800,520,'linear-gradient(180deg,#f4ffe8,#a6f04a)'),...nav('Your Name','#111827'),H(50,90,700,'Hi, I am Your Name',52,'#111827',{al:'center'}),H(50,155,700,'Product Designer',46,'#111827',{al:'center',f:'Georgia',it:'italic',fw:400}),F(260,230,280,290),B(580,420,'Get in touch','#111827','#ffffff'),H(40,570,720,'Selected Works',34,'#111827',{al:'center'}),...row(650,220,['Project one','Project two','Project three'],'#111827')]],
'Dark Photographer':['#0a1428',1050,()=>[...nav('Studio Name','#ffffff'),H(40,110,380,'Light, framed',44,'#ffffff'),H(40,170,380,'into stories.',44,'#3a86ff'),P(40,250,340,'Portraits and brand stories with an honest, cinematic eye.','#b8c2da'),B(40,340,'View portfolio','#3a86ff','#ffffff'),F(450,90,310,400),...[40,230,420,610].map((x,i)=>X(x,540,150,130,'#14223f',{tx:['Direction','Fast previews','Hand edits','Worldwide'][i],c:'#ffffff',rad:12,an:'rise',dl:i*.15})),F(40,720,300,290),H(380,750,380,'Pictures that feel like you.',34,'#ffffff'),P(380,860,370,'Tell your story and experience here.','#b8c2da')]],
'Freelancer Split':['#f8f9fb',560,()=>[X(380,0,420,560,'#00a68c'),...nav('Freelancer','#111827'),H(40,150,330,'Hello, I am',24,'#00a68c'),H(40,190,340,'Your Name',46,'#111827'),P(40,265,320,'Freelance web designer. I build clean, fast websites.','#475569'),B(40,360,'Hire me','#00a68c','#ffffff',{rad:6}),F(440,100,320,460)]],
'Food Takeaway':['#3d372f',820,()=>[...nav('Logo','#ffffff'),H(40,130,380,'Take Away Food',40,'#ffffff'),P(40,200,330,'Fresh food, packed fast and ready to go.','#e7e0d2'),B(40,285,'Read more','#d4a017','#ffffff'),F(450,90,310,310,{rad:200}),X(0,450,800,370,'#a39896'),...row(480,180,['Burger','Tea','Coffee'],'#ffffff'),...[70,320,570].map(x=>B(x,735,'Details','#d4a017','#ffffff'))]],
'Online Store Sale':['#f7dcc4',820,()=>[...nav('Online Store','#111827'),F(40,90,340,400,{rad:200}),P(430,130,320,'NEW ARRIVALS','#475569',{s:22,al:'center',ls:2}),H(420,175,340,'JUST FOR YOU',48,'#111827',{al:'center'}),X(430,320,320,60,'#111827',{tx:'FOR ONLINE ORDER 30% OFF',c:'#ffffff'}),B(510,420,'Shop now','#f3722c','#ffffff'),...row(540,220,['New item','Best seller','Sale item'],'#111827')]],
'Photo Gallery':['#ffffff',900,()=>[H(30,20,500,'My Photo Gallery',34,'#111827'),...Array.from({length:12},(_,i)=>F(30+(i%3)*250,100+Math.floor(i/3)*195,235,180,{rad:4,an:'zoom',dl:(i%3)*.15}))]],
'Link in Bio':['#d2e823',720,()=>[F(325,40,150,150,{rad:200}),H(100,210,600,'A link in bio built for you',34,'#1e3a1a',{al:'center'}),P(200,310,400,'Share everything you create from one page.','#1e3a1a',{al:'center'}),...['Instagram','YouTube','TikTok','My shop','Contact me'].map((t,i)=>B(200,390+i*62,t,'#254f1a','#ffffff',{w:400,an:'rise',dl:i*.1}))]],
'Copywriter Poster':['#d9d5ca',1100,()=>[F(300,20,420,330,{rad:0,fl:'grayscale'}),H(40,90,250,'YOUR NAME',34,'#111827',{f:'Courier New',rz:-8,bd:2}),F(40,400,340,330,{rad:0,fl:'grayscale'}),H(420,410,340,'MY WORK',34,'#111827',{f:'Courier New',al:'center',bd:2}),P(420,490,330,'Write about your experience and the brands you have helped.','#111827',{f:'Courier New'}),H(100,790,600,'SERVICES I OFFER',34,'#111827',{f:'Courier New',al:'center'}),...['Articles','Media writing','SEO content','Web content'].map((t,i)=>P(100+(i%2)*330,880+Math.floor(i/2)*100,270,'? '+t,'#111827',{f:'Courier New',s:20,fw:700}))]]};
const tbox=$('lib').querySelectorAll('details')[2];
Object.entries(TEMPLATES).forEach(([n,[bg,h,els]])=>btn(n,()=>{if(cur.els.length&&!confirm('Replace this page with the template?'))return;snap();cur.els=els();cur.bg=bg;cur.h=h;sel=null;save();draw()},tbox));
function adjust(e){const o={...e};delete o.k;const f=300/Math.max(e.w,e.h),rad=e.t==='image'?0:(e.rad?e.rad*f:12);
 $('dbody').innerHTML=`<p>Photo ko pakar kar hilayein. Zoom se qareeb karein.</p><div id="av" style="position:relative;width:${e.w*f}px;height:${(e.t==='cube'?e.w:e.h)*f}px;max-width:100%;border-radius:${rad}px;overflow:hidden;touch-action:none;cursor:grab;margin:auto"></div><label>Zoom</label><input id="az" type="range" min="1" max="4" step="0.05" value="${+e.pz||1}"><label>Photo ghumayein</label><input id="ar" type="range" min="-180" max="180" value="${+e.pr||0}"><p><button id="ok2">Save</button> <button id="rs">Reset</button></p>`;
 const v=$('av'),show=()=>v.innerHTML=ph(o,SH[e.sh]);show();
 v.onpointerdown=a=>{v.setPointerCapture(a.pointerId);let x=a.clientX,y=a.clientY;const lim=n=>Math.min(100,Math.max(0,n));
  v.onpointermove=m=>{o.px=lim((o.px??50)-(m.clientX-x)/v.clientWidth*100);o.py=lim((o.py??50)-(m.clientY-y)/v.clientHeight*100);x=m.clientX;y=m.clientY;show()};
  v.onpointerup=v.onpointercancel=()=>v.onpointermove=null};
 $('az').oninput=()=>{o.pz=+$('az').value;show()};$('ar').oninput=()=>{o.pr=+$('ar').value;show()};
 $('rs').onclick=()=>{o.px=o.py=50;o.pz=1;o.pr=0;$('az').value=1;$('ar').value=0;show()};
 $('ok2').onclick=()=>{snap();Object.assign(e,{px:o.px??50,py:o.py??50,pz:o.pz||1,pr:o.pr||0});delete e.k;save();dlg.close();draw()};
 if(!dlg.open)dlg.showModal()}
$('q').oninput=list;
$('theme').onclick=()=>document.body.classList.toggle('light');
$('file').onchange=async e=>{const f=e.target.files[0];if(!f)return;db.unshift({id:Date.now(),name:f.name,raw:await f.text(),els:[],css:''});save();e.target.value='';open_(db[0])};
btn('Add WhatsApp button',()=>{const n=(prompt('WhatsApp number country code ke saath (jaise 92300...)')||'').replace(/\D/g,'');if(!n)return;snap();sel=make('button',300,500,220,50,'WhatsApp us',{s:18,bg:'#25d366',c:'#ffffff',al:'center',fw:700,rad:30,href:'https://wa.me/'+n});cur.els.push(sel);save();draw()},$('lib').querySelector('details'));
showAd();start();
</script></body></html>
