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
function html(p){if(p.raw!=null)return p.raw;const pages=(p.pages||[null]).map((g,i)=>i===(p.pg||0)?p:g);
 return `<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>${esc(p.name)}</title><style>body{margin:0;font-family:system-ui}main{position:relative;width:800px;margin:auto;overflow:hidden}main>div{position:absolute}${CUBE}${kcss(pages.flatMap(g=>g.els))}${p.css}</style></head><body>${pages.map((g,n)=>`<main ${n?'hidden':''} style="height:${+g.h||600}px;background:${esc(g.bg)}">${g.els.map(e=>`<div ${e.href?`data-u="${esc(e.href)}" onclick="location.href=this.dataset.u"`:e.go?`onclick="go(${e.go-1})"`:''} style="${esc(css(e,1))}">${inner(e)}</div>`).join('')}</main>`).join('')}<script>function fit(){document.querySelectorAll('main').forEach(function(x){x.style.zoom=Math.min(1,document.documentElement.clientWidth/800)})}addEventListener('resize',fit);fit();function go(n){var m=document.querySelectorAll('main');if(m[n])m.forEach(function(x,i){x.hidden=i!==n})}<\/script></body></html>`}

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
function common(b){
 btn('New website',()=>{const n=prompt('Website name','My website');if(n){db.unshift({id:Date.now(),name:n,bg:'#ffffff',css:'',els:[]});save();open_(db[0])}},b);
 btn('✨ AI create',aiDialog,b);btn('Import HTML',()=>$('file').click(),b);
 btn('📢 Ads',()=>{$('dbody').innerHTML='<p>Apna extra ad code paste karein. Save karne ke baad ye AZP.W dashboard aur editor ke ads ke saath dikhaya jayega.</p><textarea id="adc" rows="8"></textarea><button id="ads">Save ad</button>';$('adc').value=adCode();$('ads').onclick=()=>{try{localStorage.setItem('azpw-ad',$('adc').value.trim())}catch(e){alert('Ad save nahi hua.')}dlg.close();showAd()};$('dlg').showModal()},b);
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
function tools(){const b=$('bar');common(b);btn('Dashboard',()=>{last('');dash()},b);if(cur.raw!=null)btn('💬 Chat',toggleChat,b);
 btn('Undo',()=>step(hist,redo),b);btn('Redo',()=>step(redo,hist),b);if(cur.raw==null){btn('3D view',()=>$('cv').classList.toggle('tilt'),b)}
 btn('Code',cod
