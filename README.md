
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<title>มู่หลานนักช็อป</title>
<meta name="claude:search" content="มู่หลานนักช็อป: เว็บเก็บประวัติการสั่งซื้อออนไลน์และแดชบอร์ดวิเคราะห์พฤติกรรมผู้บริโภค แยกตามช่วงวัย หมวดหมู่สินค้า อัตราการคืนสินค้า (Returns) และสถานะการเลิกซื้อ (Churn) มีฟอร์มเพิ่มรายการและตัวอย่างข้อมูลจำลอง คล้าย mini BI dashboard / customer analytics มีหน้าเข้าสู่ระบบด้วยชื่อผู้ใช้และรหัสผ่านก่อนดูข้อมูล">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f7fb;--card:#fff;--tx:#1c2030;--mu:#6b7186;--bd:#e3e6ef;--ac:#3b5bdb;--ac2:#e8edff;--bad:220,53,69;--ok:#1f9d63;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#13151c;--card:#1c1f2a;--tx:#e8eaf2;--mu:#9aa0b6;--bd:#2c3040;--ac:#8ea2ff;--ac2:#262c4a;--ok:#4cd39a}}
:root[data-theme="dark"]{--bg:#13151c;--card:#1c1f2a;--tx:#e8eaf2;--mu:#9aa0b6;--bd:#2c3040;--ac:#8ea2ff;--ac2:#262c4a;--ok:#4cd39a}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:"Noto Sans Thai","Sarabun",system-ui,sans-serif;line-height:1.5}
.w{max-width:1100px;margin:0 auto;padding:16px}
h1{font-size:1.35rem;margin:4px 0 2px}h2{font-size:1.05rem;margin:0 0 10px}
.sub{color:var(--mu);font-size:.85rem;margin-bottom:12px}
.tabs{display:flex;gap:6px;flex-wrap:wrap;margin:12px 0}
.tabs button{border:1px solid var(--bd);background:var(--card);color:var(--tx);padding:8px 14px;border-radius:999px;cursor:pointer;font:inherit;font-size:.9rem}
.tabs button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:14px;margin-bottom:14px}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:14px}
.kpi{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:12px}
.kpi b{display:block;font-size:1.3rem}.kpi span{color:var(--mu);font-size:.8rem}
.sc{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-size:.86rem}
th,td{padding:7px 9px;border-bottom:1px solid var(--bd);text-align:right;white-space:nowrap}
th:first-child,td:first-child{text-align:left}th{color:var(--mu);font-weight:600}
.bar{display:flex;align-items:center;gap:8px;margin:6px 0;font-size:.85rem}
.bar .l{width:110px;flex:none}.bar .t{flex:1;background:var(--ac2);border-radius:6px;height:18px;overflow:hidden}
.bar .f{height:100%;background:var(--ac);border-radius:6px}.bar .v{width:92px;flex:none;text-align:right}
.bar.hi .f{background:rgb(var(--bad))}
.ins{border-left:4px solid rgb(var(--bad));padding:6px 12px;margin:8px 0;background:var(--ac2);border-radius:0 8px 8px 0;font-size:.9rem}
.g{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
label{font-size:.78rem;color:var(--mu);display:block;margin-bottom:2px}
input,select{width:100%;padding:8px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx);font:inherit}
.btn{background:var(--ac);color:#fff;border:0;padding:9px 16px;border-radius:8px;cursor:pointer;font:inherit}
.btn.s{background:var(--ac2);color:var(--ac)}.btn.d{background:rgba(var(--bad),.12);color:rgb(var(--bad))}
.x{background:none;border:0;color:rgb(var(--bad));cursor:pointer;font-size:1rem}
.pill{padding:2px 8px;border-radius:999px;font-size:.75rem}.y{background:rgba(var(--bad),.15);color:rgb(var(--bad))}.n{background:rgba(31,157,99,.15);color:var(--ok)}
.note{font-size:.78rem;color:var(--mu)}
.lg{max-width:380px;margin:40px auto}.err{color:rgb(var(--bad));font-size:.85rem;margin-top:8px}.lnk{background:none;border:0;color:var(--ac);cursor:pointer;font:inherit;font-size:.8rem;padding:0;text-decoration:underline}.bar2{display:flex;justify-content:flex-end;align-items:center;gap:10px;font-size:.85rem}
.top{background:#ffdbe8;color:#5a2a3d;border-radius:16px;padding:14px 18px;margin-bottom:6px;box-shadow:0 2px 8px rgba(255,150,190,.25)}.top h1{margin:0}.top .sub{color:#8a5a6d;margin-bottom:6px}.top .btn.s{background:#fff;color:#c2185b}.top .bar2{color:#5a2a3d}.av{width:30px;height:30px;border-radius:50%;background:#fff;display:inline-flex;align-items:center;justify-content:center;font-size:1rem}
@media (prefers-color-scheme:light){:root{--card:#fffafc;--bd:#f8d9e6;--ac:#f7a8c4;--ac2:#fdeaf2;--bad:244,143,177;--ok:#5fbf9a}
.kpi,.card{background:#fffafc}.tabs button.on{color:#6b2a45;border-color:#f7a8c4}
.btn{color:#5a2a3d}.btn.s{color:#b03060}.btn.d{color:#c2185b}.lnk{color:#b03060}.err,.x{color:#c2185b}
.pill.y{color:#b0245a}.pill.n{color:#2e8b6a;background:rgba(95,191,154,.18)}
.bar.hi .f{background:#ff9aa8}.ins{background:#fff0f6;border-left-color:#f7a8c4}th{color:#a0708a}}
</style>
</head>
<body>
<div class="w">
<header class="top"><h1>🛍️ มู่หลานนักช็อป</h1>
<div class="sub">ประวัติการสั่งซื้อออนไลน์ · วิเคราะห์ช่วงวัย · อัตราการคืนสินค้า · สถานะการเลิกซื้อ (Churn)</div>
<div id="bar" class="bar2"></div></header>
<div class="tabs" id="tabs"></div>
<div id="app"></div>
</div>
<script>
const CATS=["เสื้อผ้า","รองเท้า","เครื่องสำอาง","อิเล็กทรอนิกส์","อาหารเสริม","ของใช้ในบ้าน"];
const PAYS=["โอน/พร้อมเพย์","บัตรเครดิต","เก็บเงินปลายทาง (COD)","e-Wallet"];
const AGES=[[15,24,"15–24"],[25,34,"25–34"],[35,44,"35–44"],[45,54,"45–54"],[55,120,"55+"]];
const ag=a=>(AGES.find(x=>a>=x[0]&&a<=x[1])||AGES[4])[2];
const TABS=[["sum","ภาพรวม"],["age","ช่วงวัย"],["ret","การคืนสินค้า"],["data","ข้อมูล / เพิ่มรายการ"]];
const KEY="orders-v1";
let rows=[],tab="sum",confirmReset=false;
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const fmt=n=>Math.round(n).toLocaleString("th-TH");
const pct=n=>(n*100).toFixed(1)+"%";
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
function seed(){const r=rng(42),out=[];
const base={"เสื้อผ้า":[250,1200],"รองเท้า":[600,2500],"เครื่องสำอาง":[150,900],"อิเล็กทรอนิกส์":[500,9000],"อาหารเสริม":[300,1500],"ของใช้ในบ้าน":[100,1200]};
const rp={"เสื้อผ้า":.28,"รองเท้า":.22,"เครื่องสำอาง":.07,"อิเล็กทรอนิกส์":.12,"อาหารเสริม":.05,"ของใช้ในบ้าน":.06};
for(let i=0;i<160;i++){const age=Math.floor(16+Math.pow(r(),1.3)*50),cat=CATS[Math.floor(r()*CATS.length)];
const [lo,hi]=base[cat],price=Math.round((lo+r()*(hi-lo))/10)*10,qty=1+Math.floor(r()*r()*4);
let p=rp[cat]*(age<25?1.4:age>=45?.7:1);const ret=r()<p;
const churn=r()<(ret?.42:.17)+(age>=55?.05:0);
const d=new Date(2026,Math.floor(r()*12),1+Math.floor(r()*28));
out.push({id:i+1,cid:"C"+String(1000+Math.floor(r()*70)),age,gender:r()<.58?"หญิง":"ชาย",date:d.toISOString().slice(0,10),cat,price,qty,total:price*qty,pay:PAYS[Math.floor(r()*4)],ret,churn})}
return out.sort((a,b)=>a.date<b.date?1:-1).map((x,i)=>({...x,id:i+1}))}
function load(){try{const s=localStorage.getItem(KEY);if(s){rows=JSON.parse(s);return}}catch(e){}rows=seed()}
function save(){try{localStorage.setItem(KEY,JSON.stringify(rows))}catch(e){}}
function stats(keyFn,keys){const m={};keys.forEach(k=>m[k]={n:0,rev:0,ret:0,ch:0,qty:0});
rows.forEach(r=>{const o=m[keyFn(r)];if(!o)return;o.n++;o.rev+=r.total;o.qty+=r.qty;o.ret+=r.ret?1:0;o.ch+=r.churn?1:0});
for(const k in m){const o=m[k];o.avg=o.n?o.rev/o.n:0;o.rr=o.n?o.ret/o.n:0;o.cr=o.n?o.ch/o.n:0}return m}
function bars(m,keys,field,fmtv,hiKey){const mx=Math.max(...keys.map(k=>m[k][field]),1e-9);
return keys.map(k=>`<div class="bar ${k===hiKey?"hi":""}"><div class="l">${esc(k)}</div><div class="t"><div class="f" style="width:${m[k][field]/mx*100}%"></div></div><div class="v">${fmtv(m[k][field])}</div></div>`).join("")}
function topKey(m,keys,f,min=5){let b=null;keys.forEach(k=>{if(m[k].n>=min&&(!b||m[k][f]>m[b][f]))b=k});return b}
function vSum(){const n=rows.length,rev=rows.reduce((a,r)=>a+r.total,0),ret=rows.filter(r=>r.ret).length,ch=rows.filter(r=>r.churn).length;
const custs=new Set(rows.map(r=>r.cid)).size;
const cm=stats(r=>r.cat,CATS),pm=stats(r=>r.pay,PAYS);
return `<div class="kpis">
<div class="kpi"><b>${fmt(n)}</b><span>รายการสั่งซื้อ</span></div>
<div class="kpi"><b>${custs}</b><span>ลูกค้า (รหัสไม่ซ้ำ)</span></div>
<div class="kpi"><b>฿${fmt(rev)}</b><span>ยอดขายรวม</span></div>
<div class="kpi"><b>฿${fmt(n?rev/n:0)}</b><span>ยอดเฉลี่ย/รายการ</span></div>
<div class="kpi"><b>${pct(n?ret/n:0)}</b><span>อัตราคืนสินค้า</span></div>
<div class="kpi"><b>${pct(n?ch/n:0)}</b><span>อัตราเลิกซื้อ (Churn)</span></div></div>
<div class="card"><h2>ยอดขายตามหมวดหมู่</h2>${bars(cm,CATS,"rev",v=>"฿"+fmt(v))}</div>
<div class="card"><h2>ช่องทางชำระเงิน (จำนวนรายการ)</h2>${bars(pm,PAYS,"n",v=>fmt(v)+" รายการ")}</div>`}
function vAge(){const keys=AGES.map(a=>a[2]),m=stats(r=>ag(r.age),keys);
const tc=(r)=>{const c=stats(x=>x.cat,CATS);return c};
const favs=keys.map(k=>{const c={};rows.filter(r=>ag(r.age)===k).forEach(r=>c[r.cat]=(c[r.cat]||0)+r.total);const e=Object.entries(c).sort((a,b)=>b[1]-a[1])[0];return e?e[0]:"-"});
const hr=topKey(m,keys,"rr"),hc=topKey(m,keys,"cr"),hs=topKey(m,keys,"avg");
return `<div class="card"><h2>พฤติกรรมการซื้อตามช่วงวัย</h2><div class="sc"><table><tr><th>ช่วงวัย</th><th>รายการ</th><th>ยอดรวม</th><th>เฉลี่ย/รายการ</th><th>คืนสินค้า</th><th>Churn</th><th>หมวดยอดสูงสุด</th></tr>
${keys.map((k,i)=>`<tr><td>${k}</td><td>${m[k].n}</td><td>฿${fmt(m[k].rev)}</td><td>฿${fmt(m[k].avg)}</td><td>${pct(m[k].rr)}</td><td>${pct(m[k].cr)}</td><td>${favs[i]}</td></tr>`).join("")}</table></div></div>
<div class="card"><h2>อัตราคืนสินค้า ตามช่วงวัย</h2>${bars(m,keys,"rr",pct,hr)}</div>
<div class="card"><h2>อัตรา Churn ตามช่วงวัย</h2>${bars(m,keys,"cr",pct,hc)}</div>
${hr?`<div class="ins">ช่วงวัย <b>${hr}</b> คืนสินค้าสูงสุด (${pct(m[hr].rr)}) · ช่วงวัย <b>${hc}</b> เลิกซื้อสูงสุด (${pct(m[hc].cr)}) · ช่วงวัย <b>${hs}</b> ใช้จ่ายต่อรายการสูงสุด (฿${fmt(m[hs].avg)})</div>`:""}`}
function vRet(){const keys=AGES.map(a=>a[2]),cm=stats(r=>r.cat,CATS),h=topKey(cm,CATS,"rr");
const ret=rows.filter(r=>r.ret),nr=rows.filter(r=>!r.ret);
const chR=ret.length?ret.filter(r=>r.churn).length/ret.length:0,chN=nr.length?nr.filter(r=>r.churn).length/nr.length:0;
const pm=stats(r=>r.pay,PAYS),hp=topKey(pm,PAYS,"rr");
const cell=(c,k)=>{const sub=rows.filter(r=>r.cat===c&&ag(r.age)===k),n=sub.length,v=n?sub.filter(r=>r.ret).length/n:0;
return `<td style="background:rgba(var(--bad),${Math.min(v*1.6,.85)});text-align:center" title="${n} รายการ">${n?pct(v):"–"}</td>`};
return `<div class="card"><h2>อัตราคืนสินค้า ตามหมวดหมู่</h2>${bars(cm,CATS,"rr",pct,h)}
${h?`<div class="ins">หมวด <b>${h}</b> มีอัตราคืนสูงสุด ${pct(cm[h].rr)} (${cm[h].ret}/${cm[h].n} รายการ)</div>`:""}</div>
<div class="card"><h2>Heatmap: หมวดหมู่ × ช่วงวัย (อัตราคืน)</h2><div class="sc"><table><tr><th>หมวด</th>${keys.map(k=>`<th style="text-align:center">${k}</th>`).join("")}</tr>
${CATS.map(c=>`<tr><td>${c}</td>${keys.map(k=>cell(c,k)).join("")}</tr>`).join("")}</table></div>
<div class="note">ยิ่งแดงเข้ม อัตราคืนยิ่งสูง · เลื่อนเมาส์/แตะเพื่อดูจำนวนรายการ (ช่องที่มีน้อยกว่า ~5 รายการอย่าด่วนสรุป)</div></div>
<div class="card"><h2>ปัจจัยที่เกี่ยวข้องกับการคืนสินค้า</h2>
<div class="ins">ลูกค้าที่เคยคืนสินค้ามี Churn <b>${pct(chR)}</b> เทียบกับ <b>${pct(chN)}</b> ในกลุ่มไม่เคยคืน</div>
${hp?`<div class="ins">ช่องทางชำระที่คืนสูงสุด: <b>${hp}</b> (${pct(pm[hp].rr)})</div>`:""}
<div class="note">ข้อมูลนี้บอกความสัมพันธ์ ไม่ใช่สาเหตุโดยตรง — การหาสาเหตุจริงควรเพิ่มฟิลด์ “เหตุผลการคืน” (ไซซ์ไม่พอดี, สินค้าไม่ตรงปก, ชำรุด ฯลฯ) ในอนาคต</div></div>`}
function vData(){const today=new Date().toISOString().slice(0,10);
return `<div class="card"><h2>เพิ่มรายการสั่งซื้อ</h2><div class="g">
<div><label>รหัสลูกค้า</label><input id="f_cid" placeholder="C1001"></div>
<div><label>อายุ</label><input id="f_age" type="number" min="10" max="100"></div>
<div><label>เพศ</label><select id="f_g"><option>หญิง</option><option>ชาย</option><option>ไม่ระบุ</option></select></div>
<div><label>วันที่ซื้อ</label><input id="f_d" type="date" value="${today}"></div>
<div><label>หมวดหมู่สินค้า</label><select id="f_c">${CATS.map(c=>`<option>${c}</option>`).join("")}</select></div>
<div><label>ราคา (฿)</label><input id="f_p" type="number" min="0" oninput="tot()"></div>
<div><label>จำนวน</label><input id="f_q" type="number" min="1" value="1" oninput="tot()"></div>
<div><label>ยอดซื้อรวม (฿)</label><input id="f_t" readonly></div>
<div><label>ช่องทางชำระเงิน</label><select id="f_pay">${PAYS.map(c=>`<option>${c}</option>`).join("")}</select></div>
<div><label>คืนสินค้า</label><select id="f_r"><option value="0">ไม่คืน</option><option value="1">คืนสินค้า</option></select></div>
<div><label>สถานะเลิกซื้อ</label><select id="f_ch"><option value="0">ยังซื้ออยู่</option><option value="1">เลิกซื้อ (Churn)</option></select></div></div>
<p><button class="btn" onclick="add()">บันทึก</button> <span id="msg" class="note"></span></p></div>
<div class="card"><h2>ประวัติการสั่งซื้อ (${rows.length} รายการ)</h2><div class="sc" style="max-height:420px;overflow-y:auto"><table><tr><th>วันที่</th><th>ลูกค้า</th><th>อายุ</th><th>เพศ</th><th>หมวด</th><th>ราคา</th><th>จำนวน</th><th>รวม</th><th>ชำระ</th><th>คืน</th><th>Churn</th><th></th></tr>
${rows.slice(0,200).map(r=>`<tr><td>${r.date}</td><td>${esc(r.cid)}</td><td>${r.age}</td><td>${r.gender}</td><td>${esc(r.cat)}</td><td>${fmt(r.price)}</td><td>${r.qty}</td><td>${fmt(r.total)}</td><td>${esc(r.pay)}</td><td><span class="pill ${r.ret?"y":"n"}">${r.ret?"คืน":"ไม่คืน"}</span></td><td><span class="pill ${r.churn?"y":"n"}">${r.churn?"เลิก":"ซื้ออยู่"}</span></td><td><button class="x" onclick="del(${r.id})" title="ลบ">✕</button></td></tr>`).join("")}</table></div>
<p><button class="btn d" onclick="reset()">${confirmReset?"กดอีกครั้งเพื่อยืนยัน: ล้างทั้งหมดและโหลดข้อมูลตัวอย่าง":"รีเซ็ตเป็นข้อมูลตัวอย่าง"}</button></p>
<div class="note">ข้อมูลตัวอย่างเป็นข้อมูลจำลอง · ข้อมูลที่เพิ่มถูกเก็บในเบราว์เซอร์ของคุณเท่านั้น (ไม่แชร์ระหว่างอุปกรณ์)</div></div>`}
function tot(){const p=+document.getElementById("f_p").value||0,q=+document.getElementById("f_q").value||0;document.getElementById("f_t").value=p*q}
function add(){const g=i=>document.getElementById(i).value,m=document.getElementById("msg");
const cid=g("f_cid").trim(),age=+g("f_age"),price=+g("f_p"),qty=+g("f_q");
if(!cid||!age||!price||!qty||!g("f_d")){m.textContent="กรุณากรอกรหัสลูกค้า อายุ วันที่ ราคา และจำนวนให้ครบ";return}
rows.unshift({id:Date.now(),cid,age,gender:g("f_g"),date:g("f_d"),cat:g("f_c"),price,qty,total:price*qty,pay:g("f_pay"),ret:g("f_r")==="1",churn:g("f_ch")==="1"});
rows.sort((a,b)=>a.date<b.date?1:-1);save();render()}
function del(id){rows=rows.filter(r=>r.id!==id);save();render()}
function reset(){if(!confirmReset){confirmReset=true;render();return}confirmReset=false;rows=seed();save();render()}
const AK='auth-v1',SK='sess-v1',gv=i=>document.getElementById(i).value;
let auth=null,user=null,lmsg='',lu='',rc=false;
function loadAuth(){try{auth=JSON.parse(localStorage.getItem(AK))}catch(e){auth=null}try{user=sessionStorage.getItem(SK)}catch(e){user=null}}
async function hsh(p,s){const d=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s+':'+p));return Array.from(new Uint8Array(d)).map(x=>x.toString(16).padStart(2,'0')).join('')}
function startSess(u){user=u;lmsg='';rc=false;try{sessionStorage.setItem(SK,u)}catch(e){}render()}
function logout(){user=null;lu='';try{sessionStorage.removeItem(SK)}catch(e){}render()}
function ek(e){if(e.key==='Enter')doLogin()}
function rstAuth(){if(!rc){rc=true;lmsg='กดรีเซ็ตอีกครั้งเพื่อยืนยัน (ลบบัญชีที่ตั้งไว้ ข้อมูลสั่งซื้อไม่ถูกลบ)';render();return}rc=false;auth=null;lmsg='';try{localStorage.removeItem(AK)}catch(e){}render()}
async function doLogin(){const u=gv('l_u').trim(),p=gv('l_p');lu=u;
 if(!u||!p){lmsg='กรุณากรอกชื่อผู้ใช้และรหัสผ่าน';return render()}
 try{
  if(!auth||!auth.users||!auth.users.length){
   if(p.length<6){lmsg='รหัสผ่านต้องมีอย่างน้อย 6 ตัวอักษร';return render()}
   if(p!==gv('l_p2')){lmsg='รหัสผ่านทั้งสองช่องไม่ตรงกัน';return render()}
   const s=Math.random().toString(36).slice(2)+Date.now().toString(36);
   auth={users:[{u,s,h:await hsh(p,s)}]};
   try{localStorage.setItem(AK,JSON.stringify(auth))}catch(e){}
   startSess(u)
  }else{
   const r=auth.users.find(x=>x.u===u);
   if(r&&r.h===await hsh(p,r.s))startSess(u);else{lmsg='ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง';render()}
  }
 }catch(e){lmsg='เบราว์เซอร์นี้ไม่รองรับการเข้ารหัสรหัสผ่าน';render()}}
function vLogin(){const first=!auth||!auth.users||!auth.users.length;
return `<div class='lg card'><h2>${first?'ตั้งค่าบัญชีผู้ดูแลระบบครั้งแรก':'🔐 เข้าสู่ระบบ'}</h2>
<div class='note' style='margin-bottom:10px'>${first?'สร้างชื่อผู้ใช้และรหัสผ่านสำหรับเข้าระบบ':'กรอกชื่อผู้ใช้และรหัสผ่านเพื่อดูข้อมูล'}</div>
<label>ชื่อผู้ใช้</label><input id='l_u' value='${esc(lu)}' autocomplete='username' onkeydown='ek(event)'>
<label style='margin-top:8px'>รหัสผ่าน</label><input id='l_p' type='password' autocomplete='${first?'new-password':'current-password'}' onkeydown='ek(event)'>
${first?`<label style='margin-top:8px'>ยืนยันรหัสผ่าน</label><input id='l_p2' type='password' autocomplete='new-password' onkeydown='ek(event)'>`:''}
${lmsg?`<div class='err'>${esc(lmsg)}</div>`:''}
<p><button class='btn' style='width:100%' onclick='doLogin()'>${first?'สร้างบัญชีและเข้าสู่ระบบ':'เข้าสู่ระบบ'}</button></p>
${first?'':`<p><button class='lnk' onclick='rstAuth()'>ลืมรหัสผ่าน? รีเซ็ตบัญชี</button></p>`}
<div class='note'>หมายเหตุ: บัญชีนี้เก็บในเบราว์เซอร์ของเครื่องนี้ เหมาะกับการกันคนทั่วไปไม่ให้เปิดดูเฉยๆ แต่ไม่ใช่ระบบความปลอดภัยระดับเซิร์ฟเวอร์</div></div>`}
function render(){const b=document.getElementById('bar');
 if(!user){b.innerHTML='';document.getElementById('tabs').innerHTML='';document.getElementById('app').innerHTML=vLogin();return}
 b.innerHTML=`<span class='av'>🛍️</span><span>${esc(user)}</span><button class='btn s' onclick='logout()'>ออกจากระบบ</button>`;renderMain()}
function renderMain(){document.getElementById("tabs").innerHTML=TABS.map(t=>`<button class="${t[0]===tab?"on":""}" onclick="go('${t[0]}')">${t[1]}</button>`).join("");
document.getElementById("app").innerHTML={sum:vSum,age:vAge,ret:vRet,data:vData}[tab]()}
function go(t){tab=t;confirmReset=false;render()}
loadAuth();load();render();
</script>
</body>
</html>
