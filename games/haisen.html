<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>配線略図ゲーム</title>
<meta name="claude:search" content="鉄道の配線略図を作るパズル風エディタ。線路、ホーム、駅、信号を描き、ポイントを切り替えて列車を走らせる。複数路線、ズーム、ショートカット、3スロットとオートセーブ対応。旧版データ互換。">
<style>
:root{--bg:#f4f1ea;--paper:#f4f1ea;--fg:#222;--muted:#666;--grid:#d8d3c7;--panel:#fff;--bd:#bbb;--ac:#1a6fc4;--ac2:#e3edf8;--pt:#e08a00;--ok:#1b8a3a;--ng:#c33;--plat:#1a6fc4;--shadow:none;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1c1d20;--paper:#1c1d20;--fg:#eee;--muted:#aaa;--grid:#34363b;--panel:#2a2c31;--bd:#555;--ac:#5aa8ff;--ac2:#22364d;--pt:#ffb23d;--ok:#5fd17f;--ng:#ff7a7a;--plat:#5aa8ff}}
:root[data-theme="dark"]{--bg:#1c1d20;--paper:#1c1d20;--fg:#eee;--muted:#aaa;--grid:#34363b;--panel:#2a2c31;--bd:#555;--ac:#5aa8ff;--ac2:#22364d;--pt:#ffb23d;--ok:#5fd17f;--ng:#ff7a7a;--plat:#5aa8ff}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif;padding:8px}
.app{display:flex;gap:8px;align-items:stretch;height:calc(100dvh - 16px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px))}
.side{flex:0 0 8em;display:flex;flex-direction:column;gap:4px;overflow-y:auto}
.side h4{margin:8px 0 0;font-size:12px;opacity:.7}
.tools{display:contents}
.main{flex:1;min-width:0;min-height:0;display:flex;flex-direction:column}
button,select,input,textarea{font:inherit;font-size:13px;color:var(--fg);background:var(--panel);border:1px solid var(--bd);border-radius:6px;padding:6px 6px}
button{cursor:pointer}
button:disabled{opacity:.4;cursor:default}
.side button,.side select{width:100%;text-align:left}
button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
input[type=text]{width:100%}
.speed{display:flex;gap:3px}
.speed button{flex:1;width:auto;text-align:center;padding:6px 2px}
#clock{font-size:20px;text-align:center;font-variant-numeric:tabular-nums}
#passed{text-align:center;opacity:.7}
small{opacity:.7}
textarea{width:100%;height:3.5em;margin-top:6px;font-size:12px;display:none}
.canvasWrap{position:relative;flex:1;min-height:0}
#sc{position:absolute;inset:0;overflow:auto;border:1px solid var(--bd)}
svg{background:var(--bg);touch-action:none;display:block;cursor:crosshair}
body[data-tool="pan"] svg{cursor:grab}
body[data-tool="pan"] svg:active{cursor:grabbing}
body[data-tool="sel"] svg{cursor:default}
.zoomBar{position:absolute;top:8px;right:20px;display:flex;align-items:center;gap:3px;background:var(--panel);border:1px solid var(--bd);border-radius:6px;padding:3px}
.zoomBar button{padding:4px 8px}
.zoomBar span{font-size:12px;min-width:3.2em;text-align:center;font-variant-numeric:tabular-nums}
.selBar{position:absolute;top:8px;left:8px;display:flex;align-items:center;gap:6px;background:var(--panel);border:1px solid var(--pt);border-radius:6px;padding:3px 6px;font-size:12.5px}
.selBar[hidden]{display:none}
.selBar button{padding:4px 8px}
.statusBar{display:flex;gap:12px;align-items:baseline;font-size:12px;margin-top:4px;min-height:1.5em}
#hint{font-weight:bold;opacity:.8}
#msg{opacity:.8}
.ok{color:var(--ok)}.ng{color:var(--ng)}
dialog{border:1px solid var(--bd);border-radius:6px;background:var(--panel);color:var(--fg);max-width:min(560px,92vw);padding:16px}
dialog::backdrop{background:rgba(0,0,0,.4)}
dialog h2{margin:0 0 10px;font-size:17px}
dialog table{border-collapse:collapse;font-size:13px;line-height:1.5}
dialog td{padding:3px 14px 3px 0;vertical-align:top}
dialog kbd{font:11px ui-monospace,monospace;border:1px solid var(--bd);border-radius:4px;padding:1px 4px}
#nm{border-color:var(--ac)}
.topBar{display:flex;align-items:center;gap:14px;flex-wrap:wrap;background:var(--panel);border:1px solid var(--bd);border-radius:6px;padding:6px 14px;margin-bottom:6px}
#dateEl{font-size:15px;font-weight:bold;white-space:nowrap}
.topBar #clock{font-size:20px;font-weight:bold}
.topBar #passed{white-space:nowrap}
.topBar .speed{margin-left:auto}
.topBar .speed button{flex:none;min-width:44px;min-height:36px;padding:6px 10px;touch-action:manipulation}
@media (max-width:640px){.topBar{gap:8px;padding:5px 10px}#dateEl{font-size:13px}.topBar #clock{font-size:17px}}
.tutCard{position:fixed;left:calc(8em + 18px);top:calc(64px + env(safe-area-inset-top,0px));z-index:999;pointer-events:auto;touch-action:manipulation;width:min(370px,calc(100vw - 8em - 44px));background:var(--panel);color:var(--fg);border:2px solid var(--ac);border-radius:12px;padding:14px 16px;box-shadow:0 12px 32px rgba(0,0,0,.28)}
.tutCard[hidden]{display:none}
.tutCard h3{margin:0 0 6px;font-size:16px}
.tutCard p{margin:0;font-size:13.5px;line-height:1.65}
.tutProg{height:6px;background:var(--ac2);border-radius:99px;margin:0 0 10px;overflow:hidden}
.tutProg i{display:block;height:100%;background:var(--ac);border-radius:99px;transition:width .3s}
.tutStep{font-size:11px;opacity:.65;margin:0 0 4px;letter-spacing:.08em}
.tutBtns{display:flex;gap:6px;justify-content:flex-end;margin-top:12px}
.tutBtns .tutMain{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:bold;padding:12px 22px}
.tutBtns button{padding:12px 18px;min-height:48px;min-width:96px;font-size:15px;touch-action:manipulation;cursor:pointer}
.tutDone{color:var(--ok);font-weight:bold}
.tut-hl{outline:3px solid var(--pt)!important;outline-offset:2px;animation:tutPulse 1s ease-in-out infinite alternate}
@keyframes tutPulse{from{outline-color:var(--pt)}to{outline-color:var(--ac)}}
@media (max-width:640px){.tutCard{left:calc(8em + 10px);right:8px;width:auto;top:calc(58px + env(safe-area-inset-top,0px));padding:12px 14px}.tutCard p{font-size:13px}.tutBtns button{flex:1}}
#tutBtn{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:bold;min-height:44px;font-size:14px;touch-action:manipulation}

.psel{display:flex;gap:4px;align-items:center;margin:6px 0 2px;font-size:12px;color:var(--muted)}.psel button{flex:1;padding:7px 2px;border:1px solid var(--bd);border-radius:7px;background:var(--panel);color:var(--fg);font-size:12px;cursor:pointer}.psel button.on{background:var(--ac);color:#fff;border-color:var(--ac)}</style>
</head>
<body>
<div class="app">
<aside class="side">
 <button id="tutBtn" title="操作しながら覚えるチュートリアル">チュートリアル</button>
 <h4>路線</h4>
 <select id="route_s" aria-label="路線を選ぶ"></select>
 <input type="text" id="rname" placeholder="路線名" aria-label="路線名">
 <button id="radd" title="新しい路線を追加">＋ 追加</button><button id="rren">名前変更</button><button id="rdel" class="danger">削除</button>
 <h4>線路</h4><div id="tLine" class="tools"></div>
 <h4>駅・設備</h4><div id="tFac" class="tools"></div><div class="psel"><span>ホームの白線</span><button data-ps="a">自動</button><button data-ps="t">上のみ</button><button data-ps="b">下のみ</button><button data-ps="tb">両方</button></div>
 <h4>編集</h4><div id="tEdit" class="tools"></div>
 <h4>連絡先（他路線へ）</h4><select id="link_s"></select>
 <h4>運転</h4><div id="tDrive" class="tools"></div>
 <button id="run" title="列車を走らせる／止める (Space)">▶ 走らせる</button>
 <button id="autoPt" class="on" title="列車が分岐を通過するたび、ポイントを次の進路へ自動で切り替える" aria-pressed="true">自動ポイント</button>
  <h4>セーブ</h4>
 <select id="slot" aria-label="セーブスロット"><option value="1">スロット1</option><option value="2">スロット2</option><option value="3">スロット3</option></select>
 <button id="save">セーブ</button><button id="load">ロード</button>
 <button id="undo" title="元に戻す (Ctrl+Z)">元に戻す</button><button id="redo" title="やり直し (Ctrl+Y)">やり直し</button>
 <button id="clr" class="danger">この路線を全消去</button>
 <button id="sample">サンプル配線を置く</button>
 <button id="exp">書き出し</button><button id="imp">読み込み</button>
 <button id="dl">ファイル保存</button><button id="up">ファイル読込</button>
 <textarea id="io" placeholder="書き出したデータを貼り付けて「読み込み」で復元できます。"></textarea>
 <h4>表示</h4>
 <button id="themeBtn" title="表示テーマを切り替える">◐ 自動</button><button id="helpBtn" title="使い方 (?)">? 使い方</button>
</aside>
<main class="main">
 <div class="topBar"><span id="dateEl"></span><span id="clock">05:00</span><small id="passed">駅・ホーム通過 0回</small><div class="speed" role="group" aria-label="速度"><button data-sp="0" title="一時停止">⏸</button><button data-sp="1" class="on">×1</button><button data-sp="2">×2</button><button data-sp="4">×4</button><button data-sp="8">×8</button></div></div>
 <div class="canvasWrap">
  <div id="sc"><svg id="cv" viewBox="0 0 3600 900" aria-label="配線図キャンバス"></svg></div>
  <div class="zoomBar" role="group" aria-label="表示倍率">
   <button id="zoomOut" title="縮小 (-)">−</button><span id="zoomLabel">75%</span><button id="zoomIn" title="拡大 (+)">＋</button><button id="zoomFit" title="配線全体を表示 (0)">全体</button>
  </div>
  <div class="selBar" id="selBar" hidden><span id="selInfo"></span><button id="selDup">複製</button><button id="selDel" class="danger">削除</button></div>
 </div>
 <div class="statusBar"><span id="hint"></span><span id="msg" aria-live="polite">変更は自動保存されます。</span><span id="stat" hidden></span></div>
</main>
</div>
<dialog id="helpDlg">
 <h2>使い方</h2>
 <table>
  <tr><td><b>線路を引く</b></td><td>単線・複線・複々線を選び、ドラッグするか2回クリック。水平・垂直・45°に吸着します。引いている間、長さ（マス数）が表示されます。</td></tr>
  <tr><td><b>駅・ホーム</b></td><td>駅はドラッグで範囲を囲んで名前を入力。ホームはドラッグで範囲を囲んで配置します（まっすぐ引くと線路沿い）。駅の枠と重なると枠の中に収まります。白線は「自動」がデフォルトで、線路のある側だけに付きます（左欄で上のみ／下のみ／両方にも変更でき、置いたホームの上半分／下半分をクリックしても付け外しできます）。</td></tr>
  <tr><td><b>列車</b></td><td>「列車の始点」を線路上に置き（もう一度クリックで向き変更）、左欄の「▶ 走らせる」。ポイントは自動で切り替わり、分岐を通過するたび次の進路になります（その下の「自動ポイント」でOFFにでき、手動切替もできます）。日付・時刻・速度（⏸／×1〜×8）は画面上部のバーにあります。</td></tr>
  <tr><td><b>画面移動・拡大</b></td><td>「移動」ツール、Shift＋ドラッグ、中ボタンドラッグ。拡大縮小は二本指のピンチ、右上のボタン、Ctrl＋ホイール、「全体」で配線全体を表示。</td></tr>
  <tr><td><b>消しゴム</b></td><td>一マスずつ消えます。長い線路もクリックした1マスだけが消えて、ドラッグでなぞった分だけ消えます。赤く表示された部分が消える場所です。</td></tr>
  <tr><td><b>選択</b></td><td>ドラッグで範囲選択し、範囲内をドラッグで移動。矢印キーで微調整、<kbd>Ctrl</kbd>+<kbd>C</kbd>/<kbd>V</kbd> でコピー・貼り付け、<kbd>Delete</kbd> で削除。</td></tr>
  <tr><td><b>ショートカット</b></td><td><kbd>1</kbd> 単線／<kbd>2</kbd> 複線／<kbd>3</kbd> 複々線／<kbd>4</kbd> ホーム／<kbd>5</kbd> 駅／<kbd>6</kbd> 信号／<kbd>7</kbd> 行き止まり／<kbd>8</kbd> 柵／<kbd>9</kbd> 進行方向／<kbd>T</kbd> 文字／<kbd>V</kbd> 選択／<kbd>H</kbd> 移動／<kbd>E</kbd> 消しゴム／<kbd>L</kbd> 他路線へ／<kbd>P</kbd> ポイント／<kbd>S</kbd> 列車の始点／<kbd>Space</kbd> 走行・停止／<kbd>+</kbd><kbd>-</kbd> ズーム／<kbd>0</kbd> 全体表示／<kbd>Ctrl</kbd>+<kbd>Z</kbd> 元に戻す／<kbd>Ctrl</kbd>+<kbd>Y</kbd> やり直し／<kbd>Ctrl</kbd>+<kbd>A</kbd> 全選択／<kbd>Ctrl</kbd>+<kbd>C</kbd> コピー／<kbd>Ctrl</kbd>+<kbd>X</kbd> 切り取り／<kbd>Ctrl</kbd>+<kbd>V</kbd> 貼り付け／<kbd>Ctrl</kbd>+<kbd>D</kbd> 複製／<kbd>Ctrl</kbd>+<kbd>S</kbd> 保存／<kbd>Esc</kbd> 取消／<kbd>?</kbd> この画面</td></tr>
 </table>
 <p style="text-align:right;margin:14px 0 0"><button id="helpClose">閉じる</button></p>
</dialog>

<div class="tutCard" id="tutCard" hidden role="dialog" aria-label="チュートリアル">
 <div class="tutProg"><i id="tutBar" style="width:0%"></i></div>
 <p class="tutStep" id="tutStep"></p>
 <h3 id="tutTitle"></h3>
 <p id="tutText"></p>
 <div class="tutBtns">
  <button id="tutEnd">終了</button>
  <button id="tutNext" class="tutMain">次へ</button>
 </div>
</div>
<input type="file" id="fileIn" accept=".json,.txt" hidden>

<script>
const G=30,NS="http://www.w3.org/2000/svg",SP=3;let W=120,H=30,VW=W*G,VH=H*G,dragFrom=null,blk=new Set();
let sel=new Set(),mv=null,routes=[{id:1,name:"路線1",items:[],start:null,pts:{}}],ri=0,nid=2;
const cv=document.getElementById("cv"),$=id=>document.getElementById(id),msg=$("msg");
const K=(x,y)=>x+","+y,P=k=>k.split(",").map(Number);
let items=[],tool="pan",st0=null,cur=null,hist=[],start=null,pts={},adj,nb=new Map(),platAt=new Map(),nPlat=0;
let run=false,tr=null,last=0,passed=0;
const TOOLS=[
["line","単線","─","tLine","単線：ドラッグ、または2回クリックで引く","1"],
["line2","複線","═","tLine","複線：平行な2本を一度に引く","2"],
["line3","複々線","☰","tLine","複々線：平行な4本を一度に引く","3"],
["plat","ホーム","▭","tFac","ホーム：ドラッグで範囲を囲んで配置（まっすぐ引くと線路沿いのホーム）","4"],
["stn","駅","▣","tFac","駅：ドラッグで範囲を囲み、名前を入力","5"],
["sig","信号","◉","tFac","信号：線路のそばをクリックして置く","6"],
["bump","行き止まり","⊣","tFac","行き止まり印：線路の端をクリック","7"],
["fence","柵","╪","tFac","柵：ドラッグで引く（ホームの端に引くと白線の位置に付き、その側は乗れなくなる）","8"],
["dir","進行方向","➤","tFac","進行方向：線路をクリックするたび 一方向→逆方向→両方向→なし","9"],
["text","文字","あ","tFac","文字：置きたい場所をクリックして入力","T"],
["sel","選択","⬚","tEdit","選択：ドラッグで範囲選択、範囲内をドラッグで移動","V"],
["pan","移動","✥","tEdit","移動：ドラッグで画面を動かす（Shift＋ドラッグでも可）","H"],
["erase","消しゴム","⌫","tEdit","消しゴム：一マスずつ消す。ドラッグでなぞった分だけ消える","E"],
["link","他路線へ","⇥","tEdit","他路線へ：連絡先を選んで線路の端をクリック。端に接して波線二本と路線名が出て、印をクリックでその路線へ移動","L"],
["pt","ポイント","⇶","tDrive","ポイント切替：分岐点をクリックして進路を切り替える（自動ポイントONなら通過ごとに自動切替）","P"],
["start","列車の始点","▶","tDrive","列車の始点：線路上をクリック。もう一度クリックで向き変更","S"]];
TOOLS.forEach(([k,n,ic,grp,hint,key])=>{const b=document.createElement("button");
 b.innerHTML=n+(key?' <small style="opacity:.55">'+key+'</small>':'');
 b.dataset.k=k;b.title=hint+(key?" ("+key+")":"");
 b.onclick=()=>setTool(tool===k?"sel":k);$(grp).appendChild(b)});
function setTool(k){tool=k;st0=null;dragFrom=null;mark();draw()}
function mark(){document.querySelectorAll("[data-k]").forEach(b=>{const on=b.dataset.k===tool;b.classList.toggle("on",on);b.setAttribute("aria-pressed",on)});
 document.body.dataset.tool=tool;const t=TOOLS.find(t=>t[0]===tool);$("hint").textContent=t?t[4]:""}
function ls(op,k,v){try{if(op==="g")return localStorage.getItem(k);localStorage.setItem(k,v)}catch(e){return null}}
const bit=k=>platAt.has(k)?1<<platAt.get(k):0;
const pc=m=>{let n=0;while(m){n+=m&1;m>>=1}return n};
function build(){adj=new Map();platAt=new Map();blk=new Set();let pi=0;
 const add=(a,b)=>{if(!adj.has(a))adj.set(a,new Set());adj.get(a).add(b)};
 items.forEach(it=>{if(it.t!=="line"&&it.t!=="plat")return;
  const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1),n=Math.max(Math.abs(it.x2-it.x1),Math.abs(it.y2-it.y1));
  let x=it.x1,y=it.y1;
  for(let i=0;i<=n;i++){
   if(it.t==="line"&&i<n){const a=K(x,y),b=K(x+dx,y+dy);add(a,b);add(b,a);if(it.d===1)blk.add(b+">"+a);else if(it.d===-1)blk.add(a+">"+b)}
   if(it.t==="plat"){const w=(it.w===undefined||it.w==="a")?autoItemW(it):it.w;if(w&1)platAt.set(K(x,y),pi);if(w&2)platAt.set(K(x+dy,y-dx),pi)}
   x+=dx;y+=dy}
  if(it.t==="plat")pi++});
 buildPlatJudgement();nb=new Map();
 adj.forEach((s,k)=>{const[x,y]=P(k);nb.set(k,[...s].sort((a,b)=>{const A=P(a),B=P(b);return Math.atan2(A[1]-y,A[0]-x)-Math.atan2(B[1]-y,B[0]-x)}))});
 if(start){const l=nb.get(K(start.x,start.y));if(!l)start=null;else start.d%=l.length}}
function dotv(c,p,n){const[cx,cy]=P(c),[px,py]=P(p),[nx,ny]=P(n);const ix=cx-px,iy=cy-py,ox=nx-cx,oy=ny-cy;return(ix*ox+iy*oy)/(Math.hypot(ix,iy)*Math.hypot(ox,oy))}
const fwd=(c,p)=>(nb.get(c)||[]).filter(n=>n!==p&&!blk.has(c+">"+n)&&dotv(c,p,n)>0.7);
function pick(c,p){const f=fwd(c,p);if(!f.length)return null;const ch=(nb.get(c)||[])[pts[c]|0];
 if(f.includes(ch))return ch;return f.reduce((a,b)=>dotv(c,p,a)>=dotv(c,p,b)?a:b)}
const isSeg=t=>t==="plat"||t==="fence"||t.startsWith("line");
const ax=(a,b)=>Math.abs(b.x-a.x)>=Math.abs(b.y-a.y)?{x:b.x,y:a.y}:{x:a.x,y:b.y};
const inStn=k=>{const[x,y]=P(k);return items.some(it=>it.t==="stn"&&x>=it.x1&&x<=it.x2&&y>=it.y1&&y<=it.y2)};
function commitStn0(p){if(p.x!==st0.x&&p.y!==st0.y){push();const it={t:"stn",x1:Math.min(st0.x,p.x),y1:Math.min(st0.y,p.y),x2:Math.max(st0.x,p.x),y2:Math.max(st0.y,p.y),s:""};items.push(it);askName(v=>{if(v){it.s=v;commit()}})}st0=null;dragFrom=null;commit()}
const fin=p=>tool==="stn"?commitStn(p):tool==="plat"?commitPlat(p):commitSeg(p);
function arrows(){items.forEach(it=>{if(it.t!=="line"||!it.d)return;
 const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1),n=Math.max(Math.abs(it.x2-it.x1),Math.abs(it.y2-it.y1)),a0=Math.atan2(dy,dx)*180/Math.PI,L=Math.hypot(dx,dy)||1;
 const ds=it.d===2?[[0,-5],[180,5]]:[[it.d<0?180:0,0]];
 for(let i=0;i<n;i+=2)ds.forEach(([r,o])=>{const cx=(it.x1+dx*(i+.5))*G-dy/L*o,cy=(it.y1+dy*(i+.5))*G+dx/L*o;
  el("path",{d:"M7 0L-5 -5L-2 0L-5 5Z",fill:"var(--pt)",transform:"translate("+cx+","+cy+") rotate("+(a0+r)+")"})})})}
function bbU(l){const b={x1:1e9,y1:1e9,x2:-1e9,y2:-1e9};l.forEach(it=>{const a=it.x1!==undefined?[Math.min(it.x1,it.x2),Math.min(it.y1,it.y2),Math.max(it.x1,it.x2),Math.max(it.y1,it.y2)]:[it.x,it.y,it.x,it.y];
 b.x1=Math.min(b.x1,a[0]);b.y1=Math.min(b.y1,a[1]);b.x2=Math.max(b.x2,a[2]);b.y2=Math.max(b.y2,a[3])});return b}
function selBox(){const sl=items.filter(it=>sel.has(it));if(!sl.length)return;const b=bbU(sl);
 el("rect",{x:b.x1*G-10,y:b.y1*G-26,width:(b.x2-b.x1)*G+20,height:(b.y2-b.y1)*G+36,fill:"none",stroke:"var(--pt)","stroke-width":2,"stroke-dasharray":"6 4"})}
function shift(it,dx,dy){if(it.x1!==undefined){it.x1+=dx;it.x2+=dx;it.y1+=dy;it.y2+=dy}else{it.x+=dx;it.y+=dy}}
cv.addEventListener("pointermove",e=>{if(pinchOn||!mv)return;const p=snap(e),dx=p.x-mv.l.x,dy=p.y-mv.l.y;if(!dx&&!dy)return;
 items.forEach(it=>{if(sel.has(it))shift(it,dx,dy)});if(mv.s&&start){start.x+=dx;start.y+=dy}mv.l=p;build();draw()});
cv.addEventListener("pointerup",e=>{if(tool!=="sel"&&tool)return;
 if(mv){mv=null;commit();return}
 if(!st0)return;const p=snap(e),r={x1:Math.min(st0.x,p.x),y1:Math.min(st0.y,p.y),x2:Math.max(st0.x,p.x),y2:Math.max(st0.y,p.y)};
 sel=new Set(items.filter(it=>{const b=bbU([it]);return b.x2>=r.x1&&b.x1<=r.x2&&b.y2>=r.y1&&b.y1<=r.y2}));st0=null;dragFrom=null;draw()});
function saveR(){const r=routes[ri];r.items=items;r.start=start;r.pts=pts}
function switchRoute(i){saveR();ri=i;const r=routes[i];items=r.items||[];start=r.start||null;pts=r.pts||{};hist=[];rs=[];sel=new Set();st0=null;build();refreshR();draw()}
function refreshR(){const rs=$("route_s"),ls_=$("link_s"),pv=ls_.value;rs.innerHTML="";ls_.innerHTML="";
 routes.forEach((r,i)=>{const o=document.createElement("option");o.value=i;o.textContent=r.name;rs.appendChild(o);
  if(i!==ri){const q=document.createElement("option");q.value=r.id;q.textContent="→ "+r.name;ls_.appendChild(q)}});
 rs.value=ri;if(!ls_.options.length){const q=document.createElement("option");q.value="";q.textContent="（他の路線なし）";ls_.appendChild(q)}else if(pv)ls_.value=pv}
function transfer(lk){const ti=routes.findIndex(r=>r.id===lk.to);if(ti<0)return 0;const from=routes[ri].id;
 switchRoute(ti);const bk=items.find(it=>it.t==="link"&&it.to===from);
 const node=bk?K(bk.x,bk.y):(start?K(start.x,start.y):null),l=node&&nb.get(node);
 if(!l){stop();msg.textContent="路線「"+routes[ti].name+"」に受け入れ先の線路がありません。";return 2}
 tr={a:node,b:l[0],t:0,in:false};msg.textContent="路線「"+routes[ti].name+"」へ進入";return 1}
$("route_s").onchange=()=>{stop();switchRoute(+$("route_s").value);ls("s","haisen-auto",data())};
$("radd").onclick=()=>{const nm=$("rname").value.trim()||"路線"+(routes.length+1);saveR();routes.push({id:nid++,name:nm,items:[],start:null,pts:{}});stop();switchRoute(routes.length-1);$("rname").value="";ls("s","haisen-auto",data())};
$("rren").onclick=()=>{const nm=$("rname").value.trim();if(!nm){msg.textContent="新しい路線名を入力欄に書いてから押してください。";return}routes[ri].name=nm;$("rname").value="";refreshR();draw();ls("s","haisen-auto",data())};
let delArm=0;
$("rdel").onclick=()=>{if(routes.length<2){msg.textContent="最後の1路線は削除できません。";return}
 if(Date.now()-delArm>3000){delArm=Date.now();msg.textContent="もう一度押すと路線「"+routes[ri].name+"」を削除します。";return}
 delArm=0;stop();const id=routes[ri].id;routes.splice(ri,1);routes.forEach(r=>{r.items=(r.items||[]).filter(it=>!(it.t==="link"&&it.to===id))});
 ri=Math.min(ri,routes.length-1);const r=routes[ri];items=r.items;start=r.start||null;pts=r.pts||{};hist=[];rs=[];sel=new Set();build();refreshR();draw();ls("s","haisen-auto",data())};
const nTr=()=>tool==="line2"?2:tool==="line3"?4:1;
function segs(a,b,n){const q=tool==="fence"?ax(a,b):dir(a,b),dx=Math.sign(q.x-a.x),dy=Math.sign(q.y-a.y),o=dx&&!dy?[0,1]:[1,0],r=[];
 for(let i=0;i<n;i++)r.push([a.x+o[0]*i,a.y+o[1]*i,q.x+o[0]*i,q.y+o[1]*i]);return r}
function commitSeg(p){const q=tool==="fence"?ax(st0,p):dir(st0,p);
 if(q.x!==st0.x||q.y!==st0.y){push();segs(st0,p,nTr()).forEach(g=>items.push({t:tool==="plat"?"plat":tool==="fence"?"fence":"line",x1:g[0],y1:g[1],x2:g[2],y2:g[3],...(tool==="plat"?{w:platWFor(Math.sign(g[2]-g[0]),Math.sign(g[3]-g[1]))}:{})}))}
 st0=null;dragFrom=null;commit()}
const sc=$("sc");let zoom=.75,panSt=null,eraseOn=false,curRaw=null,erasePushed=false,lastEraseQ=null;
function resize(){cv.style.width=VW*zoom+"px";cv.style.height=VH*zoom+"px";cv.setAttribute("viewBox","0 0 "+VW+" "+VH);$("zoomLabel").textContent=Math.round(zoom*100)+"%"}
function setZoom(z,cx,cy){const r=sc.getBoundingClientRect();if(cx===undefined){cx=r.width/2;cy=r.height/2}
 const px=(sc.scrollLeft+cx)/zoom,py=(sc.scrollTop+cy)/zoom;zoom=Math.max(.25,Math.min(2.5,z));resize();
 sc.scrollLeft=px*zoom-cx;sc.scrollTop=py*zoom-cy}
function fitZoom(){const cw=sc.clientWidth,ch=sc.clientHeight;if(cw<50||ch<50)return;
 let b=items.length?bbU(items):{x1:0,y1:0,x2:26,y2:17};
 if(start){b.x1=Math.min(b.x1,start.x);b.y1=Math.min(b.y1,start.y);b.x2=Math.max(b.x2,start.x);b.y2=Math.max(b.y2,start.y)}
 const w=Math.max(8,b.x2-b.x1+4),h=Math.max(6,b.y2-b.y1+4);
 zoom=Math.max(.25,Math.min(1.6,cw/(w*G),ch/(h*G)));resize();
 sc.scrollLeft=Math.max(0,(b.x1-2)*G*zoom);sc.scrollTop=Math.max(0,(b.y1-2)*G*zoom)}
$("zoomIn").onclick=()=>setZoom(zoom*1.25);
$("zoomOut").onclick=()=>setZoom(zoom/1.25);
$("zoomFit").onclick=fitZoom;
sc.addEventListener("wheel",e=>{if(!(e.ctrlKey||e.metaKey))return;e.preventDefault();
 const r=sc.getBoundingClientRect();setZoom(zoom*(e.deltaY<0?1.12:1/1.12),e.clientX-r.left,e.clientY-r.top)},{passive:false});
cv.addEventListener("pointermove",e=>{if(pinchOn)return;if(panSt){sc.scrollLeft=panSt.l-(e.clientX-panSt.x);sc.scrollTop=panSt.t-(e.clientY-panSt.y)}});
cv.addEventListener("pointerup",()=>{panSt=null;eraseOn=false;lastEraseQ=null});
cv.addEventListener("pointerup",e=>{if(!st0||!dragFrom||(!isSeg(tool)&&tool!=="stn"))return;const p=snap(e);
 if(p.x!==dragFrom.x||p.y!==dragFrom.y)fin(p);else dragFrom=null});
function el(n,a){const e=document.createElementNS(NS,n);for(const k in a)e.setAttribute(k,a[k]);cv.appendChild(e);return e}
function snap(e){const r=cv.getBoundingClientRect(),s=VW/r.width;
 return{x:Math.max(0,Math.min(W,Math.round((e.clientX-r.left)*s/G))),y:Math.max(0,Math.min(H,Math.round((e.clientY-r.top)*s/G)))}}
function dir(a,b){let dx=b.x-a.x,dy=b.y-a.y;const ax=Math.abs(dx),ay=Math.abs(dy);
 if(ax>ay*2)dy=0;else if(ay>ax*2)dx=0;else{const m=Math.max(ax,ay);dx=Math.sign(dx)*m;dy=Math.sign(dy)*m}
 return{x:a.x+dx,y:a.y+dy}}
function draw(){cv.innerHTML="";
 for(let i=0;i<=W;i++)el("line",{x1:i*G,y1:0,x2:i*G,y2:H*G,stroke:"var(--grid)","stroke-width":.5});
 for(let j=0;j<=H;j++)el("line",{x1:0,y1:j*G,x2:W*G,y2:j*G,stroke:"var(--grid)","stroke-width":.5});
 items.forEach(it=>{if(it.t!=="stn")return;
  el("rect",{x:it.x1*G+4,y:it.y1*G+4,width:(it.x2-it.x1)*G-8,height:(it.y2-it.y1)*G-8,fill:"var(--ac)","fill-opacity":.15,stroke:"var(--ac)","stroke-width":2,rx:4});
  });
 drawPlatBlocks();
 items.forEach(it=>{
  if(it.t==="line")el("line",{x1:it.x1*G,y1:it.y1*G,x2:it.x2*G,y2:it.y2*G,stroke:"var(--fg)","stroke-width":3,"stroke-linecap":"round"});
  else if(it.t==="plat"){}
  else if(it.t==="sig"){el("line",{x1:it.x*G,y1:it.y*G,x2:it.x*G,y2:it.y*G-16,stroke:"var(--fg)","stroke-width":2});el("circle",{cx:it.x*G,cy:it.y*G-20,r:5,fill:"#d33"})}
  else if(it.t==="stn"){}
  else if(it.t==="fence")drawFence(it);
  else if(it.t==="bump"){const l=nb.get(K(it.x,it.y)),n=l&&l[0]?P(l[0]):null,dx=n?n[0]-it.x:1,dy=n?n[1]-it.y:0,L=Math.hypot(dx,dy)||1,ux=-dy/L*11,uy=dx/L*11,cx=it.x*G,cy=it.y*G;
   el("line",{x1:cx-ux,y1:cy-uy,x2:cx+ux,y2:cy+uy,stroke:"var(--fg)","stroke-width":5,"stroke-linecap":"round"})}
  else if(it.t==="link"){const r=routes.find(r=>r.id===it.to),nm=(r?r.name:"?"),w=nm.length*13+14;
   /* 実際の線路の端を探して、波線が必ず線路に接する位置に置く */
   let dx=1,dy=0,ex=it.x,ey=it.y,best=null;
   items.forEach(sg=>{if(sg.t!=="line")return;
    const vx=sg.x2-sg.x1,vy=sg.y2-sg.y1,L2=vx*vx+vy*vy;if(!L2)return;
    let u=((it.x-sg.x1)*vx+(it.y-sg.y1)*vy)/L2;u=Math.max(0,Math.min(1,u));
    const qx=sg.x1+vx*u,qy=sg.y1+vy*u,dist=Math.hypot(it.x-qx,it.y-qy);
    const atEnd=(u===0||u===1)?0:1;
    const score=dist*10+atEnd;
    if(!best||score<best.score)best={score,sg,u,qx,qy}});
   if(best){const sg=best.sg;
    if(best.u===0){ex=sg.x1;ey=sg.y1;dx=sg.x1-sg.x2;dy=sg.y1-sg.y2}
    else if(best.u===1){ex=sg.x2;ey=sg.y2;dx=sg.x2-sg.x1;dy=sg.y2-sg.y1}
    else{const d1=Math.hypot(it.x-sg.x1,it.y-sg.y1),d2=Math.hypot(it.x-sg.x2,it.y-sg.y2);
     if(d1<=d2){ex=sg.x1;ey=sg.y1;dx=sg.x1-sg.x2;dy=sg.y1-sg.y2}
     else{ex=sg.x2;ey=sg.y2;dx=sg.x2-sg.x1;dy=sg.y2-sg.y1}}
    const L=Math.hypot(dx,dy)||1;dx/=L;dy/=L}
   const px=-dy,py=dx,x0=ex*G+dx*12,y0=ey*G+dy*12;
   [-7,7].forEach(off=>{
    let d="";
    for(let u=-17;u<=17;u+=2.5){const a=Math.sin((u+17)/34*Math.PI*2.5)*3.5;
     d+=(u===-17?"M":"L")+(x0+dx*(off+a)+px*u).toFixed(1)+" "+(y0+dy*(off+a)+py*u).toFixed(1)}
    el("path",{d,fill:"none",stroke:"var(--fg)","stroke-width":3,"stroke-linecap":"round"})});
   const po=Math.abs(px)>Math.abs(py)?w/2+12:30;
   /* 路線名がどの線路にも被らない位置を選ぶ（複線の隣の線路など） */
   const segHit=(ax,ay,bx2,by2,rx,ry)=>{
    const inside=(x,y)=>x>=rx&&x<=rx+w+6&&y>=ry&&y<=ry+26;
    if(inside(ax,ay)||inside(bx2,by2))return true;
    const cross=(cx,cy,dx2,dy2)=>{const den=(bx2-ax)*(dy2-cy)-(by2-ay)*(dx2-cx);
     if(!den)return false;
     const t=((cx-ax)*(dy2-cy)-(cy-ay)*(dx2-cx))/den,
           u=((cx-ax)*(by2-ay)-(cy-ay)*(bx2-ax))/den;
     return t>=0&&t<=1&&u>=0&&u<=1};
    return cross(rx,ry,rx+w+6,ry)||cross(rx+w+6,ry,rx+w+6,ry+26)||
           cross(rx+w+6,ry+26,rx,ry+26)||cross(rx,ry+26,rx,ry)};
   const bd=26+Math.abs(dx)*w/2+Math.abs(dy)*10;
   const cands=[[px*po,py*po],[-px*po,-py*po],[dx*bd,dy*bd],
    [dx*bd+px*po,dy*bd+py*po],[dx*bd-px*po,dy*bd-py*po],
    [px*(po+34),py*(po+34)],[-px*(po+34),-py*(po+34)],[dx*(bd+44),dy*(bd+44)]];
   let bx=x0+cands[0][0]-w/2,by=y0+cands[0][1]-10;
   for(const[ox,oy]of cands){const cx=x0+ox-w/2,cy=y0+oy-10;
    if(!items.some(sg=>sg.t==="line"&&segHit(sg.x1*G,sg.y1*G,sg.x2*G,sg.y2*G,cx-3,cy-3))){bx=cx;by=cy;break}}
   el("rect",{x:bx,y:by,width:w,height:20,rx:5,fill:"var(--panel)",stroke:"var(--fg)","stroke-width":2});
   const t=el("text",{x:bx+7,y:by+15,"font-size":13,fill:"var(--fg)"});t.textContent=nm}
  else{const t=el("text",{x:it.x*G,y:it.y*G,"font-size":15,fill:"var(--fg)","text-anchor":"middle"});t.textContent=it.s}});
 items.forEach(it=>{if(it.t!=="stn"||!it.s)return;
  const tw=[...it.s].reduce((a,c)=>a+(c.codePointAt(0)>255?17:9.5),0)+16;
  const lx=it.x1*G+6,ly=it.y1*G+6;
  el("rect",{x:lx,y:ly,width:tw,height:25,rx:6,fill:"var(--panel)","fill-opacity":.95,stroke:"var(--ac)","stroke-width":2});
  const t=el("text",{x:lx+8,y:ly+18,"font-size":16,"font-weight":700,fill:"var(--fg)"});t.textContent=it.s});
 arrows();selBox();
 nb.forEach((l,k)=>{if(l.length<3)return;const[x,y]=P(k),[nx,ny]=P(l[pts[k]|0]||l[0]);
  el("line",{x1:x*G,y1:y*G,x2:(x+(nx-x)*.6)*G,y2:(y+(ny-y)*.6)*G,stroke:"var(--pt)","stroke-width":6,"stroke-linecap":"round"});
  el("circle",{cx:x*G,cy:y*G,r:7,fill:"none",stroke:"var(--pt)","stroke-width":2})});
 if(start){const s=K(start.x,start.y),l=nb.get(s);
  if(l&&l[start.d]){const n=P(l[start.d]);const a=Math.atan2(n[1]-start.y,n[0]-start.x)*180/Math.PI;
   el("path",{d:"M10 0L-6 -7L-6 7Z",fill:"var(--ok)",transform:"translate("+start.x*G+","+start.y*G+") rotate("+a+")"})}}
 if(tool==="erase"&&curRaw&&!run){const t=findEraseTarget(curRaw);
  if(t&&t.kind==="edge")el("line",{x1:t.a.x*G,y1:t.a.y*G,x2:t.b.x*G,y2:t.b.y*G,stroke:"var(--ng)","stroke-width":9,"stroke-linecap":"round",opacity:.65});
  else if(t&&t.kind==="stn")el("rect",{x:t.cx*G,y:t.cy*G,width:G,height:G,fill:"var(--ng)",opacity:.35});
  else if(t)el("circle",{cx:t.x*G,cy:t.y*G,r:12,fill:"none",stroke:"var(--ng)","stroke-width":3,opacity:.8})}
 if(st0&&cur&&isSeg(tool)&&(tool!=="plat"||cur.x===st0.x||cur.y===st0.y))segs(st0,cur,nTr()).forEach(g=>el("line",{x1:g[0]*G,y1:g[1]*G,x2:g[2]*G,y2:g[3]*G,stroke:"var(--ac)","stroke-width":2,"stroke-dasharray":"5 4"}));
 if(st0&&cur&&(tool==="stn"||tool==="sel"||tool==="plat"||!tool))el("rect",{x:Math.min(st0.x,cur.x)*G,y:Math.min(st0.y,cur.y)*G,width:Math.abs(cur.x-st0.x)*G,height:Math.abs(cur.y-st0.y)*G,fill:tool==="plat"?"var(--plat)":"none","fill-opacity":tool==="plat"?.3:1,stroke:"var(--ac)","stroke-width":2,"stroke-dasharray":"5 4"});
 if(st0)el("circle",{cx:st0.x*G,cy:st0.y*G,r:5,fill:"var(--ac)"});
 if(tr){const[ax,ay]=P(tr.a),[bx,by]=P(tr.b),x=(ax+(bx-ax)*tr.t)*G,y=(ay+(by-ay)*tr.t)*G,g=Math.atan2(by-ay,bx-ax)*180/Math.PI;
  el("rect",{x:-14,y:-6,width:28,height:12,rx:4,fill:"#d33",stroke:"#fff","stroke-width":1.5,transform:"translate("+x+","+y+") rotate("+g+")"})}
 $("undo").disabled=!hist.length;$("redo").disabled=!(typeof rs!=="undefined"&&rs.length);
 const nSel=items.filter(it=>sel.has(it)).length;
 $("selBar").hidden=!nSel;if(nSel)$("selInfo").textContent=nSel+"個を選択中";
 $("passed").textContent="駅・ホーム通過 "+passed+"回";
 $("stat").textContent=routes[ri].name+" ・ 部品 "+items.length+"個"+(start?" ・ 始点あり":" ・ 始点なし")}
function push(){hist.push(JSON.stringify(items));if(hist.length>50)hist.shift();rs=[]}
function data(){saveR();return JSON.stringify({v:3,routes,ri,nid})}
function setData(t){const o=JSON.parse(t);
 if(o&&o.v===3&&o.routes&&o.routes.length){routes=o.routes;ri=Math.min(o.ri|0,routes.length-1);nid=o.nid||routes.reduce((m,r)=>Math.max(m,r.id),0)+1;
  const r=routes[ri];items=r.items||[];start=r.start||null;pts=r.pts||{}}
 else{if(Array.isArray(o)){items=o;start=null;pts={}}else{items=o.items||[];start=o.start||null;pts=o.pts||{}}
  routes=[{id:1,name:"路線1",items,start,pts}];ri=0;nid=2}
 sel=new Set();refreshR();resize()}
function commit(){build();draw();ls("s","haisen-auto",data())}
function dist(it,p){
 if(it.t==="stn")return .3+Math.hypot(Math.max(it.x1-p.x,0,p.x-it.x2),Math.max(it.y1-p.y,0,p.y-it.y2));
 if(it.t==="line"||it.t==="plat"||it.t==="fence"){const dx=it.x2-it.x1,dy=it.y2-it.y1,l=dx*dx+dy*dy;let u=l?((p.x-it.x1)*dx+(p.y-it.y1)*dy)/l:0;u=Math.max(0,Math.min(1,u));return Math.hypot(it.x1+u*dx-p.x,it.y1+u*dy-p.y)}
 return Math.hypot(it.x-p.x,it.y-p.y)}
cv.addEventListener("pointermove",e=>{if(pinchOn)return;cur=snap(e);curRaw=rawSnap(e);if(eraseOn&&tool==="erase"&&e.buttons)eraseAt(curRaw);if(!run&&!panSt)draw()});
cv.addEventListener("pointerleave",()=>{cur=null;if(!run)draw()});
cv.addEventListener("pointerdown",e=>{if(e.isPrimary===false)return;if(tool==="pan"||e.shiftKey||e.button===1){panSt={x:e.clientX,y:e.clientY,l:sc.scrollLeft,t:sc.scrollTop};try{cv.setPointerCapture(e.pointerId)}catch(_){}return}
 try{cv.setPointerCapture(e.pointerId)}catch(_){}
 const p=snap(e),k=K(p.x,p.y);cur=p;curRaw=rawSnap(e);
 if(isSeg(tool)){
  if(!st0){st0=p;dragFrom=p;draw();return}
  if(tool==="plat")commitPlat(p);else commitSeg(p)}
 else if(tool==="stn"){if(!st0){st0=p;dragFrom=p;draw();return}commitStn(p)}
 else if(tool==="dir"){let bi=-1,bd=.8;items.forEach((it,i)=>{if(it.t!=="line")return;const d=dist(it,p);if(d<bd){bd=d;bi=i}});
  if(bi>=0){push();const it=items[bi];it.d=it.d===1?-1:it.d===-1?2:it.d===2?0:1;commit()}}
 else if(tool==="sel"||!tool){const sl=items.filter(it=>sel.has(it)),b=bbU(sl);
  if(sl.length&&p.x>=b.x1&&p.x<=b.x2&&p.y>=b.y1&&p.y<=b.y2){push();pts={};mv={l:p,s:!!start&&start.x>=b.x1&&start.x<=b.x2&&start.y>=b.y1&&start.y<=b.y2}}
  else{sel=new Set();st0=p;dragFrom=p;draw()}}
 else if(tool==="link"){const ex=items.find(it=>it.t==="link"&&it.x===p.x&&it.y===p.y);
  if(ex){const ti=routes.findIndex(r=>r.id===ex.to);if(ti>=0){stop();switchRoute(ti);ls("s","haisen-auto",data())}}
  else{const to=+$("link_s").value;if(!to){msg.textContent="つなぐ先の路線がありません。先に路線を追加してください。";return}push();items.push({t:"link",x:p.x,y:p.y,to});commit()}}
 else if(tool==="bump"){if(!items.some(it=>it.t==="bump"&&it.x===p.x&&it.y===p.y)){push();items.push({t:"bump",x:p.x,y:p.y});commit()}}
 else if(tool==="sig"){push();items.push({t:"sig",x:p.x,y:p.y});commit()}
 else if(tool==="text"){askName(s=>{if(s){push();items.push({t:"text",x:p.x,y:p.y,s});commit()}},"","文字を入力")}
 else if(tool==="erase"){eraseOn=true;erasePushed=false;lastEraseQ=null;eraseAt(curRaw)}
 else if(tool==="pt"){const l=nb.get(k);if(l&&l.length>=3){pts[k]=((pts[k]|0)+1)%l.length;commit()}}
 else if(tool==="start"){const l=nb.get(k);if(l){start=(start&&start.x===p.x&&start.y===p.y)?{x:p.x,y:p.y,d:(start.d+1)%l.length}:{x:p.x,y:p.y,d:0};if(run)stop();commit()}}});
function stop(){run=false;tr=null;$("run").textContent="▶ 走らせる";draw()}
$("run").onclick=()=>{if(run){stop();return}
 if(!start){msg.textContent="先に「列車の始点」をつなぎ線路の上に置いてください。";return}
 const s=K(start.x,start.y);tr={a:s,b:nb.get(s)[start.d],t:0};run=true;passed=0;clk=0;updDate();last=performance.now();$("run").textContent="■ 止める";msg.textContent=autoPt?"走行中。ポイントは通過するたび自動で切り替わります。":"走行中。ポイント切替で進路を変えられます。";requestAnimationFrame(tick)};
function tick(ts){if(!run)return;const dt=Math.min(.05,(ts-last)/1000);last=ts;const f=paused?0:spd;clk+=dt*f;tr.t+=dt*SP*f;
 while(tr.t>=1){tr.t-=1;const c=tr.b,p=tr.a;{const faces=platAt.get(c),stn=inStn(c);let add=0;if(faces)faces.forEach(f=>{if(!tr.faces||!tr.faces.has(f))add++});if(stn&&!faces&&!tr.inStn)add++;if(add){passed+=add;msg.textContent="駅・ホーム通過："+passed+"回"}tr.faces=faces?new Set(faces):new Set();tr.inStn=stn}
  {const[cx,cy]=P(c),lk=items.find(it=>it.t==="link"&&it.x===cx&&it.y===cy);
   if(lk){const q=transfer(lk);if(q===1){tr.t=0;continue}if(q===2)return}}
  let n=pick(c,p);if(!n){if((nb.get(c)||[]).length===1)n=p;else{stop();msg.textContent="進めないため停止しました（急カーブ・一方通行の逆走は通れません）。";return}}
  if(autoPt&&n!==p){const f=fwd(c,p);if(f.length>1)pts[c]=(nb.get(c)||[]).indexOf(f[(f.indexOf(n)+1)%f.length])}
  tr.a=c;tr.b=n}
 $("clock").textContent=fmt(clk);updDate();draw();requestAnimationFrame(tick)}
let rs=[],clip=null,pn=0,spd=1,clk=0,paused=false,lx=100,ly=100;
const fmt=m=>{const t=300+m,h=Math.floor(t/60)%24,mm=Math.floor(t%60);return String(h).padStart(2,"0")+":"+String(mm).padStart(2,"0")};
function spUi(){document.querySelectorAll("[data-sp]").forEach(x=>x.classList.toggle("on",+x.dataset.sp===(paused?0:spd)))}
document.querySelectorAll("[data-sp]").forEach(b=>b.onclick=()=>{const v=+b.dataset.sp;if(v===0)paused=!paused;else{spd=v;paused=false}spUi()});
["pointermove","pointerdown"].forEach(t=>document.addEventListener(t,e=>{lx=e.clientX;ly=e.clientY}));
function askName(cb){const old=document.getElementById("nm");if(old)old.remove();
 const i=document.createElement("input");i.id="nm";i.type="text";i.placeholder="名前を入力してEnter";
 i.style.cssText="position:fixed;z-index:9;width:11em;left:"+Math.max(0,Math.min(lx,innerWidth-190))+"px;top:"+Math.max(0,Math.min(ly,innerHeight-44))+"px";
 let done=false;const end=v=>{if(done)return;done=true;i.remove();if(v!==null)cb(v.trim())};
 i.onkeydown=ev=>{ev.stopPropagation();if(ev.key==="Enter")end(i.value);else if(ev.key==="Escape")end(null)};
 i.onblur=()=>end(null);document.body.appendChild(i);setTimeout(()=>i.focus(),0)}
function undo(){if(hist.length){rs.push(JSON.stringify(items));items=JSON.parse(hist.pop());st0=null;sel=new Set();commit()}}
function redo(){if(rs.length){hist.push(JSON.stringify(items));items=JSON.parse(rs.pop());st0=null;sel=new Set();commit()}}
$("undo").onclick=undo;$("redo").onclick=redo;
function rawSnap(e){const r=cv.getBoundingClientRect(),sc2=VW/r.width;
 return{x:Math.max(0,Math.min(W,(e.clientX-r.left)*sc2/G)),y:Math.max(0,Math.min(H,(e.clientY-r.top)*sc2/G))}}
function segDist(q,a,b){const dx=b.x-a.x,dy=b.y-a.y,l=dx*dx+dy*dy;let u=l?((q.x-a.x)*dx+(q.y-a.y)*dy)/l:0;u=Math.max(0,Math.min(1,u));
 return Math.hypot(a.x+u*dx-q.x,a.y+u*dy-q.y)}
function findEraseTarget(q){if(!q)return null;let best=null,bd=.6,stn=null;
 items.forEach((it,idx)=>{
  if(it.t==="line"||it.t==="plat"||it.t==="fence"){
   const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1),n=Math.max(Math.abs(it.x2-it.x1),Math.abs(it.y2-it.y1));
   for(let i=0;i<n;i++){const a={x:it.x1+dx*i,y:it.y1+dy*i},b={x:a.x+dx,y:a.y+dy};
    const d=segDist(q,a,b)+(it.t==="line"?.15:0);
    if(d<bd){bd=d;best={kind:"edge",idx,a,b}}}}
  else if(it.t==="stn"){
   if(q.x>=it.x1&&q.x<=it.x2&&q.y>=it.y1&&q.y<=it.y2&&!stn)
    stn={kind:"stn",idx,cx:Math.min(it.x2-1,Math.max(it.x1,Math.floor(q.x))),cy:Math.min(it.y2-1,Math.max(it.y1,Math.floor(q.y)))}}
  else{const d=Math.hypot(it.x-q.x,it.y-q.y)-.1;
   if(d<bd){bd=d;best={kind:"point",idx,x:it.x,y:it.y}}}});
 return best||stn}
function eraseAt(q){if(!q)return;
 if(lastEraseQ&&Math.hypot(q.x-lastEraseQ.x,q.y-lastEraseQ.y)<.45)return;
 const t=findEraseTarget(q);if(!t)return;
 if(!erasePushed){push();erasePushed=true}
 const it=items[t.idx];
 if(t.kind==="edge"){const pieces=[];
  if(t.a.x!==it.x1||t.a.y!==it.y1)pieces.push({...it,x2:t.a.x,y2:t.a.y});
  if(t.b.x!==it.x2||t.b.y!==it.y2)pieces.push({...it,x1:t.b.x,y1:t.b.y});
  items.splice(t.idx,1,...pieces)}
 else if(t.kind==="stn"){const pieces=[];
  const add=(x1,y1,x2,y2)=>{if(x2>x1&&y2>y1)pieces.push({t:"stn",x1,y1,x2,y2,s:""})};
  add(it.x1,it.y1,it.x2,t.cy);add(it.x1,t.cy+1,it.x2,it.y2);
  add(it.x1,t.cy,t.cx,t.cy+1);add(t.cx+1,t.cy,it.x2,t.cy+1);
  if(it.s&&pieces.length)pieces.reduce((m,r)=>(r.x2-r.x1)*(r.y2-r.y1)>(m.x2-m.x1)*(m.y2-m.y1)?r:m).s=it.s;
  items.splice(t.idx,1,...pieces)}
 else items.splice(t.idx,1);
 lastEraseQ={x:q.x,y:q.y};commit()}
function delSel(){if(items.some(it=>sel.has(it))){push();items=items.filter(it=>!sel.has(it));sel=new Set();commit();return}
 if(!cur)return;let bi=-1,bd=1.2;items.forEach((it,i)=>{const d=dist(it,cur);if(d<bd){bd=d;bi=i}});if(bi>=0){push();items.splice(bi,1);commit()}}
document.addEventListener("click",e=>{if(e.target.tagName==="BUTTON")e.target.blur()});
function clampShift(a,dx,dy){if(!a.length)return false;const b=bbU(a);dx=Math.max(-b.x1,Math.min(W-b.x2,dx));dy=Math.max(-b.y1,Math.min(H-b.y2,dy));a.forEach(it=>shift(it,dx,dy));return!!(dx||dy)}
document.addEventListener("keydown",e=>{const tg=e.target.tagName;if(tg==="INPUT"||tg==="TEXTAREA"||tg==="SELECT")return;if(e.altKey||$("helpDlg").open||document.getElementById("nmWrap"))return;
 const c=e.ctrlKey||e.metaKey,k=e.key.toLowerCase();let h=true;
 if(k==="backspace"||k==="delete")delSel();
 else if(c&&k==="z"&&!e.shiftKey)undo();
 else if(c&&(k==="y"||(k==="z"&&e.shiftKey)))redo();
 else if(c&&k==="a"){sel=new Set(items);draw()}
 else if(c&&k==="c"){if(sel.size){clip=JSON.stringify(items.filter(it=>sel.has(it)));pn=0}}
 else if(c&&k==="x"){if(sel.size){clip=JSON.stringify(items.filter(it=>sel.has(it)));pn=0;push();items=items.filter(it=>!sel.has(it));sel=new Set();commit()}}
 else if(c&&k==="d"){if(sel.size){push();const a=JSON.parse(JSON.stringify(items.filter(it=>sel.has(it))));clampShift(a,1,1);items.push(...a);sel=new Set(a);commit()}}
 else if(c&&k==="v"){if(clip){push();pn++;const a=JSON.parse(clip);clampShift(a,pn,pn);items.push(...a);sel=new Set(a);commit()}}
 else if(c&&k==="s")$("save").click();
 else if(k==="escape"){st0=null;dragFrom=null;mv=null;sel=new Set();draw()}
 else if(k===" "){if(!e.repeat)$("run").click()}
 else if(k.startsWith("arrow")&&items.some(it=>sel.has(it))){const dx=k==="arrowleft"?-1:k==="arrowright"?1:0,dy=k==="arrowup"?-1:k==="arrowdown"?1:0;
  const a=items.filter(it=>sel.has(it)),b=bbU(a),mx=Math.max(-b.x1,Math.min(W-b.x2,dx)),my=Math.max(-b.y1,Math.min(H-b.y2,dy));
  if(mx||my){push();a.forEach(it=>shift(it,mx,my));commit()}}
 else if(!c&&{"1":"line","2":"line2","3":"line3","4":"plat","5":"stn","6":"sig","7":"bump","8":"fence","9":"dir","t":"text","v":"sel","h":"pan","e":"erase","l":"link","p":"pt","s":"start"}[k])setTool({"1":"line","2":"line2","3":"line3","4":"plat","5":"stn","6":"sig","7":"bump","8":"fence","9":"dir","t":"text","v":"sel","h":"pan","e":"erase","l":"link","p":"pt","s":"start"}[k]);
 else if(k==="?"&&!c){if(!$("helpDlg").open)$("helpDlg").showModal()}
 else if(!c&&(k==="+"||k==="="))setZoom(zoom*1.25);
 else if(!c&&k==="-")setZoom(zoom/1.25);
 else if(!c&&k==="0")fitZoom();
 else h=false;
 if(h)e.preventDefault()});
let clrArm=0;$("clr").onclick=()=>{if(!items.length){msg.textContent="すでに空です。";return}
 if(Date.now()-clrArm>3000){clrArm=Date.now();msg.textContent="もう一度押すと路線「"+routes[ri].name+"」を全消去します（元に戻すで復元できます）。";return}
 clrArm=0;push();items=[];pts={};start=null;sel=new Set();stop();commit();msg.textContent="全消去しました。"};
$("save").onclick=()=>{ls("s","haisen-"+$("slot").value,data());msg.textContent="スロット"+$("slot").value+"にセーブしました。"};
$("load").onclick=()=>{const v=ls("g","haisen-"+$("slot").value);if(!v){msg.textContent="このスロットは空です。";return}
 try{push();stop();setData(v);commit();msg.textContent="ロードしました。"}catch(e){msg.textContent="読み込みに失敗しました。"}};
$("exp").onclick=()=>{$("io").style.display="block";$("io").value=data();$("io").select();
 if(navigator.clipboard)navigator.clipboard.writeText($("io").value).then(()=>msg.textContent="データをコピーしました。保管してください。",()=>msg.textContent="データをコピーして保管してください。");
 else msg.textContent="データをコピーして保管してください。"};
$("imp").onclick=()=>{$("io").style.display="block";if(!$("io").value.trim()){msg.textContent="下の欄にデータを貼り付けてから押してください。";return}try{push();stop();setData($("io").value);commit();msg.textContent="読み込みました。"}catch(e){msg.textContent="データの形式が正しくありません。"}};
let autoPt=ls("g","haisen-auto-pt")!=="0";
function autoPtUi(){$("autoPt").classList.toggle("on",autoPt);$("autoPt").setAttribute("aria-pressed",autoPt)}
$("autoPt").onclick=()=>{autoPt=!autoPt;ls("s","haisen-auto-pt",autoPt?"1":"0");autoPtUi();
 msg.textContent=autoPt?"自動ポイントON：分岐を通過するたび、次の進路へ切り替わります。":"自動ポイントOFF：ポイントは手動で切り替えてください。"};
autoPtUi();
$("selDel").onclick=delSel;
$("selDup").onclick=()=>{const a=JSON.parse(JSON.stringify(items.filter(it=>sel.has(it))));if(!a.length)return;
 push();clampShift(a,1,1);items.push(...a);sel=new Set(a);commit();msg.textContent=a.length+"個を複製しました。"};
$("dl").onclick=()=>{const blob=new Blob([data()],{type:"application/json"}),a=document.createElement("a");
 a.href=URL.createObjectURL(blob);a.download="haisen-"+routes[ri].name+".json";a.click();
 setTimeout(()=>URL.revokeObjectURL(a.href),1000);msg.textContent="ファイルを保存しました。"};
$("up").onclick=()=>$("fileIn").click();
$("fileIn").onchange=e=>{const f=e.target.files[0];e.target.value="";if(!f)return;
 f.text().then(t=>{try{push();stop();setData(t);commit();fitZoom();msg.textContent="ファイルから読み込みました。"}catch(_){msg.textContent="データの形式が正しくありません。"}})};
$("sample").onclick=()=>{push();stop();sel=new Set();pts={};
 items=[{t:"stn",x1:8,y1:6,x2:14,y2:11,s:"サンプル駅"},
  {t:"line",x1:2,y1:8,x2:20,y2:8},{t:"line",x1:6,y1:8,x2:8,y2:10},
  {t:"line",x1:8,y1:10,x2:14,y2:10},{t:"line",x1:14,y1:10,x2:16,y2:8},
  {t:"plat",x1:9,y1:8,x2:13,y2:8},{t:"sig",x:5,y:8},
  {t:"text",x:11,y:13,s:"ポイントを切り替えると待避線へ"}];
 build();const l=nb.get("3,8")||[];start={x:3,y:8,d:Math.max(0,l.indexOf("4,8"))};
 commit();fitZoom();msg.textContent="サンプル配線を置きました。「▶ 走らせる」で発車。分岐点をポイント切替すると待避線に入ります。"};
const THEMES=[["auto","◐ 自動"],["light","☀ 明るい"],["dark","☾ 暗い"]];
function applyTheme(v){if(v==="auto")delete document.documentElement.dataset.theme;else document.documentElement.dataset.theme=v;
 $("themeBtn").textContent=(THEMES.find(t=>t[0]===v)||THEMES[0])[1]}
let theme=ls("g","haisen-theme")||"auto";applyTheme(theme);
$("themeBtn").onclick=()=>{theme=THEMES[(THEMES.findIndex(t=>t[0]===theme)+1)%THEMES.length][0];ls("s","haisen-theme",theme);applyTheme(theme)};
$("helpBtn").onclick=()=>{if(!$("helpDlg").open)$("helpDlg").showModal()};
$("helpClose").onclick=()=>$("helpDlg").close();
try{const a=ls("g","haisen-auto");if(a)setData(a)}catch(e){items=[]}
refreshR();build();mark();resize();draw();
requestAnimationFrame(()=>{if(items.length)fitZoom();
 else msg.textContent="まずは単線を引くか、「サンプル配線を置く」を押してみてください。"});

/* ===== チュートリアル ===== */
let tutI=-1,tutTimer=null,tutBase=0,tutWelcome=false,tutBusy=false;
const lineCells=()=>items.filter(it=>it.t==="line").reduce((a,it)=>a+Math.max(Math.abs(it.x2-it.x1),Math.abs(it.y2-it.y1)),0);
const TUT=[
 {title:"1. 線路を引こう",tool:"line",target:'[data-k="line"]',
  text:"左の「単線」が選ばれています。右の広い部分を横にドラッグして、線路を1本引いてみてください。斜め45°にも引けます。",
  check:()=>lineCells()>=4},
 {title:"2. 駅を作ろう",tool:"stn",target:'[data-k="stn"]',
  text:"「駅」を選びました。線路を囲むようにドラッグすると駅の範囲ができて、名前を入力できます（Enterで決定）。",
  check:()=>items.some(it=>it.t==="stn")},
 {title:"3. ホームを置こう",tool:"plat",target:'[data-k="plat"]',
  text:"「ホーム」を選びました。線路の横をドラッグしてホームを置いてみてください。範囲を囲んで置くこともできます。駅の枠と重なると枠の中に収まり、白線は線路のある側だけに自動で付きます。",
  check:()=>items.some(it=>it.t==="plat")},
 {title:"4. 列車の始点を置こう",tool:"start",target:'[data-k="start"]',
  text:"「列車の始点」を選びました。線路の上をクリックすると、列車の出発点と向きが決まります。もう一度クリックすると向きが変わります。",
  check:()=>!!start},
 {title:"5. 列車を走らせよう",target:"#run",
  text:"左の「▶ 走らせる」を押してみてください。時刻が進み、駅やホームを通ると通過回数が増えます。速度は画面上部のバー（⏸／×1〜×8）で変えられます。",
  check:()=>run},
 {title:"6. ポイントは自動で切り替わる",target:"#autoPt",
  text:"分岐（ポイント）では、列車が通過するたびに進路が自動で切り替わります。本線と待避線を交互に走るような動きができます。手動で切り替えたいときは「自動ポイント」をOFFにしてください。",
  check:null},
 {title:"7. 消しゴムは一マスずつ",tool:"erase",target:'[data-k="erase"]',enter:()=>stop(),
  text:"列車を止めました。「消しゴム」を選びました。線路の端を1マスだけ消してみてください。赤く表示された部分が消える場所で、ドラッグすればなぞった分だけ消えます。",
  check:()=>lineCells()<tutBase},
 {title:"8. 他路線へつなごう",tool:"link",target:'[data-k="link"]',
  enter:()=>{if(routes.length<2){saveR();routes.push({id:nid++,name:"連絡先（練習）",items:[],start:null,pts:{}});refreshR()}},
  text:"「他路線へ」を選びました。左欄の「連絡先」で行き先の路線を選んで、線路の端をクリックしてみてください。線路の端に接して波線二本と路線名が出ます。印をクリックするとその路線へ移動でき、列車もそのまま乗り入れます。相手側の路線にも同じ印を置くと、戻ってこられます。",
  check:()=>items.some(it=>it.t==="link")},
 {title:"9. サンプルとセーブ",target:"#sample",
  text:"「サンプル配線を置く」で待避線のある配線をすぐ試せます。変更は自動保存され、スロットへのセーブやファイル保存もできます。困ったら左欄の下の方の「? 使い方」を見てください。",
  check:null}];
function tutClearHl(){document.querySelectorAll(".tut-hl").forEach(e=>e.classList.remove("tut-hl"))}
function tutShow(){
 const card=$("tutCard");card.hidden=false;
 if(tutWelcome){
  $("tutStep").textContent="チュートリアル";
  $("tutTitle").textContent="配線略図ゲームへようこそ";
  $("tutText").textContent="実際に線路を引いて列車を走らせながら、基本操作を覚えられます。練習用の路線を新しく作るので、今の配線はそのまま残ります。";
  $("tutBar").style.width="0%";$("tutNext").textContent="はじめる";$("tutEnd").textContent="あとで";
  tutClearHl();return}
 const st=TUT[tutI];
 $("tutStep").textContent="ステップ "+(tutI+1)+" / "+TUT.length;
 $("tutTitle").textContent=st.title;
 $("tutText").textContent=st.text+(st.check?" できたら自動で次へ進みます。":"");
 $("tutBar").style.width=Math.round(tutI/TUT.length*100)+"%";
 $("tutNext").textContent=tutI===TUT.length-1?"完了":(st.check?"スキップ":"次へ");
 $("tutEnd").textContent="終了";
 tutClearHl();
 if(st.tool)setTool(st.tool);
 if(st.enter)st.enter();
 tutBase=lineCells();
 if(st.target){const el=document.querySelector(st.target);
  if(el){el.classList.add("tut-hl");el.scrollIntoView({block:"nearest"})}}}
function tutAdvance(){
 if(tutWelcome){tutWelcome=false;tutStart();return}
 tutI++;
 if(tutI>=TUT.length){tutFinish();return}
 tutShow()}
function tutStart(){
 stop();
 let ti=routes.findIndex(r=>r.name==="チュートリアル");
 if(ti<0){saveR();routes.push({id:nid++,name:"チュートリアル",items:[],start:null,pts:{}});ti=routes.length-1}
 switchRoute(ti);items=[];start=null;pts={};sel=new Set();commit();
 sc.scrollLeft=0;sc.scrollTop=0;
 tutI=0;tutWelcome=false;tutShow();
 if(tutTimer)clearInterval(tutTimer);
 tutTimer=setInterval(()=>{
  if(tutI<0||tutI>=TUT.length||document.getElementById("nmWrap"))return;
  const st=TUT[tutI];
  if(st&&st.check&&st.check()&&!tutBusy){
   tutBusy=true;
   $("tutText").innerHTML='<span class="tutDone">できました。</span>';
   setTimeout(()=>{tutBusy=false;tutAdvance()},650)}
 },300)}
function tutStop(){if(tutTimer){clearInterval(tutTimer);tutTimer=null}
 tutI=-1;tutWelcome=false;$("tutCard").hidden=true;tutClearHl()}
function tutFinish(){tutStop();ls("s","haisen-tutorial-done","1");
 msg.textContent="チュートリアル完了。自由に配線を描いてみてください。"}
$("tutBtn").onclick=()=>{tutWelcome=true;tutShow()};
$("tutNext").onclick=()=>{if(!tutBusy)tutAdvance()};
$("tutEnd").onclick=()=>{const wasWelcome=tutWelcome;tutStop();
 if(wasWelcome)ls("s","haisen-tutorial-done","1")};

/* ===== 二本指ピンチでズーム ===== */
let pinchPtrs=new Map(),pinchDist=0,pinchOn=false;
function pinchD(){const[a,b]=[...pinchPtrs.values()];return Math.hypot(a.x-b.x,a.y-b.y)}
cv.addEventListener("pointerdown",e=>{
 pinchPtrs.set(e.pointerId,{x:e.clientX,y:e.clientY});
 if(pinchPtrs.size===2){pinchOn=true;pinchDist=pinchD();
  st0=null;dragFrom=null;mv=null;eraseOn=false;panSt=null;draw()}});
cv.addEventListener("pointermove",e=>{
 if(!pinchPtrs.has(e.pointerId))return;
 pinchPtrs.set(e.pointerId,{x:e.clientX,y:e.clientY});
 if(pinchOn&&pinchPtrs.size>=2){const d=pinchD();
  if(pinchDist>0&&d>0){const[a,b]=[...pinchPtrs.values()],r=sc.getBoundingClientRect();
   setZoom(zoom*d/pinchDist,(a.x+b.x)/2-r.left,(a.y+b.y)/2-r.top)}
  pinchDist=d}});
["pointerup","pointercancel"].forEach(t=>cv.addEventListener(t,e=>{
 pinchPtrs.delete(e.pointerId);
 if(pinchPtrs.size<2){pinchOn=false;pinchDist=0}}));

/* ホームの白線：上のみ／下のみ／両方を選べる（w: 1=下側 2=上側） */
let platSide=ls("g","haisen-plat-side");if(platSide!=="t"&&platSide!=="b"&&platSide!=="tb")platSide="a";
function platSideUi(){document.querySelectorAll("[data-ps]").forEach(b=>b.classList.toggle("on",b.dataset.ps===platSide))}
document.querySelectorAll("[data-ps]").forEach(b=>b.onclick=()=>{platSide=b.dataset.ps;ls("s","haisen-plat-side",platSide);platSideUi()});
platSideUi();
/* 線路が沿っている側だけ白線（自動） */
function trackAlong(x1,y1,x2,y2){
 const dx=Math.sign(x2-x1),dy=Math.sign(y2-y1);
 if(!dx&&!dy)return false;
 const c=dy*x1-dx*y1,den=dx*dx+dy*dy;
 const s1=(x1*dx+y1*dy)/den,s2=(x2*dx+y2*dy)/den;
 return items.some(it=>{
  if(it.t!=="line")return false;
  const ex=Math.sign(it.x2-it.x1),ey=Math.sign(it.y2-it.y1);
  if(!((ex===dx&&ey===dy)||(ex===-dx&&ey===-dy)))return false;
  if(dy*it.x1-dx*it.y1!==c)return false;
  const t1=(it.x1*dx+it.y1*dy)/den,t2=(it.x2*dx+it.y2*dy)/den;
  return Math.min(Math.max(s1,s2),Math.max(t1,t2))>Math.max(Math.min(s1,s2),Math.min(t1,t2))})}
function autoItemW(it){
 const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1);
 return (trackAlong(it.x1,it.y1,it.x2,it.y2)?1:0)|
        (trackAlong(it.x1+dy,it.y1-dx,it.x2+dy,it.y2-dx)?2:0)}
function autoBlockW(b){
 const L=Math.hypot(b.dx,b.dy)||1,nx=-b.dy/L,ny=b.dx/L;
 const proj=it=>((it.x1+it.x2)/2-b.cx)*nx+((it.y1+it.y2)/2-b.cy)*ny;
 const ps=b.items.map(proj),mx=Math.max(...ps),mn=Math.min(...ps);
 let w=0;
 b.items.forEach((it,i)=>{
  const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1);
  if(ps[i]===mx&&trackAlong(it.x1,it.y1,it.x2,it.y2))w|=1;
  if(ps[i]===mn&&trackAlong(it.x1+dy,it.y1-dx,it.x2+dy,it.y2-dx))w|=2});
 return w}
function platWFor(dx,dy){if(platSide==="a")return "a";if(platSide==="tb")return 3;
 const top=(dx>0||dy<0)?2:1;return platSide==="t"?top:3-top}
/* ホームは駅の枠の中に収める */
function stationOverlap(x1,y1,x2,y2,allowLine){
 let best=null,ba=0;
 items.forEach(it=>{
  if(it.t!=="stn")return;
  const ow=Math.min(x2,it.x2)-Math.max(x1,it.x1),
        oh=Math.min(y2,it.y2)-Math.max(y1,it.y1);
  if(ow<0||oh<0||(!allowLine&&(ow===0||oh===0)))return;
  const a=(ow+1)*(oh+1);
  if(a>ba){ba=a;best=it}});
 return best}
function clipSegToRect(a,b,r){
 let t0=0,t1=1;const dx=b.x-a.x,dy=b.y-a.y;
 const clip=(p,q)=>{
  if(p===0)return q>=0;
  const t=q/p;
  if(p<0){if(t>t1)return false;if(t>t0)t0=t}
  else{if(t<t0)return false;if(t<t1)t1=t}
  return true};
 if(!clip(-dx,a.x-r.x1)||!clip(dx,r.x2-a.x)||!clip(-dy,a.y-r.y1)||!clip(dy,r.y2-a.y))return null;
 return[{x:Math.round(a.x+dx*t0),y:Math.round(a.y+dy*t0)},
        {x:Math.round(a.x+dx*t1),y:Math.round(a.y+dy*t1)}]}
function fitPlatSeg(a,b){
 const r=stationOverlap(Math.min(a.x,b.x),Math.min(a.y,b.y),
                        Math.max(a.x,b.x),Math.max(a.y,b.y),true);
 if(!r)return[a,b];
 const c=clipSegToRect(a,b,r);
 if(!c)return null;
 const dx=Math.sign(c[1].x-c[0].x),dy=Math.sign(c[1].y-c[0].y);
 /* ブロックが枠の外に出る向きなら反転して枠内側に */
 if((dy===0&&dx>0&&c[0].y<=r.y1)||(dy===0&&dx<0&&c[0].y>=r.y2)||
    (dx===0&&dy<0&&c[0].x<=r.x1)||(dx===0&&dy>0&&c[0].x>=r.x2))c.reverse();
 return c}
function trimPlatToStations(){
 let changed=false;
 items=items.filter(it=>{
  if(it.t!=="plat")return true;
  const r=stationOverlap(Math.min(it.x1,it.x2),Math.min(it.y1,it.y2),
                         Math.max(it.x1,it.x2),Math.max(it.y1,it.y2),true);
  if(!r)return true;
  const c=fitPlatSeg({x:it.x1,y:it.y1},{x:it.x2,y:it.y2});
  if(!c||Math.max(Math.abs(c[1].x-c[0].x),Math.abs(c[1].y-c[0].y))<1){changed=true;return false}
  if(c[0].x!==it.x1||c[0].y!==it.y1||c[1].x!==it.x2||c[1].y!==it.y2){
   it.x1=c[0].x;it.y1=c[0].y;it.x2=c[1].x;it.y2=c[1].y;changed=true}
  return true});
 if(changed)commit()}
function commitStn(p){commitStn0(p);trimPlatToStations()}
/* ホーム：範囲で配置（まっすぐ引いたときは線路沿い） */
function commitPlat(p){
 const dx=p.x-st0.x,dy=p.y-st0.y;
 if(dx&&dy){push();
  let x1=Math.min(st0.x,p.x),x2=Math.max(st0.x,p.x),
      y1=Math.min(st0.y,p.y),y2=Math.max(st0.y,p.y);
  const r=stationOverlap(x1,y1,x2,y2);
  if(r){x1=Math.max(x1,r.x1);x2=Math.min(x2,r.x2);
        y1=Math.max(y1,r.y1);y2=Math.min(y2,r.y2)}
  if(x2>x1&&y2>y1)
   for(let y=y1+1;y<=y2;y++)items.push({t:"plat",x1,y1:y,x2,y2:y,w:platWFor(1,0)});
  st0=null;dragFrom=null;commit()}
 else{const fit=fitPlatSeg(st0,dir(st0,p));
  if(fit){st0=fit[0];commitSeg(fit[1])}
  else{st0=null;dragFrom=null;commit()}}}
/* ホーム：連なるマスは一つのブロックとして描く */
function platBlocks(){
 const groups=new Map(),all=[];
 items.filter(it=>it.t==="plat").forEach(it=>{
  const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1);
  if(!dx&&!dy)return;
  const key=dx+","+dy+","+(dy*it.x1-dx*it.y1);
  const s1=(it.x1*dx+it.y1*dy)/(dx*dx+dy*dy),s2=(it.x2*dx+it.y2*dy)/(dx*dx+dy*dy);
  if(!groups.has(key))groups.set(key,[]);
  groups.get(key).push({dx,dy,x1:it.x1,y1:it.y1,x2:it.x2,y2:it.y2,s1,s2,items:[it]})});
 groups.forEach(list=>{
  list.sort((a,b)=>a.s1-b.s1);
  list.forEach(b=>{
   const last=all[all.length-1];
   if(last&&last.dx===b.dx&&last.dy===b.dy&&
      (last.dy*last.x1-last.dx*last.y1)===(b.dy*b.x1-b.dx*b.y1)&&b.s1<=last.s2+1e-9){
    if(b.s2>last.s2){last.s2=b.s2;last.x2=b.x2;last.y2=b.y2}
    last.items.push(...b.items)}
   else all.push({...b})})});
 const finals=[],g2=new Map();
 all.forEach(b=>{
  if(b.dx&&b.dy){finals.push({...b,rows:1});return}
  const key=b.dx+","+b.dy+","+b.s1+","+b.s2;
  if(!g2.has(key))g2.set(key,[]);
  g2.get(key).push(b)});
 g2.forEach(list=>{
  list.sort((a,b)=>(a.dy*a.x1-a.dx*a.y1)-(b.dy*b.x1-b.dx*b.y1));
  list.forEach(b=>{
   const c=b.dy*b.x1-b.dx*b.y1,last=finals[finals.length-1];
   if(last&&last.dx===b.dx&&last.dy===b.dy&&last.s1===b.s1&&last.s2===b.s2&&
      Math.abs(c-last.cLast)===1){
    last.rows++;last.cLast=c;last.items.push(...b.items);
    last.mx+=(b.x1+b.x2)/2;last.my+=(b.y1+b.y2)/2}
   else finals.push({...b,rows:1,cLast:c,mx:(b.x1+b.x2)/2,my:(b.y1+b.y2)/2,items:[...b.items]})})});
 finals.forEach(b=>{
  const L=Math.hypot(b.dx,b.dy)||1;
  b.lenCells=Math.hypot(b.x2-b.x1,b.y2-b.y1);
  b.cx=(b.mx!==undefined?b.mx/b.rows:(b.x1+b.x2)/2)+b.dy/L*.5;
  b.cy=(b.my!==undefined?b.my/b.rows:(b.y1+b.y2)/2)-b.dx/L*.5;
  b.wAuto=(b.items[0].w===undefined||b.items[0].w==="a");b.w=b.wAuto?autoBlockW(b):b.items[0].w});
 return finals}
/* 柵：ホームの端に引くと白線の位置に設置され、その側は乗れない */
function fenceAlong(x1,y1,x2,y2){
 const dx=Math.sign(x2-x1),dy=Math.sign(y2-y1);
 if(!dx&&!dy)return false;
 const c=dy*x1-dx*y1,den=dx*dx+dy*dy;
 const s1=(x1*dx+y1*dy)/den,s2=(x2*dx+y2*dy)/den;
 return items.some(it=>{
  if(it.t!=="fence")return false;
  const ex=Math.sign(it.x2-it.x1),ey=Math.sign(it.y2-it.y1);
  if(!((ex===dx&&ey===dy)||(ex===-dx&&ey===-dy)))return false;
  if(dy*it.x1-dx*it.y1!==c)return false;
  const t1=(it.x1*dx+it.y1*dy)/den,t2=(it.x2*dx+it.y2*dy)/den;
  return Math.min(Math.max(s1,s2),Math.max(t1,t2))>Math.max(Math.min(s1,s2),Math.min(t1,t2))})}
function fenceOffsets(it){
 for(const b of platBlocks()){
  if(b.dx&&b.dy)continue;
  const horiz=b.dy===0;
  const rx1=horiz?b.cx-b.lenCells/2:b.cx-b.rows/2, rx2=horiz?b.cx+b.lenCells/2:b.cx+b.rows/2;
  const ry1=horiz?b.cy-b.rows/2:b.cy-b.lenCells/2, ry2=horiz?b.cy+b.rows/2:b.cy+b.lenCells/2;
  if(it.y1===it.y2&&it.y1>=ry1&&it.y1<=ry2&&
     Math.min(Math.max(it.x1,it.x2),rx2)>Math.max(Math.min(it.x1,it.x2),rx1)){
   if(it.y1===ry1)return[[0,5]];
   if(it.y1===ry2)return[[0,-5]];
   return[[0,-9],[0,9]]}
  if(it.x1===it.x2&&it.x1>=rx1&&it.x1<=rx2&&
     Math.min(Math.max(it.y1,it.y2),ry2)>Math.max(Math.min(it.y1,it.y2),ry1)){
   if(it.x1===rx1)return[[5,0]];
   if(it.x1===rx2)return[[-5,0]];
   return[[-9,0],[9,0]]}}
 return[[0,0]]}
function drawFence(it){
 const dx=Math.sign(it.x2-it.x1),dy=Math.sign(it.y2-it.y1),
       n=Math.abs(it.x2-it.x1)+Math.abs(it.y2-it.y1);
 fenceOffsets(it).forEach(([ox,oy])=>{
  el("line",{x1:it.x1*G+ox,y1:it.y1*G+oy,x2:it.x2*G+ox,y2:it.y2*G+oy,stroke:"#c0392b","stroke-width":3,"stroke-dasharray":"7 3"});
  for(let i=0;i<=n;i++){const px=(it.x1+dx*i)*G+ox,py=(it.y1+dy*i)*G+oy;
   el("line",{x1:px+dy*7,y1:py-dx*7,x2:px-dy*7,y2:py+dx*7,stroke:"#c0392b","stroke-width":3})}})}
function drawPlatBlocks(){
 const rects=[];
 platBlocks().forEach(b=>{
  if(b.dx&&b.dy){ /* 斜めホームは今まで通り */
   const ang=Math.atan2(b.dy,b.dx)*180/Math.PI,len=b.lenCells*G,hgt=b.rows*G-4;
   const tr="translate("+b.cx*G+","+b.cy*G+") rotate("+ang+")";
   el("rect",{x:-len/2+2,y:-hgt/2,width:len-4,height:hgt,rx:4,fill:"var(--plat)","fill-opacity":.85,stroke:"var(--ac)","stroke-width":1.5,transform:tr});
   if(b.w&1)el("line",{x1:-len/2+3,y1:hgt/2-3,x2:len/2-3,y2:hgt/2-3,stroke:"#fff","stroke-width":3,"stroke-linecap":"round",transform:tr});
   if(b.w&2)el("line",{x1:-len/2+3,y1:-hgt/2+3,x2:len/2-3,y2:-hgt/2+3,stroke:"#fff","stroke-width":3,"stroke-linecap":"round",transform:tr});
   return}
  /* 軸平行ホーム：線路が入った分だけ切る（切り欠きホーム対応） */
  const horiz=b.dy===0;
  const rx1=horiz?b.cx-b.lenCells/2:b.cx-b.rows/2, rx2=horiz?b.cx+b.lenCells/2:b.cx+b.rows/2;
  const ry1=horiz?b.cy-b.rows/2:b.cy-b.lenCells/2, ry2=horiz?b.cy+b.rows/2:b.cy+b.lenCells/2;
  rects.push({rx1,rx2,ry1,ry2});
  const xsS=new Set([rx1,rx2]),ysS=new Set([ry1,ry2]);
  items.forEach(it=>{
   if(it.t!=="line")return;
   if(it.x1===it.x2&&it.x1>=rx1&&it.x1<=rx2&&
      Math.min(Math.max(it.y1,it.y2),ry2)>Math.max(Math.min(it.y1,it.y2),ry1)){
    xsS.add(it.x1);
    ysS.add(Math.max(ry1,Math.min(it.y1,it.y2)));ysS.add(Math.min(ry2,Math.max(it.y1,it.y2)))}
   if(it.y1===it.y2&&it.y1>=ry1&&it.y1<=ry2&&
      Math.min(Math.max(it.x1,it.x2),rx2)>Math.max(Math.min(it.x1,it.x2),rx1)){
    ysS.add(it.y1);
    xsS.add(Math.max(rx1,Math.min(it.x1,it.x2)));xsS.add(Math.min(rx2,Math.max(it.x1,it.x2)))}});
  const xs=[...xsS].sort((a,c)=>a-c),ys=[...ysS].sort((a,c)=>a-c);
  const nearDir=[-b.dy,b.dx];
  const edgeW=(dirx,diry,isCut)=>{
   if(isCut)return b.wAuto;
   const bit=(dirx===nearDir[0]&&diry===nearDir[1])?1:2;
   return !!(b.w&bit)};
  for(let i=0;i<xs.length-1;i++)for(let j=0;j<ys.length-1;j++){
   const x1=xs[i],x2=xs[i+1],y1=ys[j],y2=ys[j+1];
   const tT=trackAlong(x1,y1,x2,y1),tB=trackAlong(x1,y2,x2,y2),
         tL=trackAlong(x1,y1,x1,y2),tR=trackAlong(x2,y1,x2,y2);
   const inL=x1===rx1?2:(tL?6:0),inR=x2===rx2?2:(tR?6:0),
         inT=y1===ry1?2:(tT?6:0),inB=y2===ry2?2:(tB?6:0);
   const px=x1*G+inL,py=y1*G+inT,pw=(x2-x1)*G-inL-inR,ph=(y2-y1)*G-inT-inB;
   if(pw<=0||ph<=0)continue;
   el("rect",{x:px,y:py,width:pw,height:ph,rx:3,fill:"var(--plat)","fill-opacity":.85});
   const outline=(x1p,y1p,x2p,y2p)=>el("line",{x1:x1p,y1:y1p,x2:x2p,y2:y2p,stroke:"var(--ac)","stroke-width":1.5});
   if(y1===ry1||tT)outline(px,py,px+pw,py);
   if(y2===ry2||tB)outline(px,py+ph,px+pw,py+ph);
   if(x1===rx1||tL)outline(px,py,px,py+ph);
   if(x2===rx2||tR)outline(px+pw,py,px+pw,py+ph);
   const white=(x1p,y1p,x2p,y2p)=>el("line",{x1:x1p,y1:y1p,x2:x2p,y2:y2p,stroke:"#fff","stroke-width":3,"stroke-linecap":"round"});
   if(horiz){
    if(edgeW(0,-1,y1>ry1&&tT)&&(y1===ry1||tT)&&(!b.wAuto||tT)&&!fenceAlong(x1,y1,x2,y1))white(px+1,py+3,px+pw-1,py+3);
    if(edgeW(0,1,y2<ry2&&tB)&&(y2===ry2||tB)&&(!b.wAuto||tB)&&!fenceAlong(x1,y2,x2,y2))white(px+1,py+ph-3,px+pw-1,py+ph-3)}
   else{
    if(edgeW(-1,0,x1>rx1&&tL)&&(x1===rx1||tL)&&(!b.wAuto||tL)&&!fenceAlong(x1,y1,x1,y2))white(px+3,py+1,px+3,py+ph-1);
    if(edgeW(1,0,x2<rx2&&tR)&&(x2===rx2||tR)&&(!b.wAuto||tR)&&!fenceAlong(x2,y1,x2,y2))white(px+pw-3,py+1,px+pw-3,py+ph-1)}}});
 /* 行き止まりの奥は上と下（左右）のホームを繋げる */
 const subtract=(lo,hi,cuts)=>{
  let segs=[[lo,hi]];
  cuts.forEach(([f1,f2])=>{
   const next=[];
   segs.forEach(([a,c])=>{
    if(f2<=a||f1>=c){next.push([a,c]);return}
    if(f1>a)next.push([a,f1]);
    if(f2<c)next.push([f2,c])});
   segs=next});
  return segs.filter(([a,c])=>c>a)};
 for(let i=0;i<rects.length;i++)for(let j=i+1;j<rects.length;j++){
  const a=rects[i],c=rects[j];
  if(a.ry2===c.ry1||c.ry2===a.ry1){
   const y=a.ry2===c.ry1?a.ry2:c.ry2;
   const lo=Math.max(a.rx1,c.rx1),hi=Math.min(a.rx2,c.rx2);
   if(hi>lo){
    const cuts=items.filter(it=>it.t==="line"&&it.y1===it.y2&&it.y1===y)
      .map(it=>[Math.min(it.x1,it.x2),Math.max(it.x1,it.x2)]);
    subtract(lo,hi,cuts).forEach(([x1,x2])=>
     el("rect",{x:x1*G,y:y*G-3,width:(x2-x1)*G,height:6,fill:"var(--plat)","fill-opacity":.85}))}}
  if(a.rx2===c.rx1||c.rx2===a.rx1){
   const x=a.rx2===c.rx1?a.rx2:c.rx2;
   const lo=Math.max(a.ry1,c.ry1),hi=Math.min(a.ry2,c.ry2);
   if(hi>lo){
    const cuts=items.filter(it=>it.t==="line"&&it.x1===it.x2&&it.x1===x)
      .map(it=>[Math.min(it.y1,it.y2),Math.max(it.y1,it.y2)]);
    subtract(lo,hi,cuts).forEach(([y1,y2])=>
     el("rect",{x:x*G-3,y:y1*G,width:6,height:(y2-y1)*G,fill:"var(--plat)","fill-opacity":.85}))}}}}
/* 乗れる判定：線路で切られていなければ一つのホームとして数える */
function buildPlatJudgement(){
 platAt=new Map();
 const cells=[]; /* {x1,y1,x2,y2,b} 軸平行ブロックを線路で割った小片 */
 const diag=[];
 platBlocks().forEach(b=>{
  if(b.dx&&b.dy){diag.push(b);return}
  const horiz=b.dy===0;
  const rx1=horiz?b.cx-b.lenCells/2:b.cx-b.rows/2, rx2=horiz?b.cx+b.lenCells/2:b.cx+b.rows/2;
  const ry1=horiz?b.cy-b.rows/2:b.cy-b.lenCells/2, ry2=horiz?b.cy+b.rows/2:b.cy+b.lenCells/2;
  const xsS=new Set([rx1,rx2]),ysS=new Set([ry1,ry2]);
  items.forEach(it=>{
   if(it.t!=="line")return;
   if(it.x1===it.x2&&it.x1>rx1&&it.x1<rx2&&
      Math.min(Math.max(it.y1,it.y2),ry2)>Math.max(Math.min(it.y1,it.y2),ry1)){
    xsS.add(it.x1);
    ysS.add(Math.max(ry1,Math.min(it.y1,it.y2)));ysS.add(Math.min(ry2,Math.max(it.y1,it.y2)))}
   if(it.y1===it.y2&&it.y1>ry1&&it.y1<ry2&&
      Math.min(Math.max(it.x1,it.x2),rx2)>Math.max(Math.min(it.x1,it.x2),rx1)){
    ysS.add(it.y1);
    xsS.add(Math.max(rx1,Math.min(it.x1,it.x2)));xsS.add(Math.min(rx2,Math.max(it.x1,it.x2)))}});
  const xs=[...xsS].sort((a,c)=>a-c),ys=[...ysS].sort((a,c)=>a-c);
  for(let i=0;i<xs.length-1;i++)for(let j=0;j<ys.length-1;j++)
   cells.push({x1:xs[i],y1:ys[j],x2:xs[i+1],y2:ys[j+1],b,rx1,rx2,ry1,ry2,horiz})});
 /* 小片同士：辺を共有し、その辺に線路がなければ同じホーム */
 const comp=cells.map((_,i)=>i);
 const find=i=>comp[i]===i?i:(comp[i]=find(comp[i]));
 const union=(i,j)=>{comp[find(i)]=find(j)};
 /* 頭端式：線路がホームの範囲内で終わっていれば、長さが違っても同じホーム */
 const terminalAlong=(x1,y1,x2,y2,lo,hi)=>{
  const horiz=y1===y2;
  return items.some(it=>{
   if(it.t!=="line")return false;
   if(horiz?!(it.y1===it.y2&&it.y1===y1):!(it.x1===it.x2&&it.x1===x1))return false;
   const t1=horiz?it.x1:it.y1,t2=horiz?it.x2:it.y2;
   const overlap=Math.min(Math.max(t1,t2),horiz?x2:y2)>Math.max(Math.min(t1,t2),horiz?x1:y1);
   return overlap&&((t1>lo&&t1<hi)||(t2>lo&&t2<hi))})};
 for(let i=0;i<cells.length;i++)for(let j=i+1;j<cells.length;j++){
  const a=cells[i],c=cells[j];
  if(a.x2===c.x1||c.x2===a.x1){
   const x=a.x2===c.x1?a.x2:c.x2,y1=Math.max(a.y1,c.y1),y2=Math.min(a.y2,c.y2);
   if(y2>y1&&(!trackAlong(x,y1,x,y2)||
      terminalAlong(x,y1,x,y2,Math.min(a.ry1,c.ry1),Math.max(a.ry2,c.ry2))))union(i,j)}
  if(a.y2===c.y1||c.y2===a.y1){
   const y=a.y2===c.y1?a.y2:c.y2,x1=Math.max(a.x1,c.x1),x2=Math.min(a.x2,c.x2);
   if(x2>x1&&(!trackAlong(x1,y,x2,y)||
      terminalAlong(x1,y,x2,y,Math.min(a.rx1,c.rx1),Math.max(a.rx2,c.rx2))))union(i,j)}}
 const addNodes=(x1,y1,x2,y2,id)=>{
  /* 柵のある区間を除いて判定ノードを置く */
  const horiz=y1===y2,lo=horiz?Math.min(x1,x2):Math.min(y1,y2),hi=horiz?Math.max(x1,x2):Math.max(y1,y2);
  let segs=[[lo,hi]];
  items.forEach(it=>{
   if(it.t!=="fence")return;
   if(horiz?!(it.y1===it.y2&&it.y1===y1):!(it.x1===it.x2&&it.x1===x1))return;
   const f1=horiz?Math.min(it.x1,it.x2):Math.min(it.y1,it.y2),
         f2=horiz?Math.max(it.x1,it.x2):Math.max(it.y1,it.y2);
   const next=[];
   segs.forEach(([a,c])=>{
    if(f2<=a||f1>=c){next.push([a,c]);return}
    if(f1>a)next.push([a,f1]);
    if(f2<c)next.push([f2,c])});
   segs=next});
  segs.forEach(([a,c])=>{
   for(let t=a;t<=c;t++){
    const k=horiz?K(t,y1):K(x1,t);
    if(!platAt.has(k))platAt.set(k,new Set());
    platAt.get(k).add(id)}})};
 cells.forEach((cell,i)=>{
  const b=cell.b,id=find(i),nearDir=[-b.dy,b.dx];
  const outerBit=(dirx,diry)=>(dirx===nearDir[0]&&diry===nearDir[1])?1:2;
  const edge=(x1,y1,x2,y2,dirx,diry,isOuter)=>{
   const onTrack=trackAlong(x1,y1,x2,y2);
   if(isOuter){if(!(b.w&outerBit(dirx,diry)))return;
    if(b.wAuto&&!onTrack)return}
   else if(!(b.wAuto&&onTrack))return;
   addNodes(x1,y1,x2,y2,id)};
  if(cell.horiz){
   edge(cell.x1,cell.y1,cell.x2,cell.y1,0,-1,cell.y1===cell.ry1);
   edge(cell.x1,cell.y2,cell.x2,cell.y2,0,1,cell.y2===cell.ry2);
   if(cell.x1>cell.rx1)edge(cell.x1,cell.y1,cell.x1,cell.y2,-1,0,false);
   if(cell.x2<cell.rx2)edge(cell.x2,cell.y1,cell.x2,cell.y2,1,0,false)}
  else{
   edge(cell.x1,cell.y1,cell.x1,cell.y2,-1,0,cell.x1===cell.rx1);
   edge(cell.x2,cell.y1,cell.x2,cell.y2,1,0,cell.x2===cell.rx2);
   if(cell.y1>cell.ry1)edge(cell.x1,cell.y1,cell.x2,cell.y1,0,-1,false);
   if(cell.y2<cell.ry2)edge(cell.x1,cell.y2,cell.x2,cell.y2,0,1,false)}});
 diag.forEach((b,di)=>{
  const it=b.items[0],id="d"+di;
  if(b.w&1)addNodes(it.x1,it.y1,it.x2,it.y2,id);
  if(b.w&2)addNodes(it.x1+b.dy,it.y1-b.dx,it.x2+b.dy,it.y2-b.dx,id)});
 nPlat=new Set(cells.map((_,i)=>find(i))).size+diag.length}
/* 置いたホームをクリックすると、近い側の白線を付け外しできる */
let platDown=null;
cv.addEventListener("pointerdown",e=>{platDown={x:e.clientX,y:e.clientY}});
cv.addEventListener("pointerup",e=>{
 if(tool!=="plat"||!platDown)return;
 const moved=Math.hypot(e.clientX-platDown.x,e.clientY-platDown.y);platDown=null;
 if(moved>6)return;
 const q=rawSnap(e);
 for(const b of platBlocks()){
  const L=Math.hypot(b.dx,b.dy)||1,ux=b.dx/L,uy=b.dy/L;
  const rx=q.x-b.cx,ry=q.y-b.cy,lx=rx*ux+ry*uy,ly=-rx*uy+ry*ux;
  if(Math.abs(lx)<=b.lenCells/2+.1&&Math.abs(ly)<=b.rows/2+.1){
   push();const nw=b.w^(ly>=0?1:2);
   b.items.forEach(it=>it.w=nw);
   st0=null;dragFrom=null;commit();
   msg.textContent="ホームの白線："+(nw===3?"両方":nw===2?"上のみ":nw===1?"下のみ":"なし");
   return}}});
/* 駅名入力：中央に大きく表示し、既存の駅をタップで変更もできる */
function askName(cb,init,label){
 const old=document.getElementById("nmWrap");if(old)old.remove();
 const wrap=document.createElement("div");wrap.id="nmWrap";
 wrap.style.cssText="position:fixed;inset:0;z-index:1000;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,.35)";
 const card=document.createElement("div");
 card.style.cssText="background:var(--panel);color:var(--fg);border:1px solid var(--bd);border-radius:12px;padding:16px;width:min(320px,86vw);box-shadow:0 8px 30px rgba(0,0,0,.3)";
 const title=document.createElement("div");
 title.textContent=label||"駅名を入力";
 title.style.cssText="font-weight:700;margin-bottom:10px";
 const i=document.createElement("input");i.id="nm";i.type="text";
 i.value=init||"";i.placeholder=(label||"駅名を入力").replace("を入力","");
 i.style.cssText="width:100%;box-sizing:border-box;font-size:16px;padding:10px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--fg)";
 const row=document.createElement("div");
 row.style.cssText="display:flex;gap:8px;margin-top:12px";
 const ok=document.createElement("button");ok.textContent="OK";
 ok.style.cssText="flex:1;padding:12px;border:0;border-radius:8px;background:var(--ac);color:#fff;font-size:15px;cursor:pointer";
 const cancel=document.createElement("button");cancel.textContent="キャンセル";
 cancel.style.cssText="flex:1;padding:12px;border:1px solid var(--bd);border-radius:8px;background:var(--panel);color:var(--fg);font-size:15px;cursor:pointer";
 let done=false;
 const end=v=>{if(done)return;done=true;wrap.remove();if(v!==null)cb(v.trim())};
 ok.onclick=()=>end(i.value);
 cancel.onclick=()=>end(null);
 wrap.onclick=e=>{if(e.target===wrap)end(null)};
 i.onkeydown=ev=>{ev.stopPropagation();
  if(ev.key==="Enter"&&!ev.isComposing)end(i.value);
  else if(ev.key==="Escape")end(null)};
 row.append(ok,cancel);card.append(title,i,row);wrap.appendChild(card);
 document.body.appendChild(wrap);
 setTimeout(()=>{i.focus();i.select()},0)}
let stnDown=null;
cv.addEventListener("pointerdown",e=>{stnDown={x:e.clientX,y:e.clientY}});
cv.addEventListener("pointerup",e=>{
 if(tool!=="stn"||!stnDown)return;
 const moved=Math.hypot(e.clientX-stnDown.x,e.clientY-stnDown.y);stnDown=null;
 if(moved>6)return;
 const q=rawSnap(e);
 const it=[...items].reverse().find(x=>x.t==="stn"&&q.x>=x.x1&&q.x<=x.x2&&q.y>=x.y1&&q.y<=x.y2);
 if(!it)return;
 st0=null;dragFrom=null;draw();
 askName(v=>{push();it.s=v;commit()},it.s||"","駅名を入力")});
const baseDate=new Date();baseDate.setHours(0,0,0,0);
function updDate(){const d=new Date(baseDate);
 d.setDate(d.getDate()+Math.floor((300+clk)/1440));
 $("dateEl").textContent=d.toLocaleDateString("ja-JP",{year:"numeric",month:"long",day:"numeric",weekday:"short"})}
updDate();
if(ls("g","haisen-tutorial-done")!=="1"){tutWelcome=true;tutShow()}
</script>
</body>
</html>
