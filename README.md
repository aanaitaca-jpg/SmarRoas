
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SmartPost</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Fraunces:ital,wght@0,700;1,400&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<style>
:root{
  --bg:#f5f5f7;--bg2:#fff;--bg3:#f0f0f3;--bg4:#e8e8ed;
  --border:rgba(0,0,0,.07);--border2:rgba(0,0,0,.12);
  --text:#1a1a2e;--text2:#5a5a7a;--text3:#9898b8;
  --accent:#5b4cf5;--accent2:#7c6fef;--ag:rgba(91,76,245,.1);
  --green:#10b981;--gbg:rgba(16,185,129,.08);
  --amber:#f59e0b;--abg:rgba(245,158,11,.08);
  --red:#ef4444;--rbg:rgba(239,68,68,.08);
  --blue:#3b82f6;--bbg:rgba(59,130,246,.08);
  --r:12px;--rl:16px;--rxl:20px;
  --font:'Inter',sans-serif;
  --sh:0 1px 3px rgba(0,0,0,.06),0 4px 16px rgba(0,0,0,.04);
  --shm:0 4px 24px rgba(0,0,0,.08);
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:var(--font);background:var(--bg);color:var(--text);height:100vh;overflow:hidden;display:flex;font-size:14px;}
/* LOGIN */
#ls{position:fixed;inset:0;z-index:999;background:linear-gradient(135deg,#0f0c29,#302b63,#24243e);display:flex;align-items:center;justify-content:center;}
.lg1{position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(91,76,245,.25),transparent 70%);top:-100px;left:-100px;pointer-events:none;}
.lg2{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(124,111,239,.15),transparent 70%);bottom:-80px;right:-80px;pointer-events:none;}
.lbox{position:relative;z-index:1;width:400px;background:rgba(255,255,255,.05);backdrop-filter:blur(20px);border:1px solid rgba(255,255,255,.12);border-radius:24px;padding:36px 32px;animation:fu .4s ease;}
@keyframes fu{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
@keyframes fi{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}
.fi{animation:fi .25s ease forwards;}
@keyframes sp{to{transform:rotate(360deg)}}
.spin{animation:sp 1s linear infinite;display:inline-block;}
.llm{width:48px;height:48px;border-radius:13px;background:linear-gradient(135deg,var(--accent),#a598f7);display:flex;align-items:center;justify-content:center;margin:0 auto 10px;font-size:20px;color:#fff;box-shadow:0 8px 24px rgba(91,76,245,.4);}
.ln{font-family:'Fraunces',serif;font-size:26px;color:#fff;font-weight:700;text-align:center;}
.ls2{font-size:12px;color:rgba(255,255,255,.4);margin-top:4px;text-align:center;}
.ltabs{display:flex;background:rgba(255,255,255,.06);border-radius:10px;padding:3px;margin:20px 0;gap:3px;}
.ltab{flex:1;text-align:center;padding:8px;cursor:pointer;font-size:12px;font-weight:500;color:rgba(255,255,255,.4);border-radius:8px;transition:all .2s;}
.ltab.on{background:rgba(255,255,255,.12);color:#fff;}
.lf{margin-bottom:13px;}
.lf label{display:block;font-size:10px;font-weight:600;color:rgba(255,255,255,.4);margin-bottom:5px;letter-spacing:.08em;text-transform:uppercase;}
.lf input{width:100%;padding:11px 14px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.1);border-radius:var(--r);color:#fff;font-family:var(--font);font-size:13px;outline:none;transition:border-color .15s;}
.lf input::placeholder{color:rgba(255,255,255,.25);}
.lf input:focus{border-color:rgba(91,76,245,.7);}
.lfr{position:relative;}
.lfr input{padding-right:40px;}
.tpw{position:absolute;right:12px;top:50%;transform:translateY(-50%);cursor:pointer;color:rgba(255,255,255,.35);font-size:13px;background:none;border:none;}
.lbtn{width:100%;padding:12px;background:linear-gradient(135deg,var(--accent),#a598f7);color:#fff;border:none;border-radius:var(--r);font-family:var(--font);font-size:14px;font-weight:600;cursor:pointer;margin-top:6px;transition:opacity .15s;}
.lbtn:hover{opacity:.9;}
.lerr{font-size:11px;color:#f87171;text-align:center;margin-top:8px;min-height:16px;}
/* APP */
#app{display:none;width:100%;}
#app.on{display:flex;}
/* SIDEBAR */
.sb{width:220px;flex-shrink:0;background:var(--bg2);border-right:1px solid var(--border);display:flex;flex-direction:column;height:100vh;overflow-y:auto;}
.slw{padding:18px 18px 14px;border-bottom:1px solid var(--border);}
.slm{width:30px;height:30px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#a598f7);display:flex;align-items:center;justify-content:center;font-size:13px;color:#fff;margin-bottom:7px;}
.sln{font-family:'Fraunces',serif;font-size:17px;color:var(--text);font-weight:700;}
.sls{font-size:10px;color:var(--text3);margin-top:1px;}
.up{margin:10px 12px;background:var(--bg3);border-radius:var(--r);padding:9px 11px;display:flex;align-items:center;gap:9px;}
.uav{width:28px;height:28px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;}
.un{font-size:12px;font-weight:600;color:var(--text);overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.ur{font-size:10px;color:var(--text3);}
.ns{padding:5px 0;}
.nl{font-size:9px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--text3);padding:7px 18px 3px;}
.ni{display:flex;align-items:center;gap:9px;padding:8px 10px;cursor:pointer;color:var(--text2);font-size:13px;transition:all .12s;margin:1px 8px;border-radius:9px;}
.ni:hover{color:var(--text);background:var(--bg3);}
.ni.on{color:var(--accent);background:var(--ag);font-weight:500;}
.ni i{width:15px;text-align:center;font-size:13px;}
.nb{margin-left:auto;background:var(--accent);color:#fff;font-size:9px;padding:1px 5px;border-radius:8px;font-weight:700;}
.nd{color:var(--red)!important;}
.nd:hover{background:var(--rbg)!important;color:var(--red)!important;}
.pp{padding:10px 12px 14px;display:flex;flex-wrap:wrap;gap:5px;border-top:1px solid var(--border);margin-top:auto;}
.pp span{display:flex;align-items:center;gap:4px;padding:4px 9px;border-radius:20px;font-size:10px;font-weight:600;cursor:pointer;border:1px solid var(--border2);color:var(--text2);transition:all .12s;}
.pp span:hover,.pp span.on{border-color:var(--accent);background:var(--ag);color:var(--accent);}
/* MAIN */
.main{flex:1;display:flex;flex-direction:column;overflow:hidden;}
.tb{display:flex;align-items:center;gap:10px;padding:12px 22px;border-bottom:1px solid var(--border);background:var(--bg2);flex-shrink:0;}
.tbt{font-size:15px;font-weight:600;color:var(--text);flex:1;}
.btn{display:inline-flex;align-items:center;gap:6px;padding:7px 13px;border-radius:var(--r);font-size:12px;font-family:var(--font);cursor:pointer;border:1px solid var(--border2);background:var(--bg2);color:var(--text2);transition:all .12s;font-weight:500;box-shadow:var(--sh);}
.btn:hover{background:var(--bg3);color:var(--text);}
.btn.p{background:var(--accent);border-color:var(--accent);color:#fff;box-shadow:0 2px 8px rgba(91,76,245,.25);}
.btn.p:hover{background:#4a3de0;}
.btn.d{border-color:var(--red);color:var(--red);box-shadow:none;}
.btn.d:hover{background:var(--rbg);}
.btn.g{border-color:transparent;box-shadow:none;background:transparent;}
.btn.s{padding:5px 10px;font-size:11px;}
.btn.sc{border-color:var(--green);color:var(--green);box-shadow:none;}
.btn.sc:hover{background:var(--gbg);}
.ct{flex:1;overflow-y:auto;padding:22px;background:var(--bg);}
.vw{display:none;}
.vw.on{display:block;}
/* CARDS */
.card{background:var(--bg2);border:1px solid var(--border);border-radius:var(--rl);padding:20px;margin-bottom:16px;box-shadow:var(--sh);}
.ct2{font-size:13px;font-weight:600;color:var(--text);margin-bottom:16px;display:flex;align-items:center;gap:8px;}
.ct2 i{color:var(--accent);font-size:14px;}
.mts{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:20px;}
.mc{background:var(--bg2);border:1px solid var(--border);border-radius:var(--rl);padding:18px 20px;box-shadow:var(--sh);}
.mci{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:16px;margin-bottom:12px;}
.mcl{font-size:11px;color:var(--text3);font-weight:500;margin-bottom:4px;}
.mcv{font-size:24px;font-weight:700;color:var(--text);letter-spacing:-.5px;margin-bottom:4px;}
.mcd{font-size:11px;font-weight:500;}
.up2{color:var(--green);}.dn{color:var(--red);}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
.g3{display:grid;grid-template-columns:2fr 1fr;gap:16px;}
.sh{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px;}
.st{font-family:'Fraunces',serif;font-size:20px;color:var(--text);font-weight:700;}
.st em{font-style:italic;color:var(--accent);}
/* BADGES */
.bdg{display:inline-flex;align-items:center;gap:3px;padding:3px 8px;border-radius:20px;font-size:10px;font-weight:600;}
.bg{background:var(--gbg);color:var(--green);}
.ba{background:var(--abg);color:var(--amber);}
.br{background:var(--rbg);color:var(--red);}
.bb{background:var(--bbg);color:var(--blue);}
.bac{background:var(--ag);color:var(--accent);}
/* INPUTS */
input,select,textarea{background:var(--bg3);border:1px solid var(--border2);border-radius:var(--r);color:var(--text);font-family:var(--font);font-size:13px;padding:9px 12px;outline:none;transition:border-color .15s;}
input:focus,select:focus,textarea:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--ag);}
select option{background:#fff;}
/* TOGGLE */
.tog{width:36px;height:20px;border-radius:10px;background:var(--bg4);border:1px solid var(--border2);position:relative;transition:background .2s;cursor:pointer;flex-shrink:0;}
.tog.on{background:var(--green);border-color:var(--green);}
.tog::after{content:'';position:absolute;width:14px;height:14px;background:#fff;border-radius:50%;top:2px;left:2px;transition:left .2s;}
.tog.on::after{left:18px;}
/* TIMELINE */
.tli{display:flex;gap:10px;padding-bottom:14px;position:relative;}
.tli:not(:last-child)::before{content:'';position:absolute;left:13px;top:28px;bottom:0;width:1px;background:var(--border);}
.tld{width:26px;height:26px;border-radius:50%;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:11px;}
.tlt{font-size:12px;font-weight:500;color:var(--text);}
.tls{font-size:11px;color:var(--text3);margin-top:1px;}
/* CALENDAR */
.cg{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;}
.cdl{text-align:center;font-size:10px;font-weight:700;color:var(--text3);letter-spacing:.06em;text-transform:uppercase;padding-bottom:10px;}
.cd{min-height:76px;background:var(--bg3);border:1px solid var(--border);border-radius:10px;padding:7px;cursor:pointer;transition:all .12s;}
.cd:hover{background:var(--bg2);border-color:var(--accent);}
.cd.td{border-color:var(--accent);background:var(--ag);}
.cd.td .cdn{color:var(--accent);font-weight:700;}
.cd.om{opacity:.3;}
.cdn{font-size:11px;color:var(--text2);font-weight:500;margin-bottom:4px;}
.cp{font-size:9px;padding:2px 5px;border-radius:4px;margin-bottom:2px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;font-weight:500;}
.cp.ig{background:rgba(228,64,95,.12);color:#c0264a;}
.cp.tt{background:rgba(30,30,50,.08);color:#444;}
.cp.yt{background:rgba(255,0,0,.1);color:#cc0000;}
.cp.fb{background:rgba(24,119,242,.1);color:#1060cc;}
.cp.li{background:rgba(10,102,194,.1);color:#084e97;}
/* POST ITEM */
.pi{display:flex;gap:14px;padding:13px 16px;border:1px solid var(--border);border-radius:var(--r);background:var(--bg2);margin-bottom:10px;cursor:pointer;transition:all .12s;box-shadow:var(--sh);}
.pi:hover{border-color:var(--accent);}
.pt{width:48px;height:48px;border-radius:10px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:20px;}
/* SETTINGS */
.sr{display:flex;align-items:center;gap:14px;padding:13px 0;border-bottom:1px solid var(--border);}
.sr:last-child{border-bottom:none;}
.sl{flex:1;}
.slt{font-size:13px;color:var(--text);font-weight:500;}
.sls{font-size:11px;color:var(--text3);margin-top:2px;}
.sstit{font-size:11px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;color:var(--text3);margin-bottom:4px;padding-bottom:10px;border-bottom:1px solid var(--border);}
/* ROI */
.rir{display:flex;gap:12px;margin-bottom:16px;flex-wrap:wrap;}
.rig{flex:1;min-width:160px;}
.rig label{display:block;font-size:11px;font-weight:600;color:var(--text3);margin-bottom:6px;}
.rig input,.rig select{width:100%;}
.rrc{background:linear-gradient(135deg,#5b4cf5,#7c6fef,#a598f7);border-radius:var(--rl);padding:24px;color:#fff;margin-bottom:16px;box-shadow:0 8px 32px rgba(91,76,245,.25);}
.rrg{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;}
.rrv{font-size:22px;font-weight:700;margin-bottom:4px;letter-spacing:-.5px;}
.rrl{font-size:10px;opacity:.7;font-weight:500;}
.aib{background:var(--ag);border:1px solid rgba(91,76,245,.2);border-radius:var(--r);padding:14px 16px;}
.ait{font-size:11px;font-weight:700;color:var(--accent);margin-bottom:8px;display:flex;align-items:center;gap:6px;}
.aii{font-size:12px;color:var(--text2);padding:5px 0;border-bottom:1px solid var(--border);display:flex;align-items:flex-start;gap:8px;line-height:1.5;}
.aii:last-child{border-bottom:none;}
.aii i{color:var(--accent);font-size:12px;margin-top:2px;flex-shrink:0;}
/* FUNNEL */
.fr{display:flex;align-items:center;gap:12px;margin-bottom:10px;}
.flb{width:100px;font-size:12px;color:var(--text2);flex-shrink:0;}
.fbb{flex:1;height:26px;background:var(--bg3);border-radius:6px;overflow:hidden;}
.ff{height:100%;border-radius:6px;display:flex;align-items:center;padding-left:10px;font-size:11px;font-weight:600;}
.fn{font-size:12px;color:var(--text3);width:44px;text-align:right;}
/* MODAL */
.mo{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:200;display:none;align-items:center;justify-content:center;backdrop-filter:blur(4px);}
.mo.on{display:flex;}
.mb{background:var(--bg2);border:1px solid var(--border2);border-radius:20px;padding:28px;width:500px;max-height:90vh;overflow-y:auto;box-shadow:var(--shm);animation:fu .25s ease;}
.mb.w{width:600px;}
.mbt{font-family:'Fraunces',serif;font-size:18px;color:var(--text);font-weight:700;margin-bottom:20px;display:flex;align-items:center;justify-content:space-between;}
.mf{margin-bottom:12px;}
.mf label{display:block;font-size:11px;font-weight:600;color:var(--text3);margin-bottom:5px;}
.mf input,.mf select,.mf textarea{width:100%;}
.mf textarea{resize:vertical;min-height:80px;}
.ma{display:flex;gap:10px;margin-top:20px;justify-content:flex-end;}
.mg{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.msec{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.07em;color:var(--text3);margin:16px 0 10px;padding-top:16px;border-top:1px solid var(--border);}
/* AI PANEL */
.aip{position:fixed;right:0;top:0;bottom:0;width:360px;background:var(--bg2);border-left:1px solid var(--border2);display:flex;flex-direction:column;z-index:100;transform:translateX(100%);transition:transform .3s ease;box-shadow:-8px 0 32px rgba(0,0,0,.08);}
.aip.on{transform:translateX(0);}
.aih{padding:16px 18px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px;}
.aim{flex:1;overflow-y:auto;padding:14px;display:flex;flex-direction:column;gap:10px;}
.amsg{padding:10px 13px;border-radius:12px;font-size:12px;line-height:1.6;max-width:90%;}
.amsg.u{background:var(--accent);color:#fff;align-self:flex-end;border-radius:12px 12px 2px 12px;}
.amsg.b{background:var(--bg3);color:var(--text);border:1px solid var(--border);align-self:flex-start;border-radius:12px 12px 12px 2px;}
.aiw{padding:12px 14px;border-top:1px solid var(--border);display:flex;gap:8px;}
.aiw textarea{flex:1;background:var(--bg3);border:1px solid var(--border2);border-radius:var(--r);color:var(--text);font-family:var(--font);font-size:12px;padding:8px 12px;resize:none;height:56px;outline:none;}
/* MISC */
.adr{background:var(--ag);border:1px solid rgba(91,76,245,.2);border-radius:var(--r);padding:14px 16px;font-size:12px;color:var(--text2);line-height:1.7;display:none;margin-top:12px;white-space:pre-wrap;}
.pw{height:6px;background:var(--bg3);border-radius:4px;overflow:hidden;margin-top:4px;}
.pf{height:100%;border-radius:4px;}
.es{text-align:center;padding:48px 24px;color:var(--text3);}
.es i{font-size:40px;opacity:.3;display:block;margin-bottom:16px;}
.es h3{font-size:15px;font-weight:600;color:var(--text2);margin-bottom:8px;}
.es p{font-size:13px;line-height:1.6;max-width:320px;margin:0 auto 20px;}
.mi{display:flex;align-items:center;gap:12px;padding:12px 14px;border:1px solid var(--border);border-radius:var(--r);background:var(--bg2);margin-bottom:10px;box-shadow:var(--sh);}
.cr{display:flex;align-items:center;gap:14px;padding:13px 16px;border:1px solid var(--border);border-radius:var(--r);background:var(--bg2);margin-bottom:8px;box-shadow:var(--sh);}
.ca{width:38px;height:38px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;flex-shrink:0;}
.ic{background:var(--bg2);border:1px solid var(--border);border-radius:var(--r);padding:14px;cursor:pointer;transition:all .12s;box-shadow:var(--sh);}
.ic:hover{border-color:var(--accent);}
.ict{font-size:9px;padding:2px 7px;border-radius:10px;background:var(--ag);color:var(--accent);font-weight:700;margin-top:8px;display:inline-block;}
.lc{background:var(--bg2);border:1px solid var(--border);border-radius:var(--rxl);padding:32px;text-align:center;max-width:400px;margin:60px auto;box-shadow:var(--shm);}
::-webkit-scrollbar{width:4px;height:4px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--bg4);border-radius:4px;}
</style>
</head>
<body>
<!-- LOGIN -->
<div id="ls">
  <div class="lg1"></div><div class="lg2"></div>
  <div class="lbox">
    <div class="llm"><i class="fa-solid fa-bolt-lightning"></i></div>
    <div class="ln">SmartPost</div>
    <div class="ls2">Marketing inteligente para o seu negócio</div>
    <div class="ltabs">
      <div class="ltab on" id="te" onclick="swTab('e')"><i class="fa-solid fa-building" style="margin-right:5px"></i>Empresa</div>
      <div class="ltab" id="ta" onclick="swTab('a')"><i class="fa-solid fa-shield-halved" style="margin-right:5px"></i>Administrador</div>
    </div>
    <div id="fe">
      <div class="lf"><label>Código de Acesso</label>
        <input type="text" id="ic" placeholder="AG123000" maxlength="9" oninput="this.value=this.value.toUpperCase()">
      </div>
      <button class="lbtn" onclick="lEmp()"><i class="fa-solid fa-arrow-right-to-bracket" style="margin-right:7px"></i>Entrar</button>
      <div class="lerr" id="ee"></div>
    </div>
    <div id="fa" style="display:none">
      <div class="lf"><label>E-mail</label><input type="email" id="iem" placeholder="seu@email.com"></div>
      <div class="lf"><label>Senha</label>
        <div class="lfr">
          <input type="password" id="isnh" placeholder="••••••••" onkeydown="if(event.key==='Enter')lAdm()">
          <button class="tpw" onclick="tpwv()"><i class="fa-solid fa-eye" id="pwe"></i></button>
        </div>
      </div>
      <button class="lbtn" onclick="lAdm()"><i class="fa-solid fa-shield-halved" style="margin-right:7px"></i>Acessar Painel ADM</button>
      <div class="lerr" id="ea"></div>
    </div>
  </div>
</div>

<!-- APP -->
<div id="app">
  <!-- SIDEBAR -->
  <div class="sb">
    <div class="slw">
      <div class="slm"><i class="fa-solid fa-bolt-lightning"></i></div>
      <div class="sln">SmartPost</div>
      <div class="sls" id="stag"></div>
    </div>
    <div class="up">
      <div class="uav" id="sav"></div>
      <div><div class="un" id="sun"></div><div class="ur" id="sur"></div></div>
    </div>
    <!-- NAV ADM -->
    <div id="nva" style="display:none">
      <div class="ns">
        <div class="nl">Administrador</div>
        <div class="ni on" onclick="nv('admd',this)"><i class="fa-solid fa-chart-pie"></i>Painel Geral</div>
        <div class="ni" onclick="nv('adme',this)"><i class="fa-solid fa-building"></i>Empresas<span class="nb" id="bne">0</span></div>
        <div class="ni" onclick="nv('admc',this)"><i class="fa-solid fa-key"></i>Códigos de Acesso</div>
        <div class="ni" onclick="nv('cfg',this)"><i class="fa-solid fa-gear"></i>Configurações</div>
        <div class="ni nd" onclick="clgt()"><i class="fa-solid fa-right-from-bracket"></i>Sair</div>
      </div>
    </div>
    <!-- NAV EMPRESA -->
    <div id="nve" style="display:none">
      <div class="ns">
        <div class="nl">Visão Geral</div>
        <div class="ni on" onclick="nv('dash',this)"><i class="fa-solid fa-chart-pie"></i>Dashboard</div>
      </div>
      <div class="ns">
        <div class="nl">Conteúdo</div>
        <div class="ni" onclick="nv('cal',this)"><i class="fa-solid fa-calendar-days"></i>Calendário</div>
        <div class="ni" onclick="nv('pos',this)"><i class="fa-solid fa-pen-to-square"></i>Postagens<span class="nb" id="bnp">0</span></div>
        <div class="ni" onclick="nv('ide',this)"><i class="fa-solid fa-lightbulb"></i>Ideias IA</div>
      </div>
      <div class="ns">
        <div class="nl">Financeiro</div>
        <div class="ni" onclick="nv('mid',this)"><i class="fa-solid fa-rectangle-ad"></i>Mídias & Campanhas</div>
        <div class="ni" onclick="nv('roi',this)"><i class="fa-solid fa-chart-line"></i>ROI & ROAS</div>
        <div class="ni" onclick="nv('seo',this)"><i class="fa-solid fa-magnifying-glass-chart"></i>SEO</div>
      </div>
      <div class="ns">
        <div class="nl">Relacionamento</div>
        <div class="ni" onclick="nv('jor',this)"><i class="fa-solid fa-route"></i>Jornada</div>
        <div class="ni" onclick="nv('dic',this)"><i class="fa-solid fa-wand-magic-sparkles"></i>IA — Posts</div>
      </div>
      <div class="ns">
        <div class="nl">Conta</div>
        <div class="ni" onclick="nv('int',this)"><i class="fa-solid fa-plug-circle-bolt"></i>Integrações</div>
        <div class="ni" onclick="nv('cfg',this)"><i class="fa-solid fa-gear"></i>Configurações</div>
        <div class="ni nd" onclick="clgt()"><i class="fa-solid fa-right-from-bracket"></i>Sair</div>
      </div>
      <div class="pp">
        <span class="on" onclick="this.classList.toggle('on')"><i class="fa-brands fa-instagram" style="color:#e4405f"></i>IG</span>
        <span class="on" onclick="this.classList.toggle('on')"><i class="fa-brands fa-tiktok"></i>TT</span>
        <span class="on" onclick="this.classList.toggle('on')"><i class="fa-brands fa-youtube" style="color:red"></i>YT</span>
        <span onclick="this.classList.toggle('on')"><i class="fa-brands fa-facebook" style="color:#1877f2"></i>FB</span>
        <span onclick="this.classList.toggle('on')"><i class="fa-brands fa-linkedin" style="color:#0a66c2"></i>LI</span>
      </div>
    </div>
  </div>

  <!-- MAIN -->
  <div class="main">
    <div class="tb">
      <div class="tbt" id="pgt">Dashboard</div>
      <button class="btn" onclick="openAI()" id="bai" style="display:none"><i class="fa-solid fa-robot"></i>IA Assistente</button>
      <button class="btn p" id="bnw" style="display:none" onclick="opPost()"><i class="fa-solid fa-plus"></i>Novo Post</button>
    </div>
    <div class="ct">

      <!-- DASHBOARD -->
      <div class="vw on" id="vdash">
        <div id="obarea"></div>
        <div class="mts">
          <div class="mc"><div class="mci" style="background:#e8f5e9"><i class="fa-solid fa-sack-dollar" style="color:var(--green)"></i></div><div class="mcl">Investido no Mês</div><div class="mcv" id="dinv">R$ 0</div><div class="mcd" id="dinvs" style="color:var(--text3)">Nenhuma mídia</div></div>
          <div class="mc"><div class="mci" style="background:var(--ag)"><i class="fa-solid fa-chart-line" style="color:var(--accent)"></i></div><div class="mcl">Retorno Estimado</div><div class="mcv" id="dret">R$ 0</div><div class="mcd up2" id="droas">—</div></div>
          <div class="mc"><div class="mci" style="background:var(--abg)"><i class="fa-solid fa-bullseye" style="color:var(--amber)"></i></div><div class="mcl">Leads Gerados</div><div class="mcv" id="dlead">0</div><div class="mcd" id="dcac" style="color:var(--text3)">—</div></div>
          <div class="mc"><div class="mci" style="background:var(--bbg)"><i class="fa-solid fa-calendar-check" style="color:var(--blue)"></i></div><div class="mcl">Posts Agendados</div><div class="mcv" id="dpost">0</div><div class="mcd up2">este mês</div></div>
        </div>
        <div class="g3">
          <div>
            <div class="card"><div class="ct2"><i class="fa-solid fa-brain"></i>Insights da IA</div><div id="dins"></div></div>
            <div class="card"><div class="ct2"><i class="fa-solid fa-fire"></i>Próximos Posts</div><div id="dprox"></div></div>
          </div>
          <div>
            <div class="card" style="margin-bottom:16px"><div class="ct2"><i class="fa-solid fa-chart-simple"></i>Desempenho por Canal</div><div id="dcanal"></div></div>
            <div class="card"><div class="ct2"><i class="fa-solid fa-clock-rotate-left"></i>Atividade</div><div id="dativ"></div></div>
          </div>
        </div>
      </div>

      <!-- MÍDIAS -->
      <div class="vw" id="vmid">
        <div class="sh">
          <div class="st">Mídias & <em>Campanhas</em></div>
          <button class="btn p" onclick="opMid()"><i class="fa-solid fa-plus"></i>Cadastrar Mídia</button>
        </div>
        <div id="mmets" style="display:none" class="mts"></div>
        <div id="mlist"></div>
      </div>

      <!-- ROI -->
      <div class="vw" id="vroi">
        <div class="sh">
          <div class="st">ROI & <em>ROAS</em></div>
          <button class="btn p" onclick="calcROI()"><i class="fa-solid fa-calculator"></i>Calcular</button>
        </div>
        <div id="roiav"></div>
        <div class="card">
          <div class="ct2"><i class="fa-solid fa-sliders"></i>Simulador de Retorno</div>
          <div class="rir">
            <div class="rig"><label>💰 Investido (R$)</label><input type="number" id="ri1" value="0"></div>
            <div class="rig"><label>🎯 Leads gerados</label><input type="number" id="ri2" value="0"></div>
            <div class="rig"><label>🛒 Vendas</label><input type="number" id="ri3" value="0"></div>
            <div class="rig"><label>💵 Ticket médio (R$)</label><input type="number" id="ri4" value="0"></div>
          </div>
          <div class="rir">
            <div class="rig"><label>📍 Campanha</label><input type="text" id="ri5" placeholder="Ex: Dia das Mães"></div>
            <div class="rig"><label>📢 Plataforma</label>
              <select id="ri6"><option>Meta Ads (FB+IG)</option><option>Google Ads</option><option>TikTok Ads</option><option>Múltiplas</option></select>
            </div>
          </div>
          <button class="btn p" onclick="calcROI()"><i class="fa-solid fa-bolt-lightning"></i>Calcular Retorno</button>
        </div>
        <div id="rores"></div>
        <div class="g2" id="rohist" style="display:none">
          <div class="card"><div class="ct2"><i class="fa-solid fa-chart-bar"></i>Histórico por Mídia</div><div id="rhist"></div></div>
          <div class="card"><div class="ct2"><i class="fa-solid fa-trophy"></i>Campanhas por Retorno</div><div id="rcamp"></div></div>
        </div>
        <div class="card">
          <div class="ct2"><i class="fa-solid fa-brain"></i>Análise com IA</div>
          <div style="display:flex;gap:10px;margin-bottom:10px">
            <input type="text" id="riai" placeholder="Descreva sua campanha e peça análise..." style="flex:1;font-size:12px">
            <button class="btn p" onclick="anROI()"><i class="fa-solid fa-sparkles"></i>Analisar</button>
          </div>
          <div id="riar" class="adr"></div>
        </div>
      </div>

      <!-- CALENDAR -->
      <div class="vw" id="vcal">
        <div class="sh">
          <div class="st">Calendário <em>Editorial</em></div>
          <div style="display:flex;gap:8px">
            <button class="btn" onclick="prevM()"><i class="fa-solid fa-chevron-left"></i></button>
            <button class="btn" id="cmb" style="min-width:130px;justify-content:center"></button>
            <button class="btn" onclick="nextM()"><i class="fa-solid fa-chevron-right"></i></button>
            <button class="btn p" onclick="opPost()"><i class="fa-solid fa-plus"></i>Agendar Post</button>
          </div>
        </div>
        <div class="card" style="padding:20px"><div class="cg" id="cgrid"></div></div>
      </div>

      <!-- POSTS -->
      <div class="vw" id="vpos">
        <div class="sh">
          <div class="st">Postagens <em>Agendadas</em></div>
          <div style="display:flex;gap:8px;align-items:center">
            <select id="fpf" onchange="rPosts()" style="font-size:12px;padding:7px 10px">
              <option value="all">Todas plataformas</option>
              <option value="ig">Instagram</option><option value="tt">TikTok</option>
              <option value="yt">YouTube</option><option value="fb">Facebook</option><option value="li">LinkedIn</option>
            </select>
            <select id="fps" onchange="rPosts()" style="font-size:12px;padding:7px 10px">
              <option value="all">Todos os status</option>
              <option value="agendado">Agendados</option><option value="rascunho">Rascunhos</option><option value="publicado">Publicados</option>
            </select>
            <button class="btn p" onclick="opPost()"><i class="fa-solid fa-plus"></i>Novo Post</button>
          </div>
        </div>
        <div id="plist"></div>
      </div>

      <!-- IDEIAS -->
      <div class="vw" id="vide">
        <div class="sh">
          <div class="st">Ideias de <em>Conteúdo</em></div>
          <div style="display:flex;gap:8px;align-items:center">
            <input type="text" id="nic" placeholder="Seu nicho..." style="width:180px;font-size:12px">
            <button class="btn p" onclick="gnIdeias()"><i class="fa-solid fa-wand-magic-sparkles"></i>Gerar com IA</button>
          </div>
        </div>
        <div id="igrid" style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:16px"></div>
        <div id="ires" class="adr"></div>
      </div>

      <!-- SEO -->
      <div class="vw" id="vseo">
        <div class="sh">
          <div class="st">SEO & <em>Palavras-chave</em></div>
          <div style="display:flex;gap:8px;align-items:center">
            <input type="text" id="seot" placeholder="Tema ou nicho..." style="width:180px;font-size:12px">
            <button class="btn p" onclick="anSEO()"><i class="fa-solid fa-magnifying-glass-chart"></i>Analisar</button>
          </div>
        </div>
        <div class="g2">
          <div class="card"><div class="ct2"><i class="fa-solid fa-key"></i>Palavras-chave</div><div id="kwl"></div></div>
          <div>
            <div class="card" style="text-align:center;margin-bottom:16px">
              <div class="ct2" style="justify-content:center"><i class="fa-solid fa-gauge-high"></i>Score SEO</div>
              <div style="width:80px;height:80px;border-radius:50%;border:3px solid var(--green);display:flex;flex-direction:column;align-items:center;justify-content:center;margin:0 auto 12px">
                <div style="font-size:22px;font-weight:700;color:var(--green)">74</div>
                <div style="font-size:9px;color:var(--text3)">/100</div>
              </div>
              <div style="font-size:12px;color:var(--text3)">Bom — pode melhorar</div>
            </div>
            <div class="card"><div class="ct2"><i class="fa-solid fa-list-check"></i>Checklist</div><div id="seock"></div></div>
          </div>
        </div>
        <div id="seor" class="adr"></div>
      </div>

      <!-- JORNADA -->
      <div class="vw" id="vjor">
        <div class="sh"><div class="st">Jornada do <em>Cliente</em></div></div>
        <div class="g2" style="margin-bottom:16px">
          <div class="card"><div class="ct2"><i class="fa-solid fa-filter"></i>Funil de Conversão</div><div id="funl"></div></div>
          <div class="card"><div class="ct2"><i class="fa-solid fa-timeline"></i>Touchpoints por Canal</div><div id="tpts"></div></div>
        </div>
        <div class="card">
          <div class="ct2"><i class="fa-solid fa-map-location-dot"></i>Etapas da Jornada</div>
          <div style="display:grid;grid-template-columns:repeat(6,1fr);gap:10px" id="jstg"></div>
        </div>
      </div>

      <!-- DICAS IA -->
      <div class="vw" id="vdic">
        <div class="sh"><div class="st">IA — Dicas de <em>Postagem</em></div></div>
        <div class="card">
          <div class="ct2"><i class="fa-solid fa-wand-magic-sparkles"></i>Grade Semanal Personalizada</div>
          <div style="font-size:12px;color:var(--text3);margin-bottom:14px">Informe seu nicho e a IA cria uma grade de posts para a semana.</div>
          <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:10px">
            <input type="text" id="nicD" placeholder="Seu nicho (ex: clínica, academia...)" style="flex:1;min-width:200px;font-size:12px">
            <select id="platD" style="font-size:12px;padding:7px 10px">
              <option value="instagram e tiktok">Instagram + TikTok</option>
              <option value="instagram">Só Instagram</option>
              <option value="linkedin">LinkedIn</option>
              <option value="youtube">YouTube</option>
              <option value="todas as plataformas">Todas as Plataformas</option>
            </select>
            <button class="btn p" onclick="gnDicas()"><i class="fa-solid fa-sparkles"></i>Gerar Grade</button>
          </div>
          <div id="dicl" style="display:none;font-size:12px;color:var(--text3);padding:8px 0"><i class="fa-solid fa-circle-notch spin" style="margin-right:6px"></i>Gerando...</div>
          <div id="dicr" class="adr"></div>
        </div>
        <div class="card"><div class="ct2"><i class="fa-solid fa-calendar-week"></i>Exemplos por Plataforma</div><div style="display:grid;grid-template-columns:repeat(5,1fr);gap:10px" id="qtips"></div></div>
      </div>

      <!-- ADM DASHBOARD -->
      <div class="vw" id="vadmd">
        <div class="sh"><div class="st">Painel <em>Administrador</em></div></div>
        <div class="mts" style="grid-template-columns:repeat(3,1fr)">
          <div class="mc"><div class="mci" style="background:var(--ag)"><i class="fa-solid fa-building" style="color:var(--accent)"></i></div><div class="mcl">Empresas Ativas</div><div class="mcv" id="ame">0</div></div>
          <div class="mc"><div class="mci" style="background:var(--gbg)"><i class="fa-solid fa-key" style="color:var(--green)"></i></div><div class="mcl">Códigos Gerados</div><div class="mcv" id="amc">0</div></div>
          <div class="mc"><div class="mci" style="background:var(--abg)"><i class="fa-solid fa-clock-rotate-left" style="color:var(--amber)"></i></div><div class="mcl">Último Acesso</div><div class="mcv" style="font-size:15px;padding-top:4px" id="amu">—</div></div>
        </div>
        <div class="g2">
          <div class="card"><div class="ct2"><i class="fa-solid fa-building"></i>Empresas</div><div id="acmini"></div></div>
          <div class="card"><div class="ct2"><i class="fa-solid fa-clock-rotate-left"></i>Log de Acessos</div><div id="alog"></div></div>
        </div>
      </div>

      <!-- ADM EMPRESAS -->
      <div class="vw" id="vadme">
        <div class="sh">
          <div class="st">Gestão de <em>Empresas</em></div>
          <button class="btn p" onclick="opEmp()"><i class="fa-solid fa-plus"></i>Nova Empresa</button>
        </div>
        <div id="elist"></div>
      </div>

      <!-- ADM CÓDIGOS -->
      <div class="vw" id="vadmc">
        <div class="sh">
          <div class="st">Códigos de <em>Acesso</em></div>
          <button class="btn p" onclick="gnCod()"><i class="fa-solid fa-wand-magic-sparkles"></i>Gerar Código</button>
        </div>
        <div class="card"><div class="ct2"><i class="fa-solid fa-key"></i>Todos os Códigos</div><div id="clist"></div></div>
      </div>

      <!-- CONFIG -->
      <div class="vw" id="vcfg">
        <div class="sh"><div class="st"><em>Configurações</em></div></div>
        <div class="g2">
          <div>
            <div class="card">
              <div class="sstit">Perfil</div>
              <div style="display:flex;align-items:center;gap:16px;padding:16px 0;border-bottom:1px solid var(--border);margin-bottom:8px">
                <div id="cfgav" style="width:56px;height:56px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700;flex-shrink:0"></div>
                <div>
                  <div style="font-size:15px;font-weight:600;color:var(--text)" id="cfgnm"></div>
                  <div style="font-size:12px;color:var(--text3);margin-top:2px" id="cfgrl"></div>
                  <div style="display:inline-flex;align-items:center;gap:5px;margin-top:6px;padding:3px 10px;background:var(--ag);border-radius:20px;font-size:11px;color:var(--accent);font-weight:600" id="cfgbd"></div>
                </div>
              </div>
              <div class="sr"><div class="sl"><div class="slt">Nome da empresa</div><div class="sls" id="cfgn1"></div></div><button class="btn s" onclick="editCfg('nome')"><i class="fa-solid fa-pen"></i>Editar</button></div>
              <div class="sr"><div class="sl"><div class="slt">Nicho de atuação</div><div class="sls" id="cfgn2"></div></div><button class="btn s" onclick="editCfg('nicho')"><i class="fa-solid fa-pen"></i>Editar</button></div>
              <div class="sr"><div class="sl"><div class="slt">Código de acesso</div><div class="sls" id="cfgn3"></div></div><button class="btn s" onclick="cpCod()"><i class="fa-solid fa-copy"></i>Copiar</button></div>
            </div>
            <div class="card" style="border-color:rgba(239,68,68,.25)">
              <div class="sstit" style="color:var(--red)">Zona de Perigo</div>
              <div class="sr"><div class="sl"><div class="slt">Sair da conta</div><div class="sls">Precisará do código para entrar novamente</div></div><button class="btn d" onclick="clgt()"><i class="fa-solid fa-right-from-bracket"></i>Sair</button></div>
            </div>
          </div>
          <div>
            <div class="card">
              <div class="sstit">Plataformas Ativas</div>
              <div class="sr"><div class="sl"><div class="slt"><i class="fa-brands fa-instagram" style="color:#e4405f;margin-right:7px"></i>Instagram</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt"><i class="fa-brands fa-tiktok" style="margin-right:7px"></i>TikTok</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt"><i class="fa-brands fa-youtube" style="color:red;margin-right:7px"></i>YouTube</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt"><i class="fa-brands fa-facebook" style="color:#1877f2;margin-right:7px"></i>Facebook</div></div><div class="tog" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt"><i class="fa-brands fa-linkedin" style="color:#0a66c2;margin-right:7px"></i>LinkedIn</div></div><div class="tog" onclick="this.classList.toggle('on')"></div></div>
            </div>
            <div class="card">
              <div class="sstit">Notificações</div>
              <div class="sr"><div class="sl"><div class="slt">Lembrete de postagem</div><div class="sls">1h antes do agendamento</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt">Relatório semanal</div><div class="sls">Toda segunda-feira</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
              <div class="sr"><div class="sl"><div class="slt">Alertas de ROI</div><div class="sls">Campanha sem conversão</div></div><div class="tog on" onclick="this.classList.toggle('on')"></div></div>
            </div>
          </div>
        </div>
      </div>

      <!-- LOGOUT -->
      <div class="vw" id="vlgt">
        <div class="lc">
          <div style="width:56px;height:56px;border-radius:50%;background:var(--rbg);border:1px solid rgba(239,68,68,.3);display:flex;align-items:center;justify-content:center;margin:0 auto 16px"><i class="fa-solid fa-right-from-bracket" style="color:var(--red);font-size:20px"></i></div>
          <div style="font-family:'Fraunces',serif;font-size:20px;font-weight:700;color:var(--text);margin-bottom:8px">Sair da conta?</div>
          <div style="font-size:13px;color:var(--text3);margin-bottom:24px;line-height:1.6">Você será redirecionado para a tela de login.</div>
          <div style="display:flex;gap:10px;justify-content:center">
            <button class="btn" onclick="clgt2()"><i class="fa-solid fa-xmark"></i>Cancelar</button>
            <button class="btn d" onclick="doLgt()"><i class="fa-solid fa-right-from-bracket"></i>Sair</button>
          </div>
        </div>
      </div>

      <!-- INTEGRAÇÕES -->
      <div class="vw" id="vint">
        <div class="sh">
          <div class="st">Integrações de <em>Contas</em></div>
          <div style="font-size:12px;color:var(--text3)">Conecte suas redes sociais para análise automática</div>
        </div>

        <!-- AVISO BACKEND -->
        <div style="background:rgba(245,158,11,.08);border:1px solid rgba(245,158,11,.3);border-radius:var(--rl);padding:14px 18px;margin-bottom:20px;display:flex;gap:12px;align-items:flex-start">
          <i class="fa-solid fa-triangle-exclamation" style="color:var(--amber);font-size:18px;flex-shrink:0;margin-top:2px"></i>
          <div>
            <div style="font-size:13px;font-weight:600;color:var(--amber);margin-bottom:4px">Integração real requer backend</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.6">O fluxo OAuth completo (que conecta a conta automaticamente) precisa de um servidor para guardar tokens com segurança. Por enquanto, você pode simular a conexão ou colar seu token de acesso manualmente. Compartilhe com seu desenvolvedor a <strong>Especificação Técnica</strong> disponível no painel ADM.</div>
          </div>
        </div>

        <!-- CARDS DE PLATAFORMAS -->
        <div id="int-cards" style="display:grid;grid-template-columns:1fr 1fr;gap:16px"></div>

        <!-- DADOS COLETADOS -->
        <div id="int-dados" style="margin-top:20px;display:none">
          <div class="card">
            <div class="ct2"><i class="fa-solid fa-database"></i>Dados Coletados das Contas Conectadas</div>
            <div id="int-dados-inner"></div>
          </div>
        </div>
      </div>

    </div><!-- /ct -->
  </div><!-- /main -->
</div><!-- /app -->
<!-- MODAL INTEGRAÇÃO -->
<div class="mo" id="mint" onclick="if(event.target===this)clM('mint')">
  <div class="mb" style="width:520px">
    <div class="mbt"><span id="mintt">Conectar plataforma</span><button class="btn g s" onclick="clM('mint')"><i class="fa-solid fa-xmark"></i></button></div>
    <input type="hidden" id="intid">

    <!-- PASSO 1: MÉTODO -->
    <div id="int-step1">
      <div style="font-size:13px;color:var(--text2);margin-bottom:16px;line-height:1.6">Como você quer conectar?</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:20px">
        <div onclick="intStep(2,'oauth')" style="border:1px solid var(--border2);border-radius:var(--rl);padding:18px;text-align:center;cursor:pointer;transition:all .15s" onmouseover="this.style.borderColor='var(--accent)';this.style.background='var(--ag)'" onmouseout="this.style.borderColor='var(--border2)';this.style.background='transparent'">
          <i class="fa-solid fa-bolt-lightning" style="font-size:24px;color:var(--accent);margin-bottom:10px;display:block"></i>
          <div style="font-size:13px;font-weight:600;color:var(--text);margin-bottom:4px">Conectar via OAuth</div>
          <div style="font-size:11px;color:var(--text3)">Autorização automática<br>(requer backend)</div>
          <div style="margin-top:10px"><span class="bdg ba">Requer backend</span></div>
        </div>
        <div onclick="intStep(2,'token')" style="border:1px solid var(--border2);border-radius:var(--rl);padding:18px;text-align:center;cursor:pointer;transition:all .15s" onmouseover="this.style.borderColor='var(--green)';this.style.background='var(--gbg)'" onmouseout="this.style.borderColor='var(--border2)';this.style.background='transparent'">
          <i class="fa-solid fa-key" style="font-size:24px;color:var(--green);margin-bottom:10px;display:block"></i>
          <div style="font-size:13px;font-weight:600;color:var(--text);margin-bottom:4px">Token Manual</div>
          <div style="font-size:11px;color:var(--text3)">Cole seu token de acesso<br>disponível no app</div>
          <div style="margin-top:10px"><span class="bdg bg">Disponível agora</span></div>
        </div>
      </div>
    </div>

    <!-- PASSO 2A: OAUTH SIMULADO -->
    <div id="int-step-oauth" style="display:none">
      <div style="background:var(--ag);border:1px solid rgba(91,76,245,.2);border-radius:var(--r);padding:14px;margin-bottom:16px;font-size:12px;color:var(--text2);line-height:1.6">
        <i class="fa-solid fa-circle-info" style="color:var(--accent);margin-right:6px"></i>
        Em produção, este botão abrirá uma janela do navegador para você autorizar o SmartPost a acessar sua conta. O token é salvo automaticamente no servidor com criptografia.
      </div>
      <div id="oauth-status" style="text-align:center;padding:20px 0">
        <button class="btn p" style="font-size:14px;padding:12px 24px" onclick="simOAuth()">
          <i class="fa-solid fa-arrow-up-right-from-square"></i>Abrir Janela de Autorização
        </button>
      </div>
      <div style="margin-top:8px">
        <button class="btn" style="width:100%;justify-content:center" onclick="intStep(1)"><i class="fa-solid fa-arrow-left"></i>Voltar</button>
      </div>
    </div>

    <!-- PASSO 2B: TOKEN MANUAL -->
    <div id="int-step-token" style="display:none">
      <div style="background:var(--gbg);border:1px solid rgba(16,185,129,.2);border-radius:var(--r);padding:12px 14px;margin-bottom:14px">
        <div style="font-size:12px;font-weight:600;color:var(--green);margin-bottom:4px"><i class="fa-solid fa-circle-info" style="margin-right:5px"></i>Como obter seu token</div>
        <div style="font-size:11px;color:var(--text2);line-height:1.6" id="int-token-tip">Acesse as configurações do seu app na plataforma e copie o token de acesso.</div>
      </div>
      <div class="mf">
        <label>Nome da conta / perfil</label>
        <input type="text" id="int-nome" placeholder="@suaempresa">
      </div>
      <div class="mf">
        <label>Token de Acesso</label>
        <textarea id="int-token" placeholder="Cole aqui o token de acesso..." style="min-height:80px;font-family:monospace;font-size:11px"></textarea>
      </div>
      <div class="mf">
        <label>Usuário / ID da conta</label>
        <input type="text" id="int-user" placeholder="ID numérico ou @username">
      </div>
      <div id="int-token-extra"></div>
      <div class="ma">
        <button class="btn" onclick="intStep(1)"><i class="fa-solid fa-arrow-left"></i>Voltar</button>
        <button class="btn p" onclick="svInt()"><i class="fa-solid fa-link"></i>Salvar Conexão</button>
      </div>
    </div>
  </div>
</div>

<!-- MODAL DETALHE INTEGRAÇÃO CONECTADA -->
<div class="mo" id="mint2" onclick="if(event.target===this)clM('mint2')">
  <div class="mb" style="width:480px">
    <div class="mbt"><span id="mint2t">Detalhes da Integração</span><button class="btn g s" onclick="clM('mint2')"><i class="fa-solid fa-xmark"></i></button></div>
    <div id="mint2body"></div>
    <div class="ma">
      <button class="btn d" id="mint2del"><i class="fa-solid fa-link-slash"></i>Desconectar</button>
      <button class="btn" onclick="clM('mint2')">Fechar</button>
    </div>
  </div>
</div>
<!-- AI PANEL -->
<div class="aip" id="aip">
  <div class="aih">
    <div style="width:32px;height:32px;border-radius:10px;background:var(--ag);border:1px solid rgba(91,76,245,.2);display:flex;align-items:center;justify-content:center"><i class="fa-solid fa-robot" style="color:var(--accent);font-size:14px"></i></div>
    <div style="font-size:14px;font-weight:600;color:var(--text);flex:1;margin-left:8px">IA Assistente</div>
    <button class="btn g" onclick="closeAI()" style="padding:4px 8px"><i class="fa-solid fa-xmark"></i></button>
  </div>
  <div class="aim" id="aims">
    <div class="amsg b">Olá! Sou seu assistente SmartPost. Posso analisar campanhas, sugerir conteúdo e calcular ROI. Como posso ajudar?</div>
  </div>
  <div class="aiw">
    <textarea id="aiinp" placeholder="Pergunte sobre ROI, conteúdo..." onkeydown="if(event.key==='Enter'&&!event.shiftKey){event.preventDefault();sendAI()}"></textarea>
    <button class="btn p" onclick="sendAI()" style="height:56px;width:42px;padding:0;justify-content:center"><i class="fa-solid fa-paper-plane"></i></button>
  </div>
</div>

<!-- MODAL POST -->
<div class="mo" id="mpost" onclick="if(event.target===this)clM('mpost')">
  <div class="mb">
    <div class="mbt"><span id="mpostt">Nova Postagem</span><button class="btn g s" onclick="clM('mpost')"><i class="fa-solid fa-xmark"></i></button></div>
    <input type="hidden" id="peid">
    <div class="mg">
      <div class="mf"><label>Título *</label><input type="text" id="ptit" placeholder="Ex: 3 dicas para o verão"></div>
      <div class="mf"><label>Plataforma *</label><select id="pplat"><option value="ig">Instagram</option><option value="tt">TikTok</option><option value="yt">YouTube</option><option value="fb">Facebook</option><option value="li">LinkedIn</option></select></div>
      <div class="mf"><label>Formato</label><select id="ptyp"><option>Carrossel</option><option>Reels / Vídeo</option><option>Story</option><option>Foto estática</option><option>Artigo</option><option>Shorts</option></select></div>
      <div class="mf"><label>Status</label><select id="psts"><option value="rascunho">Rascunho</option><option value="agendado">Agendado</option><option value="publicado">Publicado</option></select></div>
      <div class="mf"><label>Data</label><input type="date" id="pdat"></div>
      <div class="mf"><label>Horário</label><input type="time" id="phor" value="09:00"></div>
    </div>
    <div class="mf"><label>Descrição / Legenda</label><textarea id="pdesc" placeholder="Texto da legenda ou briefing para a agência..."></textarea></div>
    <div class="ma">
      <button class="btn" onclick="clM('mpost')">Cancelar</button>
      <button class="btn p" onclick="svPost()"><i class="fa-solid fa-check"></i>Salvar Post</button>
    </div>
  </div>
</div>

<!-- MODAL MÍDIA -->
<div class="mo" id="mmid" onclick="if(event.target===this)clM('mmid')">
  <div class="mb w">
    <div class="mbt"><span id="mmidt">Cadastrar Mídia</span><button class="btn g s" onclick="clM('mmid')"><i class="fa-solid fa-xmark"></i></button></div>
    <input type="hidden" id="meid">
    <div class="mg">
      <div class="mf"><label>Nome da Campanha *</label><input type="text" id="mnome" placeholder="Ex: Campanha Dia das Mães"></div>
      <div class="mf"><label>Plataforma *</label><select id="mplat"><option value="meta">Meta Ads (FB+IG)</option><option value="google">Google Ads</option><option value="tiktok">TikTok Ads</option><option value="youtube">YouTube Ads</option><option value="linkedin">LinkedIn Ads</option><option value="outro">Outro</option></select></div>
      <div class="mf"><label>Orçamento Diário (R$)</label><input type="number" id="morca" value="0"></div>
      <div class="mf"><label>Investimento Total no Mês (R$)</label><input type="number" id="minv" value="0"></div>
      <div class="mf"><label>Data de Início</label><input type="date" id="miin"></div>
      <div class="mf"><label>Data de Término</label><input type="date" id="mifm"></div>
    </div>
    <div class="msec">Resultados da Campanha</div>
    <div class="mg">
      <div class="mf"><label>Impressões</label><input type="number" id="mimp" value="0"></div>
      <div class="mf"><label>Cliques</label><input type="number" id="mcli" value="0"></div>
      <div class="mf"><label>Leads Gerados</label><input type="number" id="mlead" value="0"></div>
      <div class="mf"><label>Vendas / Conversões</label><input type="number" id="mvend" value="0"></div>
      <div class="mf"><label>Ticket Médio (R$)</label><input type="number" id="mtick" value="0"></div>
      <div class="mf"><label>Status</label><select id="mst"><option value="ativo">Ativo</option><option value="pausado">Pausado</option><option value="encerrado">Encerrado</option></select></div>
    </div>
    <div class="ma">
      <button class="btn" onclick="clM('mmid')">Cancelar</button>
      <button class="btn p" onclick="svMid()"><i class="fa-solid fa-check"></i>Salvar Mídia</button>
    </div>
  </div>
</div>

<!-- MODAL EMPRESA -->
<div class="mo" id="memp" onclick="if(event.target===this)clM('memp')">
  <div class="mb">
    <div class="mbt"><span id="mempt">Nova Empresa</span><button class="btn g s" onclick="clM('memp')"><i class="fa-solid fa-xmark"></i></button></div>
    <input type="hidden" id="eeid">
    <div class="mf"><label>Nome da Empresa *</label><input type="text" id="enome" placeholder="Ex: Clínica Saúde Mais"></div>
    <div class="mf"><label>Nicho de Atuação *</label><input type="text" id="enic" placeholder="Ex: saúde, moda, alimentação..."></div>
    <div class="mf"><label>Responsável *</label><input type="text" id="eresp" placeholder="Nome do responsável"></div>
    <div class="mf"><label>WhatsApp (com DDD)</label><input type="text" id="ewh" placeholder="(11) 99999-9999"></div>
    <div class="mf"><label>Código de Acesso</label><input type="text" id="ecod" readonly style="color:var(--accent);font-weight:700;background:var(--ag)"><div style="font-size:11px;color:var(--text3);margin-top:4px">Envie este código para o cliente acessar o SmartPost</div></div>
    <div class="ma">
      <button class="btn" onclick="clM('memp')">Cancelar</button>
      <button class="btn p" onclick="svEmp()"><i class="fa-solid fa-check"></i>Cadastrar Empresa</button>
    </div>
  </div>
</div>

<!-- MODAL EDITAR CAMPO -->
<div class="mo" id="medc" onclick="if(event.target===this)clM('medc')">
  <div class="mb" style="width:360px">
    <div class="mbt"><span id="medct">Editar</span><button class="btn g s" onclick="clM('medc')"><i class="fa-solid fa-xmark"></i></button></div>
    <div class="mf"><label id="medcl">Valor</label><input type="text" id="medcv"></div>
    <div class="ma">
      <button class="btn" onclick="clM('medc')">Cancelar</button>
      <button class="btn p" onclick="svCfg()"><i class="fa-solid fa-check"></i>Salvar</button>
    </div>
  </div>
</div>

<!-- MODAL CONFIRMAR -->
<div class="mo" id="mconf" onclick="if(event.target===this)clM('mconf')">
  <div class="mb" style="width:360px;text-align:center">
    <div style="width:52px;height:52px;border-radius:50%;background:var(--rbg);display:flex;align-items:center;justify-content:center;margin:0 auto 14px"><i class="fa-solid fa-trash" style="color:var(--red);font-size:20px"></i></div>
    <div style="font-size:16px;font-weight:700;color:var(--text);margin-bottom:8px" id="conft">Confirmar exclusão</div>
    <div style="font-size:13px;color:var(--text3);margin-bottom:24px" id="confm">Esta ação não pode ser desfeita.</div>
    <div style="display:flex;gap:10px;justify-content:center">
      <button class="btn" onclick="clM('mconf')">Cancelar</button>
      <button class="btn d" id="confbtn">Confirmar</button>
    </div>
  </div>
</div>
<script>
// ── AUTH ──────────────────────────────────────────────────────────────
const AE='aanaitaca@gmail.com', AS='SmartPost@2025';
let CU=null, _ec=null;

const DB={
  empresas:[
    {id:1,nome:'Clínica Saúde Mais',nicho:'Saúde',resp:'Dr. Carlos Lima',wh:'(11)98888-1111',code:'AG123481',ativo:true,ul:'há 23 min',av:'CS',cl:'#5b4cf5'},
    {id:2,nome:'Studio Fitness Flow',nicho:'Academia',resp:'Ana Rodrigues',wh:'(11)97777-2222',code:'AG123742',ativo:true,ul:'há 2h',av:'SF',cl:'#10b981'},
    {id:3,nome:'Restaurante Sabor Brasil',nicho:'Alimentação',resp:'Paulo Nunes',wh:'(11)96666-3333',code:'AG123319',ativo:false,ul:'há 3 dias',av:'RS',cl:'#f59e0b'},
  ],
  codigos:[
    {code:'AG123481',emp:'Clínica Saúde Mais',used:true,dt:'10/04/2025'},
    {code:'AG123742',emp:'Studio Fitness Flow',used:true,dt:'22/04/2025'},
    {code:'AG123319',emp:'Restaurante Sabor Brasil',used:true,dt:'01/05/2025'},
    {code:'AG123856',emp:'—',used:false,dt:'12/05/2025'},
    {code:'AG123093',emp:'—',used:false,dt:'13/05/2025'},
  ],
  posts:{},mids:{},integracoes:{}
};

function gPosts(){return DB.posts[CU?.data?.id]||[];}
function gMids(){return DB.mids[CU?.data?.id]||[];}
function sPosts(a){if(CU?.data?.id)DB.posts[CU.data.id]=a;}
function sMids(a){if(CU?.data?.id)DB.mids[CU.data.id]=a;}

// ── HELPERS ──────────────────────────────────────────────────────────
const PI={ig:{ic:'fa-brands fa-instagram',cl:'#e4405f',lb:'Instagram'},tt:{ic:'fa-brands fa-tiktok',cl:'#333',lb:'TikTok'},yt:{ic:'fa-brands fa-youtube',cl:'#f00',lb:'YouTube'},fb:{ic:'fa-brands fa-facebook',cl:'#1877f2',lb:'Facebook'},li:{ic:'fa-brands fa-linkedin',cl:'#0a66c2',lb:'LinkedIn'}};
const MI={meta:{ic:'fa-brands fa-facebook',cl:'#1877f2',lb:'Meta Ads'},google:{ic:'fa-brands fa-google',cl:'#4a9eff',lb:'Google Ads'},tiktok:{ic:'fa-brands fa-tiktok',cl:'#333',lb:'TikTok Ads'},youtube:{ic:'fa-brands fa-youtube',cl:'#f00',lb:'YouTube Ads'},linkedin:{ic:'fa-brands fa-linkedin',cl:'#0a66c2',lb:'LinkedIn Ads'},outro:{ic:'fa-solid fa-rectangle-ad',cl:'#9898b8',lb:'Outro'}};
const SI={agendado:{lb:'Agendado',cs:'bb'},rascunho:{lb:'Rascunho',cs:'ba'},publicado:{lb:'Publicado',cs:'bg'}};
function gEmj(p){return{ig:'📸',tt:'🎬',yt:'🎥',fb:'💬',li:'📊'}[p]||'📝';}
function fmt(n){return parseFloat(n||0).toLocaleString('pt-BR',{minimumFractionDigits:0,maximumFractionDigits:2});}

// ── LOGIN ─────────────────────────────────────────────────────────────
function swTab(t){
  ['e','a'].forEach(x=>{
    document.getElementById('t'+x).classList.toggle('on',x===t);
    document.getElementById('f'+x).style.display=x===t?'block':'none';
  });
}
function tpwv(){const i=document.getElementById('isnh'),e=document.getElementById('pwe');i.type=i.type==='password'?'text':'password';e.className=i.type==='password'?'fa-solid fa-eye':'fa-solid fa-eye-slash';}
function lEmp(){
  const code=document.getElementById('ic').value.trim().toUpperCase();
  const err=document.getElementById('ee');
  if(!/^AG123\d{3}$/.test(code)){err.textContent='Código inválido.';return;}
  const e=DB.empresas.find(x=>x.code===code);
  if(!e){err.textContent='Código não encontrado.';return;}
  if(!e.ativo){err.textContent='Código desativado. Contate a agência.';return;}
  err.textContent='';CU={t:'e',data:{...e}};go();
}
function lAdm(){
  const em=document.getElementById('iem').value.trim();
  const pw=document.getElementById('isnh').value;
  const err=document.getElementById('ea');
  if(em!==AE||pw!==AS){err.textContent='E-mail ou senha incorretos.';return;}
  err.textContent='';CU={t:'a'};go();
}
function go(){
  document.getElementById('ls').style.display='none';
  document.getElementById('app').classList.add('on');
  setupSB();
  if(CU.t==='a'){
    document.getElementById('nva').style.display='block';
    nv('admd',document.querySelector('#nva .ni'));
    rAdmD();rAdmE();rCods();
  } else {
    document.getElementById('nve').style.display='block';
    document.getElementById('bai').style.display='inline-flex';
    document.getElementById('bnw').style.display='inline-flex';
    if(!DB.posts[CU.data.id])DB.posts[CU.data.id]=[];
    if(!DB.mids[CU.data.id])DB.mids[CU.data.id]=[];
    nv('dash',document.querySelector('#nve .ni'));
    rDash();rCal();rPosts();rMids();rSEO();rJor();rQtips();rIdeias();rInt();
  }
  rCfg();
}
function setupSB(){
  if(CU.t==='a'){
    document.getElementById('sav').style.cssText='background:rgba(91,76,245,.15);color:var(--accent)';
    document.getElementById('sav').textContent='ADM';
    document.getElementById('sun').textContent='Administrador';
    document.getElementById('sur').textContent=AE;
    document.getElementById('stag').textContent='Painel Administrativo';
  } else {
    const d=CU.data;
    document.getElementById('sav').style.cssText=`background:${d.cl}20;color:${d.cl}`;
    document.getElementById('sav').textContent=d.av;
    document.getElementById('sun').textContent=d.nome;
    document.getElementById('sur').textContent=d.code;
    document.getElementById('stag').textContent=d.nicho;
  }
}

// ── NAVIGATION ────────────────────────────────────────────────────────
const TITLES={admd:'Painel ADM',adme:'Empresas',admc:'Códigos de Acesso',dash:'Dashboard',cal:'Calendário Editorial',pos:'Postagens',ide:'Ideias de Conteúdo',mid:'Mídias & Campanhas',roi:'ROI & ROAS',seo:'SEO',jor:'Jornada do Cliente',dic:'IA — Dicas de Post',int:'Integrações de Contas',cfg:'Configurações',lgt:'Sair'};
function nv(v,el){
  document.querySelectorAll('.vw').forEach(x=>x.classList.remove('on'));
  const ve=document.getElementById('v'+v);if(ve)ve.classList.add('on');
  document.querySelectorAll('.ni').forEach(x=>x.classList.remove('on'));
  if(el)el.classList.add('on');
  document.getElementById('pgt').textContent=TITLES[v]||v;
  if(v==='int')rInt();
  if(v==='roi')rROI();
}
function clgt(){nv('lgt',null);document.querySelectorAll('.ni').forEach(x=>x.classList.remove('on'));}
function clgt2(){if(CU.t==='a')nv('admd',document.querySelector('#nva .ni'));else nv('dash',document.querySelector('#nve .ni'));}
function doLgt(){
  CU=null;
  document.getElementById('app').classList.remove('on');
  document.getElementById('ls').style.display='flex';
  document.getElementById('nva').style.display='none';
  document.getElementById('nve').style.display='none';
  document.getElementById('bai').style.display='none';
  document.getElementById('bnw').style.display='none';
  ['ic','iem','isnh'].forEach(id=>document.getElementById(id).value='');
  ['ee','ea'].forEach(id=>document.getElementById(id).textContent='');
  document.querySelectorAll('.ni').forEach(x=>x.classList.remove('on'));
  closeAI();
}

// ── MODAL HELPERS ────────────────────────────────────────────────────
function opM(id){document.getElementById(id).classList.add('on');}
function clM(id){document.getElementById(id).classList.remove('on');}
function cnf(t,m,fn){
  document.getElementById('conft').textContent=t;
  document.getElementById('confm').textContent=m;
  document.getElementById('confbtn').onclick=()=>{fn();clM('mconf');};
  opM('mconf');
}

// ── POSTS ─────────────────────────────────────────────────────────────
function opPost(id=null){
  const p=id?gPosts().find(x=>x.id===id):null;
  document.getElementById('mpostt').textContent=p?'Editar Postagem':'Nova Postagem';
  document.getElementById('peid').value=id||'';
  document.getElementById('ptit').value=p?.titulo||'';
  document.getElementById('pplat').value=p?.pl||'ig';
  document.getElementById('ptyp').value=p?.tp||'Carrossel';
  document.getElementById('psts').value=p?.st||'rascunho';
  document.getElementById('pdat').value=p?.dt||new Date().toISOString().split('T')[0];
  document.getElementById('phor').value=p?.hr||'09:00';
  document.getElementById('pdesc').value=p?.dc||'';
  opM('mpost');
}
function svPost(){
  const tit=document.getElementById('ptit').value.trim();
  if(!tit){alert('Informe o título do post.');return;}
  const eid=document.getElementById('peid').value;
  const posts=gPosts();
  const np={id:eid||Date.now().toString(),titulo:tit,emoji:gEmj(document.getElementById('pplat').value),pl:document.getElementById('pplat').value,tp:document.getElementById('ptyp').value,st:document.getElementById('psts').value,dt:document.getElementById('pdat').value,hr:document.getElementById('phor').value,dc:document.getElementById('pdesc').value};
  if(eid){const i=posts.findIndex(x=>x.id===eid);if(i>=0)posts[i]=np;else posts.push(np);}
  else posts.push(np);
  sPosts(posts);clM('mpost');rPosts();rCal();rDash();updBnp();
}
function delPost(id){cnf('Excluir post?','Postagem removida permanentemente.',()=>{sPosts(gPosts().filter(x=>x.id!==id));rPosts();rCal();rDash();updBnp();});}
function togPost(id){
  const ps=gPosts();const p=ps.find(x=>x.id===id);if(!p)return;
  const cy={rascunho:'agendado',agendado:'publicado',publicado:'rascunho'};
  p.st=cy[p.st]||'rascunho';sPosts(ps);rPosts();rDash();
}
function updBnp(){const n=gPosts().filter(x=>x.st==='agendado').length;const b=document.getElementById('bnp');if(b)b.textContent=n;}

// ── MÍDIAS ────────────────────────────────────────────────────────────
function opMid(id=null){
  const m=id?gMids().find(x=>x.id===id):null;
  document.getElementById('mmidt').textContent=m?'Editar Mídia':'Cadastrar Mídia';
  document.getElementById('meid').value=id||'';
  document.getElementById('mnome').value=m?.nome||'';
  document.getElementById('mplat').value=m?.pl||'meta';
  document.getElementById('morca').value=m?.orc||0;
  document.getElementById('minv').value=m?.inv||0;
  document.getElementById('miin').value=m?.ini||new Date().toISOString().split('T')[0];
  document.getElementById('mifm').value=m?.fim||'';
  document.getElementById('mimp').value=m?.imp||0;
  document.getElementById('mcli').value=m?.cli||0;
  document.getElementById('mlead').value=m?.led||0;
  document.getElementById('mvend').value=m?.vnd||0;
  document.getElementById('mtick').value=m?.tck||0;
  document.getElementById('mst').value=m?.st||'ativo';
  opM('mmid');
}
function svMid(){
  const nome=document.getElementById('mnome').value.trim();
  if(!nome){alert('Informe o nome da campanha.');return;}
  const eid=document.getElementById('meid').value;
  const mids=gMids();
  const nm={id:eid||Date.now().toString(),nome,pl:document.getElementById('mplat').value,orc:parseFloat(document.getElementById('morca').value)||0,inv:parseFloat(document.getElementById('minv').value)||0,ini:document.getElementById('miin').value,fim:document.getElementById('mifm').value,imp:parseInt(document.getElementById('mimp').value)||0,cli:parseInt(document.getElementById('mcli').value)||0,led:parseInt(document.getElementById('mlead').value)||0,vnd:parseInt(document.getElementById('mvend').value)||0,tck:parseFloat(document.getElementById('mtick').value)||0,st:document.getElementById('mst').value};
  if(eid){const i=mids.findIndex(x=>x.id===eid);if(i>=0)mids[i]=nm;else mids.push(nm);}
  else mids.push(nm);
  sMids(mids);clM('mmid');rMids();rDash();rROI();
}
function delMid(id){cnf('Excluir mídia?','Campanha e dados removidos.',()=>{sMids(gMids().filter(x=>x.id!==id));rMids();rDash();rROI();});}
function togMid(id){const ms=gMids();const m=ms.find(x=>x.id===id);if(!m)return;m.st=m.st==='ativo'?'pausado':'ativo';sMids(ms);rMids();}

// ── RENDER DASHBOARD ─────────────────────────────────────────────────
function rDash(){
  rOnb();
  const ps=gPosts(),ms=gMids();
  const inv=ms.reduce((s,m)=>s+m.inv,0);
  const led=ms.reduce((s,m)=>s+m.led,0);
  const vnd=ms.reduce((s,m)=>s+m.vnd,0);
  const tks=ms.filter(m=>m.tck>0);
  const tkm=tks.length?tks.reduce((s,m)=>s+m.tck,0)/tks.length:0;
  const rec=vnd*tkm;
  const roas=inv>0?(rec/inv).toFixed(1):0;
  const cac=led>0?(inv/led).toFixed(2):0;
  const ag=ps.filter(p=>p.st==='agendado').length;
  document.getElementById('dinv').textContent='R$ '+fmt(inv);
  document.getElementById('dinvs').textContent=ms.length?ms.length+' mídia(s)':'Nenhuma mídia';
  document.getElementById('dret').textContent='R$ '+fmt(rec);
  document.getElementById('droas').textContent=roas>0?'ROAS '+roas+'×':'—';
  document.getElementById('dlead').textContent=led;
  document.getElementById('dcac').textContent=cac>0?'CAC R$ '+cac:'—';
  document.getElementById('dpost').textContent=ag;
  updBnp();
  // insights
  const ins=document.getElementById('dins');
  if(!ms.length&&!ps.length){ins.innerHTML='<div style="font-size:12px;color:var(--text3);line-height:1.7;padding:4px 0">📌 Siga os <strong>Primeiros Passos</strong> acima para começar.</div>';return;}
  const mel=ms.sort((a,b)=>(b.vnd*b.tck)-(a.vnd*a.tck))[0];
  ins.innerHTML=`<div class="aib"><div class="ait"><i class="fa-solid fa-brain"></i>Análise Automática</div>
    ${inv>0?`<div class="aii"><i class="fa-solid fa-circle-check"></i>Investiu <strong>R$ ${fmt(inv)}</strong> e gerou <strong>${led} leads</strong>.</div>`:''}
    ${roas>0?`<div class="aii"><i class="fa-solid fa-${parseFloat(roas)>=3?'circle-check':'triangle-exclamation'}" style="color:${parseFloat(roas)>=3?'var(--green)':'var(--amber)'}"></i>ROAS <strong>${roas}×</strong> — ${parseFloat(roas)>=3?'campanha rentável!':'otimize os anúncios.'}</div>`:''}
    ${mel?`<div class="aii"><i class="fa-solid fa-star" style="color:var(--amber)"></i>Melhor campanha: <strong>"${mel.nome}"</strong></div>`:''}
    ${ag>0?`<div class="aii"><i class="fa-solid fa-calendar-check"></i><strong>${ag} post(s) agendado(s)</strong></div>`:`<div class="aii"><i class="fa-solid fa-lightbulb"></i>Nenhum post agendado. <a href="#" onclick="opPost();return false;" style="color:var(--accent)">Criar post</a></div>`}
  </div>`;
  // proximos posts
  const prx=ps.filter(p=>p.st==='agendado').slice(0,4);
  document.getElementById('dprox').innerHTML=prx.length?prx.map(p=>{const pi=PI[p.pl];return`<div style="display:flex;align-items:center;gap:10px;padding:8px 0;border-bottom:1px solid var(--border)"><div style="width:34px;height:34px;border-radius:8px;background:${pi.cl}12;display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0">${p.emoji}</div><div style="flex:1;min-width:0"><div style="font-size:12px;font-weight:500;color:var(--text);overflow:hidden;text-overflow:ellipsis;white-space:nowrap">${p.titulo}</div><div style="font-size:10px;color:var(--text3);margin-top:2px"><i class="${pi.ic}" style="color:${pi.cl};margin-right:4px"></i>${pi.lb} · ${p.dt} ${p.hr}</div></div><span class="bdg bb" style="flex-shrink:0">Agendado</span></div>`;}).join(''):`<div class="es" style="padding:24px"><i class="fa-solid fa-calendar-days"></i><p style="font-size:12px">Nenhum post agendado</p><button class="btn p" style="font-size:12px" onclick="opPost()"><i class="fa-solid fa-plus"></i>Criar Post</button></div>`;
  // canais
  const cns=Object.keys(PI).filter(c=>ps.some(p=>p.pl===c));
  document.getElementById('dcanal').innerHTML=cns.length?cns.map(c=>{const pi=PI[c];const n=ps.filter(p=>p.pl===c).length;const mx=Math.max(...Object.keys(PI).map(x=>ps.filter(p=>p.pl===x).length),1);return`<div style="margin-bottom:10px"><div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px"><span style="color:var(--text2)"><i class="${pi.ic}" style="color:${pi.cl};margin-right:6px"></i>${pi.lb}</span><span style="color:var(--text);font-weight:600">${n}</span></div><div class="pw"><div class="pf" style="width:${Math.round(n/mx*100)}%;background:${pi.cl};opacity:.8"></div></div></div>`;}).join(''):'<div style="font-size:12px;color:var(--text3)">Crie posts para ver desempenho.</div>';
  document.getElementById('dativ').innerHTML=`<div class="tli"><div class="tld" style="background:var(--gbg);color:var(--green)"><i class="fa-solid fa-right-to-bracket" style="font-size:10px"></i></div><div><div class="tlt">Login realizado</div><div class="tls">Agora mesmo</div></div></div>${ps.length?`<div class="tli"><div class="tld" style="background:var(--ag);color:var(--accent)"><i class="fa-solid fa-pen-to-square" style="font-size:10px"></i></div><div><div class="tlt">${ps.length} post(s) cadastrado(s)</div><div class="tls">Calendário editorial</div></div></div>`:''} ${ms.length?`<div class="tli"><div class="tld" style="background:var(--abg);color:var(--amber)"><i class="fa-solid fa-rectangle-ad" style="font-size:10px"></i></div><div><div class="tlt">${ms.length} mídia(s) cadastrada(s)</div><div class="tls">Gestão de anúncios</div></div></div>`:''}`;
}

// ── ONBOARDING ────────────────────────────────────────────────────────
function rOnb(){
  const ps=gPosts(),ms=gMids();
  const el=document.getElementById('obarea');if(!el)return;
  if(ps.length&&ms.length&&Object.keys(gInts()).length){el.innerHTML='';return;}
  const steps=[{n:'1',l:'Cadastrar Mídias',d:'Adicione campanhas de anúncio para analisar investimento e retorno.',done:ms.length>0,fn:"nv('mid',document.querySelector('[onclick*=mid]'))",bl:'Cadastrar Mídia'},{n:'2',l:'Criar Postagens',d:'Agende seus posts no calendário editorial.',done:ps.length>0,fn:'opPost()',bl:'Novo Post'},{n:'3',l:'Conectar Contas',d:'Vincule Instagram, Meta Ads, TikTok e outros para dados automáticos.',done:Object.keys(gInts()).length>0,fn:"nv('int',document.querySelector('[onclick*=int]'))",bl:'Conectar Conta'},{n:'4',l:'Ver ROI',d:'Calcule o retorno com seus dados reais.',done:ms.length>0&&ps.length>0,fn:"nv('roi',document.querySelector('[onclick*=roi]'))",bl:'Ver ROI'}];
  el.innerHTML=`<div style="background:rgba(91,76,245,.06);border:1px solid rgba(91,76,245,.2);border-radius:16px;padding:20px;margin-bottom:20px"><div style="font-size:13px;font-weight:600;color:var(--accent);margin-bottom:16px;display:flex;align-items:center;gap:8px"><i class="fa-solid fa-rocket"></i>Primeiros Passos — Configure sua conta</div><div style="display:grid;grid-template-columns:repeat(4,1fr);gap:12px">${steps.map(s=>`<div style="background:${s.done?'rgba(16,185,129,.06)':'var(--bg2)'};border:1px solid ${s.done?'var(--green)':'var(--border)'};border-radius:12px;padding:16px;text-align:center"><div style="width:32px;height:32px;border-radius:50%;background:${s.done?'var(--green)':'var(--accent)'};color:#fff;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;margin:0 auto 10px">${s.done?'✓':s.n}</div><div style="font-size:13px;font-weight:600;color:var(--text);margin-bottom:6px">${s.l}</div><div style="font-size:11px;color:var(--text3);margin-bottom:12px;line-height:1.5">${s.d}</div>${!s.done?`<button class="btn p" style="font-size:11px;padding:5px 12px" onclick="${s.fn}"><i class="fa-solid fa-plus"></i>${s.bl}</button>`:'<span class="bdg bg">Concluído ✓</span>'}</div>`).join('')}</div></div>`;
}

// ── RENDER MÍDIAS ─────────────────────────────────────────────────────
function rMids(){
  const ms=gMids();
  const mtsel=document.getElementById('mmets');
  const lsel=document.getElementById('mlist');
  if(!ms.length){
    mtsel.style.display='none';
    lsel.innerHTML=`<div class="es card"><i class="fa-solid fa-rectangle-ad"></i><h3>Nenhuma mídia cadastrada</h3><p>Cadastre suas campanhas de anúncio para acompanhar investimento e retorno em tempo real.</p><button class="btn p" onclick="opMid()"><i class="fa-solid fa-plus"></i>Cadastrar Primeira Mídia</button></div>`;
    return;
  }
  mtsel.style.display='grid';
  const inv=ms.reduce((s,m)=>s+m.inv,0);
  const cli=ms.reduce((s,m)=>s+m.cli,0);
  const led=ms.reduce((s,m)=>s+m.led,0);
  const vnd=ms.reduce((s,m)=>s+m.vnd,0);
  const tks=ms.filter(m=>m.tck>0);const tkm=tks.length?tks.reduce((s,m)=>s+m.tck,0)/tks.length:0;
  const roas=inv>0?((vnd*tkm)/inv).toFixed(1):0;
  mtsel.innerHTML=`<div class="mc"><div class="mci" style="background:var(--ag)"><i class="fa-solid fa-sack-dollar" style="color:var(--accent)"></i></div><div class="mcl">Investimento</div><div class="mcv">R$ ${fmt(inv)}</div></div><div class="mc"><div class="mci" style="background:var(--bbg)"><i class="fa-solid fa-mouse-pointer" style="color:var(--blue)"></i></div><div class="mcl">Cliques</div><div class="mcv">${cli.toLocaleString()}</div></div><div class="mc"><div class="mci" style="background:var(--gbg)"><i class="fa-solid fa-bullseye" style="color:var(--green)"></i></div><div class="mcl">Leads</div><div class="mcv">${led}</div></div><div class="mc"><div class="mci" style="background:var(--abg)"><i class="fa-solid fa-rotate" style="color:var(--amber)"></i></div><div class="mcl">ROAS Médio</div><div class="mcv">${roas>0?roas+'×':'—'}</div></div>`;
  lsel.innerHTML=ms.map(m=>{
    const mi=MI[m.pl]||MI.outro;
    const rec=m.vnd*(m.tck||0);
    const ctr=m.imp>0?((m.cli/m.imp)*100).toFixed(1):0;
    const mr=m.inv>0?(rec/m.inv).toFixed(1):0;
    const stcl=m.st==='ativo'?'bg':m.st==='pausado'?'ba':'br';
    const stlb=m.st==='ativo'?'● Ativo':m.st==='pausado'?'⏸ Pausado':'■ Encerrado';
    return `<div class="mi"><div style="width:38px;height:38px;border-radius:10px;background:${mi.cl}12;display:flex;align-items:center;justify-content:center;font-size:17px;flex-shrink:0"><i class="${mi.ic}" style="color:${mi.cl}"></i></div><div style="flex:1"><div style="font-size:10px;color:var(--text3)">${mi.lb}</div><div style="font-size:13px;font-weight:600;color:var(--text);margin:2px 0">${m.nome}</div><div style="font-size:11px;color:var(--text3)">R$ ${fmt(m.inv)} inv · ${m.led} leads · ${m.cli} cliques · CTR ${ctr}% · ROAS ${mr>0?mr+'×':'—'}</div></div><span class="bdg ${stcl}">${stlb}</span><button class="btn s ${m.st==='ativo'?'':'sc'}" onclick="togMid('${m.id}')"><i class="fa-solid fa-${m.st==='ativo'?'pause':'play'}"></i>${m.st==='ativo'?'Pausar':'Ativar'}</button><button class="btn s" onclick="opMid('${m.id}')"><i class="fa-solid fa-pen"></i>Editar</button><button class="btn g s" onclick="delMid('${m.id}')"><i class="fa-solid fa-trash" style="color:var(--red)"></i></button></div>`;
  }).join('');
}

// ── ROI ───────────────────────────────────────────────────────────────
function rROI(){
  const ms=gMids();
  const av=document.getElementById('roiav');
  const hs=document.getElementById('rohist');
  if(!ms.length){av.innerHTML=`<div style="background:var(--ag);border:1px solid rgba(91,76,245,.2);border-radius:12px;padding:14px 16px;margin-bottom:16px;display:flex;align-items:center;gap:12px"><i class="fa-solid fa-circle-info" style="color:var(--accent);font-size:20px;flex-shrink:0"></i><div style="flex:1"><div style="font-size:13px;font-weight:600;color:var(--accent);margin-bottom:4px">Cadastre mídias para análise completa</div><div style="font-size:12px;color:var(--text2)">Use o simulador abaixo para estimativas manuais.</div></div><button class="btn p" onclick="nv('mid',document.querySelector('[onclick*=mid]'))" style="flex-shrink:0"><i class="fa-solid fa-plus"></i>Cadastrar Mídia</button></div>`;hs.style.display='none';return;}
  av.innerHTML='';hs.style.display='grid';
  const inv=ms.reduce((s,m)=>s+m.inv,0);
  const led=ms.reduce((s,m)=>s+m.led,0);
  const vnd=ms.reduce((s,m)=>s+m.vnd,0);
  const tks=ms.filter(m=>m.tck>0);const tkm=tks.length?tks.reduce((s,m)=>s+m.tck,0)/tks.length:0;
  document.getElementById('ri1').value=inv;
  document.getElementById('ri2').value=led;
  document.getElementById('ri3').value=vnd;
  document.getElementById('ri4').value=tkm.toFixed(0);
  const mx=Math.max(...ms.map(m=>m.inv),1);
  document.getElementById('rhist').innerHTML=ms.map(m=>{const mi=MI[m.pl]||MI.outro;return`<div style="margin-bottom:12px"><div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px"><span style="color:var(--text2)"><i class="${mi.ic}" style="color:${mi.cl};margin-right:5px"></i>${m.nome}</span><span style="color:var(--text);font-weight:600">R$ ${fmt(m.inv)}</span></div><div class="pw"><div class="pf" style="width:${Math.round(m.inv/mx*100)}%;background:${mi.cl};opacity:.8"></div></div></div>`;}).join('');
  document.getElementById('rcamp').innerHTML=ms.sort((a,b)=>(b.vnd*b.tck)-(a.vnd*a.tck)).map(m=>{const mi=MI[m.pl]||MI.outro;const rec=m.vnd*(m.tck||0);const mr=m.inv>0?(rec/m.inv).toFixed(1):0;return`<div style="display:flex;align-items:center;gap:12px;padding:9px 0;border-bottom:1px solid var(--border)"><i class="${mi.ic}" style="color:${mi.cl};font-size:14px;width:16px;text-align:center"></i><div style="flex:1"><div style="font-size:12px;font-weight:600;color:var(--text)">${m.nome}</div><div style="font-size:10px;color:var(--text3)">${m.led} leads · R$ ${fmt(m.inv)}</div></div><div style="text-align:right"><div style="font-size:14px;font-weight:700;color:${mr>=3?'var(--green)':'var(--amber)'}">${mr>0?mr+'×':'—'}</div><div style="font-size:10px;color:var(--text3)">ROAS</div></div></div>`;}).join('');
}
function calcROI(){
  const inv=parseFloat(document.getElementById('ri1').value)||0;
  const led=parseInt(document.getElementById('ri2').value)||0;
  const vnd=parseInt(document.getElementById('ri3').value)||0;
  const tck=parseFloat(document.getElementById('ri4').value)||0;
  const cam=document.getElementById('ri5').value||'Campanha';
  if(!inv&&!led&&!vnd){document.getElementById('rores').innerHTML=`<div style="background:var(--abg);border:1px solid rgba(245,158,11,.3);border-radius:12px;padding:16px;text-align:center;margin-bottom:16px"><i class="fa-solid fa-triangle-exclamation" style="color:var(--amber);margin-right:6px"></i><span style="font-size:13px;color:var(--amber);font-weight:600">Preencha os dados acima para calcular.</span></div>`;return;}
  const rec=vnd*tck;
  const roas=inv>0?(rec/inv).toFixed(1):0;
  const cac=led>0?(inv/led).toFixed(2):0;
  const tc=led>0?((vnd/led)*100).toFixed(1):0;
  document.getElementById('rores').innerHTML=`<div class="rrc"><div style="font-size:12px;font-weight:600;opacity:.75;text-transform:uppercase;letter-spacing:.06em;margin-bottom:16px">📊 Resultado — ${cam}</div><div class="rrg"><div style="text-align:center"><div class="rrv">R$ ${fmt(rec)}</div><div class="rrl">Retorno estimado</div></div><div style="text-align:center"><div class="rrv">${roas}×</div><div class="rrl">ROAS</div></div><div style="text-align:center"><div class="rrv">R$ ${cac}</div><div class="rrl">Custo por lead</div></div><div style="text-align:center"><div class="rrv">${tc}%</div><div class="rrl">Taxa de conversão</div></div></div><div style="margin-top:18px;padding:12px;background:rgba(255,255,255,.12);border-radius:10px;font-size:12px;line-height:1.6;opacity:.9">💡 Investiu <strong>R$ ${fmt(inv)}</strong> · Retorno: <strong>R$ ${fmt(rec)}</strong> · CAC: <strong>R$ ${cac}</strong> · Campanha: <strong>${cam}</strong></div></div><div class="aib" style="margin-bottom:16px"><div class="ait"><i class="fa-solid fa-brain"></i>Análise Automática</div><div class="aii"><i class="fa-solid fa-${parseFloat(roas)>=3?'circle-check':'triangle-exclamation'}" style="color:${parseFloat(roas)>=3?'var(--green)':'var(--amber)'}"></i>ROAS <strong>${roas}×</strong> — ${parseFloat(roas)>=3?'campanha rentável!':'abaixo da média (3×). Otimize seus anúncios.'}</div><div class="aii"><i class="fa-solid fa-${parseFloat(tc)>=20?'circle-check':'triangle-exclamation'}" style="color:${parseFloat(tc)>=20?'var(--green)':'var(--amber)'}"></i>Conversão <strong>${tc}%</strong> de lead → venda — ${parseFloat(tc)>=20?'excelente!':'melhore o follow-up.'}</div><div class="aii"><i class="fa-solid fa-lightbulb"></i>Com CAC R$ ${cac}, o LTV precisa ser > <strong>R$ ${(parseFloat(cac)*3).toFixed(0)}</strong> para ser sustentável.</div></div>`;
}

// ── CALENDAR ─────────────────────────────────────────────────────────
let CY=2025,CM=new Date().getMonth();
function prevM(){CM--;if(CM<0){CM=11;CY--;}rCal();}
function nextM(){CM++;if(CM>11){CM=0;CY++;}rCal();}
function rCal(){
  const mn=['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
  document.getElementById('cmb').textContent=mn[CM]+' '+CY;
  const dl=['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];
  const f=new Date(CY,CM,1).getDay();
  const d=new Date(CY,CM+1,0).getDate();
  let h=dl.map(x=>`<div class="cdl">${x}</div>`).join('');
  const pv=new Date(CY,CM,0).getDate();
  for(let i=f-1;i>=0;i--)h+=`<div class="cd om"><div class="cdn">${pv-i}</div></div>`;
  const td=new Date();
  for(let i=1;i<=d;i++){
    const isT=i===td.getDate()&&CM===td.getMonth()&&CY===td.getFullYear();
    const ds=`${CY}-${String(CM+1).padStart(2,'0')}-${String(i).padStart(2,'0')}`;
    const dp=gPosts().filter(p=>p.dt===ds);
    let ph=dp.slice(0,3).map(p=>`<div class="cp ${p.pl}" onclick="event.stopPropagation();opPost('${p.id}')"><i class="${PI[p.pl].ic}" style="font-size:8px;margin-right:2px"></i>${p.titulo.slice(0,12)}…</div>`).join('');
    if(dp.length>3)ph+=`<div style="font-size:9px;color:var(--text3)">+${dp.length-3}</div>`;
    h+=`<div class="cd ${isT?'td':''}" onclick="document.getElementById('pdat').value='${ds}';opPost()"><div class="cdn">${i}</div>${ph}</div>`;
  }
  document.getElementById('cgrid').innerHTML=h;
}

// ── RENDER POSTS ──────────────────────────────────────────────────────
function rPosts(){
  const pf=document.getElementById('fpf').value;
  const sf=document.getElementById('fps').value;
  const all=gPosts();
  const fl=all.filter(p=>(pf==='all'||p.pl===pf)&&(sf==='all'||p.st===sf));
  const el=document.getElementById('plist');
  if(!fl.length){el.innerHTML=`<div class="es card"><i class="fa-solid fa-pen-to-square"></i><h3>${all.length?'Sem resultados':'Nenhum post ainda'}</h3><p>${all.length?'Tente outros filtros.':'Crie seu primeiro post e agende no calendário.'}</p>${!all.length?`<button class="btn p" onclick="opPost()"><i class="fa-solid fa-plus"></i>Criar Primeiro Post</button>`:''}</div>`;return;}
  el.innerHTML=fl.map(p=>{
    const pi=PI[p.pl];const si=SI[p.st];
    const cy={rascunho:'agendado',agendado:'publicado',publicado:'rascunho'};
    const ctip={rascunho:'Mover para Agendado',agendado:'Marcar Publicado',publicado:'Voltar a Rascunho'};
    return `<div class="pi"><div class="pt" style="background:${pi.cl}12">${p.emoji}</div><div style="flex:1;min-width:0"><div style="font-size:13px;font-weight:500;color:var(--text);margin-bottom:4px">${p.titulo}</div><div style="font-size:11px;color:var(--text3);display:flex;align-items:center;gap:8px;flex-wrap:wrap"><i class="${pi.ic}" style="color:${pi.cl}"></i>${pi.lb}<span>·</span>${p.tp}<span>·</span>${p.dt} ${p.hr}</div>${p.dc?`<div style="font-size:11px;color:var(--text3);margin-top:5px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;max-width:400px">${p.dc}</div>`:''}</div><div style="display:flex;gap:6px;align-items:center;flex-shrink:0"><span class="bdg ${si.cs}">${si.lb}</span><button class="btn s" onclick="togPost('${p.id}')" title="${ctip[p.st]}"><i class="fa-solid fa-arrow-right"></i></button><button class="btn s" onclick="opPost('${p.id}')"><i class="fa-solid fa-pen"></i>Editar</button><button class="btn g s" onclick="delPost('${p.id}')"><i class="fa-solid fa-trash" style="color:var(--red)"></i></button></div></div>`;
  }).join('');
}

// ── IDEIAS ────────────────────────────────────────────────────────────
function rIdeias(){
  const ideas=[{pls:['ig','tt'],t:'"3 erros que todo mundo comete"',d:'Carrossel revelando erros comuns do nicho.',tp:'Educativo'},{pls:['yt','fb'],t:'Tutorial passo a passo',d:'Vídeo ensinando algo prático do seu produto.',tp:'Tutorial'},{pls:['ig'],t:'Antes e depois',d:'Transformação visual com seu produto.',tp:'Resultado'},{pls:['li'],t:'Opinião do fundador',d:'Ponto de vista sobre tendências do setor.',tp:'Autoridade'},{pls:['tt','ig'],t:'POV: um dia na empresa',d:'Bastidores humanizam a marca.',tp:'Bastidores'},{pls:['yt','li'],t:'Case de sucesso',d:'Depoimento em vídeo. Prova social.',tp:'Prova Social'}];
  document.getElementById('igrid').innerHTML=ideas.map(i=>`<div class="ic"><div style="display:flex;gap:6px;margin-bottom:8px">${i.pls.map(p=>`<i class="${PI[p].ic}" style="color:${PI[p].cl};font-size:13px"></i>`).join('')}</div><div style="font-size:13px;font-weight:500;color:var(--text);margin-bottom:6px">${i.t}</div><div style="font-size:11px;color:var(--text3);line-height:1.5">${i.d}</div><div class="ict">${i.tp}</div></div>`).join('');
}

// ── SEO ───────────────────────────────────────────────────────────────
function rSEO(){
  const kws=[{w:'social media pequenas empresas',v:'2.900',d:'médio'},{w:'como fazer marketing digital',v:'8.100',d:'alto'},{w:'calendário editorial',v:'1.600',d:'baixo'},{w:'postagem para instagram',v:'4.400',d:'médio'},{w:'gestão de redes sociais',v:'3.200',d:'médio'}];
  const db={baixo:'bg',médio:'ba',alto:'br'};
  document.getElementById('kwl').innerHTML=kws.map(k=>`<div style="display:flex;align-items:center;gap:10px;padding:8px 12px;background:var(--bg3);border:1px solid var(--border);border-radius:var(--r);margin-bottom:8px;font-size:12px"><div style="flex:1;font-weight:500;color:var(--text)">${k.w}</div><div style="font-size:11px;color:var(--text3);width:60px;text-align:right">${k.v}/mês</div><span class="bdg ${db[k.d]}" style="width:50px;justify-content:center">${k.d}</span><button class="btn g s" style="padding:3px 8px"><i class="fa-solid fa-plus"></i></button></div>`).join('');
  const cks=[{ok:true,l:'Título com palavra-chave'},{ok:true,l:'Meta description otimizada'},{ok:false,l:'Alt text nas imagens'},{ok:true,l:'URL amigável'},{ok:false,l:'Links internos'},{ok:true,l:'Conteúdo acima de 800 palavras'}];
  document.getElementById('seock').innerHTML=cks.map(c=>`<div style="display:flex;align-items:center;gap:8px;padding:7px 0;border-bottom:1px solid var(--border);font-size:12px"><i class="fa-solid fa-${c.ok?'circle-check':'circle-xmark'}" style="color:${c.ok?'var(--green)':'var(--red)'};font-size:14px"></i><span style="color:${c.ok?'var(--text2)':'var(--text3)'}">${c.l}</span></div>`).join('');
}

// ── JORNADA ───────────────────────────────────────────────────────────
function rJor(){
  const stages=[{p:100,l:'Alcance',n:'12.400',c:'#5b4cf5'},{p:68,l:'Visitantes',n:'8.432',c:'#7c6fef'},{p:32,l:'Engajados',n:'3.968',c:'#3b82f6'},{p:18,l:'Leads',n:'2.234',c:'#10b981'},{p:8,l:'Prospects',n:'992',c:'#f59e0b'},{p:3,l:'Clientes',n:'372',c:'#ec4899'}];
  document.getElementById('funl').innerHTML=stages.map(s=>`<div class="fr"><div class="flb">${s.l}</div><div class="fbb"><div class="ff" style="width:${s.p}%;background:${s.c}18;color:${s.c}">${s.n}</div></div><div class="fn">${s.p}%</div></div>`).join('');
  const tps=[{ic:'fa-brands fa-instagram',cl:'#e4405f',lb:'Instagram',p:38,n:'4.720'},{ic:'fa-brands fa-tiktok',cl:'#333',lb:'TikTok',p:28,n:'3.480'},{ic:'fa-brands fa-youtube',cl:'#f00',lb:'YouTube',p:18,n:'2.240'},{ic:'fa-brands fa-facebook',cl:'#1877f2',lb:'Facebook',p:10,n:'1.244'},{ic:'fa-brands fa-linkedin',cl:'#0a66c2',lb:'LinkedIn',p:6,n:'746'}];
  document.getElementById('tpts').innerHTML=tps.map(t=>`<div style="display:flex;align-items:center;gap:10px;margin-bottom:11px"><i class="${t.ic}" style="color:${t.cl};font-size:15px;width:16px;text-align:center"></i><div style="flex:1"><div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:3px"><span style="color:var(--text2)">${t.lb}</span><span style="color:var(--text3)">${t.n}</span></div><div class="pw"><div class="pf" style="width:${t.p}%;background:${t.cl};opacity:.7"></div></div></div></div>`).join('');
  const jst=[{ic:'fa-solid fa-eye',c:'#5b4cf5',bg:'rgba(91,76,245,.08)',l:'Descoberta',d:'Redes & SEO'},{ic:'fa-solid fa-hand-pointer',c:'#3b82f6',bg:'rgba(59,130,246,.08)',l:'1º Contato',d:'Post ou anúncio'},{ic:'fa-solid fa-fire',c:'#f59e0b',bg:'rgba(245,158,11,.08)',l:'Interesse',d:'Engajamento'},{ic:'fa-solid fa-star',c:'#10b981',bg:'rgba(16,185,129,.08)',l:'Qualificação',d:'Lead capturado'},{ic:'fa-solid fa-handshake',c:'#ec4899',bg:'rgba(236,72,153,.08)',l:'Proposta',d:'Oferta enviada'},{ic:'fa-solid fa-trophy',c:'#f59e0b',bg:'rgba(245,158,11,.08)',l:'Conversão',d:'Cliente ativo'}];
  document.getElementById('jstg').innerHTML=jst.map(s=>`<div style="text-align:center;padding:14px 8px;background:${s.bg};border:1px solid ${s.c}20;border-radius:var(--r)"><div style="width:34px;height:34px;border-radius:50%;background:${s.c}18;border:1px solid ${s.c};display:flex;align-items:center;justify-content:center;margin:0 auto 8px"><i class="${s.ic}" style="color:${s.c};font-size:13px"></i></div><div style="font-size:12px;font-weight:600;color:var(--text);margin-bottom:2px">${s.l}</div><div style="font-size:10px;color:var(--text3)">${s.d}</div></div>`).join('');
}

// ── QUICK TIPS ────────────────────────────────────────────────────────
function rQtips(){
  const tips=[{ic:'fa-brands fa-instagram',cl:'#e4405f',lb:'Instagram',tip:'Carrossel educativo · Stories com enquete · Reels tendência'},{ic:'fa-brands fa-tiktok',cl:'#333',lb:'TikTok',tip:'POV da rotina · Dueto trend · Tutorial 30s'},{ic:'fa-brands fa-youtube',cl:'#f00',lb:'YouTube',tip:'Shorts educativo · "3 dicas" · Bastidores'},{ic:'fa-brands fa-facebook',cl:'#1877f2',lb:'Facebook',tip:'Post com pergunta · Depoimento · Oferta'},{ic:'fa-brands fa-linkedin',cl:'#0a66c2',lb:'LinkedIn',tip:'Case de sucesso · Opinião do setor · Dica profissional'}];
  document.getElementById('qtips').innerHTML=tips.map(t=>`<div style="background:var(--bg3);border:1px solid var(--border);border-radius:var(--r);padding:14px;border-top:3px solid ${t.cl}"><div style="display:flex;align-items:center;gap:7px;margin-bottom:9px"><i class="${t.ic}" style="color:${t.cl};font-size:16px"></i><span style="font-size:12px;font-weight:600;color:var(--text)">${t.lb}</span></div><div style="font-size:11px;color:var(--text3);line-height:1.6">${t.tip}</div></div>`).join('');
}

// ── CONFIG ────────────────────────────────────────────────────────────
function rCfg(){
  if(CU.t==='a'){
    document.getElementById('cfgav').style.cssText='background:rgba(91,76,245,.15);color:var(--accent);width:56px;height:56px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700';
    document.getElementById('cfgav').textContent='ADM';
    document.getElementById('cfgnm').textContent='Administrador';
    document.getElementById('cfgrl').textContent=AE;
    document.getElementById('cfgbd').innerHTML='<i class="fa-solid fa-shield-halved"></i> Acesso Total';
    document.getElementById('cfgn1').textContent='Painel Administrativo';
    document.getElementById('cfgn2').textContent='Gestão de todas as empresas';
    document.getElementById('cfgn3').textContent=AE;
  } else {
    const d=CU.data;
    document.getElementById('cfgav').style.cssText=`background:${d.cl}18;color:${d.cl};width:56px;height:56px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:700`;
    document.getElementById('cfgav').textContent=d.av;
    document.getElementById('cfgnm').textContent=d.nome;
    document.getElementById('cfgrl').textContent='Conta Empresa';
    document.getElementById('cfgbd').innerHTML=`<i class="fa-solid fa-key"></i> ${d.code}`;
    document.getElementById('cfgn1').textContent=d.nome;
    document.getElementById('cfgn2').textContent=d.nicho||'—';
    document.getElementById('cfgn3').textContent=d.code;
  }
}
function editCfg(f){
  _ec=f;
  const lb={nome:'Nome da Empresa',nicho:'Nicho de Atuação'};
  document.getElementById('medct').textContent='Editar '+lb[f];
  document.getElementById('medcl').textContent=lb[f];
  document.getElementById('medcv').value=CU.data[f]||'';
  opM('medc');
}
function svCfg(){
  const v=document.getElementById('medcv').value.trim();
  if(!v){alert('Campo não pode ser vazio.');return;}
  CU.data[_ec]=v;
  const e=DB.empresas.find(x=>x.id===CU.data.id);if(e)e[_ec]=v;
  rCfg();setupSB();clM('medc');
}
function cpCod(){
  if(CU.t==='e'){
    navigator.clipboard.writeText(CU.data.code).catch(()=>{});
    const b=event.target.closest('button');
    b.innerHTML='<i class="fa-solid fa-check"></i>Copiado!';b.style.color='var(--green)';
    setTimeout(()=>{b.innerHTML='<i class="fa-solid fa-copy"></i>Copiar';b.style.color='';},2000);
  }
}

// ── ADM ───────────────────────────────────────────────────────────────
function rAdmD(){
  document.getElementById('ame').textContent=DB.empresas.filter(x=>x.ativo).length;
  document.getElementById('amc').textContent=DB.codigos.length;
  const lu=DB.codigos.filter(c=>c.used).slice(-1)[0];
  document.getElementById('amu').textContent=lu?lu.code:'—';
  document.getElementById('acmini').innerHTML=DB.empresas.map(e=>`<div style="display:flex;align-items:center;gap:10px;padding:8px 0;border-bottom:1px solid var(--border)"><div style="width:30px;height:30px;border-radius:8px;background:${e.cl}18;color:${e.cl};display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0">${e.av}</div><div style="flex:1"><div style="font-size:12px;font-weight:500;color:var(--text)">${e.nome}</div><div style="font-size:10px;color:var(--text3)">${e.code} · ${e.nicho}</div></div><span class="bdg ${e.ativo?'bg':'ba'}">${e.ativo?'Ativo':'Inativo'}</span></div>`).join('');
  document.getElementById('alog').innerHTML=[{c:'AG123481',n:'Clínica Saúde Mais',t:'Hoje 10:42',tp:'in'},{c:'AG123742',n:'Studio Fitness Flow',t:'Hoje 08:15',tp:'in'},{c:'AG123481',n:'Clínica Saúde Mais',t:'Ontem 19:30',tp:'out'},{c:'AG123319',n:'Restaurante Sabor',t:'11/05 14:20',tp:'in'}].map(l=>`<div class="tli"><div class="tld" style="background:${l.tp==='in'?'var(--gbg)':'var(--bg3)'};color:${l.tp==='in'?'var(--green)':'var(--text3)'}"><i class="fa-solid fa-${l.tp==='in'?'right-to-bracket':'right-from-bracket'}" style="font-size:10px"></i></div><div><div class="tlt">${l.c} — ${l.n}</div><div class="tls">${l.t}</div></div></div>`).join('');
}
function rAdmE(){
  document.getElementById('bne').textContent=DB.empresas.length;
  document.getElementById('elist').innerHTML=DB.empresas.map((e,i)=>`<div class="cr"><div class="ca" style="background:${e.cl}18;color:${e.cl}">${e.av}</div><div style="flex:1"><div style="font-size:13px;font-weight:600;color:var(--text)">${e.nome}</div><div style="font-size:11px;color:var(--text3);margin-top:2px"><i class="fa-solid fa-key" style="font-size:10px;color:var(--accent);margin-right:4px"></i>${e.code} · ${e.nicho} · ${e.resp}${e.wh?' · '+e.wh:''}</div></div><span class="bdg ${e.ativo?'bg':'ba'}">${e.ativo?'Ativo':'Inativo'}</span><button class="btn s ${e.ativo?'':'sc'}" onclick="togEmp(${i})"><i class="fa-solid fa-${e.ativo?'pause':'play'}"></i>${e.ativo?'Desativar':'Ativar'}</button><button class="btn s" onclick="opEmpEd(${i})"><i class="fa-solid fa-pen"></i>Editar</button><button class="btn g s" onclick="cnf('Remover empresa?','Todos os dados serão removidos.',()=>{DB.empresas.splice(${i},1);rAdmE();rAdmD();})"><i class="fa-solid fa-trash" style="color:var(--red)"></i></button></div>`).join('');
}
function togEmp(i){DB.empresas[i].ativo=!DB.empresas[i].ativo;rAdmE();rAdmD();}
function opEmp(){
  document.getElementById('eeid').value='';
  document.getElementById('mempt').textContent='Nova Empresa';
  ['enome','enic','eresp','ewh'].forEach(id=>document.getElementById(id).value='');
  let n,c;do{n=Math.floor(100+Math.random()*900);c='AG123'+n;}while(DB.codigos.find(x=>x.code===c));
  document.getElementById('ecod').value=c;
  opM('memp');
}
function opEmpEd(i){
  const e=DB.empresas[i];
  document.getElementById('eeid').value=i;
  document.getElementById('mempt').textContent='Editar Empresa';
  document.getElementById('enome').value=e.nome;
  document.getElementById('enic').value=e.nicho;
  document.getElementById('eresp').value=e.resp;
  document.getElementById('ewh').value=e.wh||'';
  document.getElementById('ecod').value=e.code;
  opM('memp');
}
function svEmp(){
  const nome=document.getElementById('enome').value.trim();
  const nic=document.getElementById('enic').value.trim();
  const resp=document.getElementById('eresp').value.trim();
  const wh=document.getElementById('ewh').value.trim();
  const code=document.getElementById('ecod').value;
  if(!nome||!nic||!resp){alert('Preencha nome, nicho e responsável.');return;}
  const ei=document.getElementById('eeid').value;
  if(ei!==''){
    const e=DB.empresas[parseInt(ei)];
    e.nome=nome;e.nicho=nic;e.resp=resp;e.wh=wh;
  } else {
    const cls=['#5b4cf5','#10b981','#f59e0b','#ec4899','#3b82f6','#ef4444'];
    const ne={id:Date.now(),nome,nicho:nic,resp,wh,code,ativo:true,ul:'recém cadastrado',av:nome.split(' ').map(w=>w[0]).join('').slice(0,2).toUpperCase(),cl:cls[DB.empresas.length%cls.length]};
    DB.empresas.push(ne);
    DB.codigos.push({code,emp:nome,used:false,dt:new Date().toLocaleDateString('pt-BR')});
    DB.posts[ne.id]=[];DB.mids[ne.id]=[];
  }
  clM('memp');rAdmE();rAdmD();rCods();
}
function rCods(){
  document.getElementById('amc').textContent=DB.codigos.length;
  document.getElementById('clist').innerHTML=DB.codigos.map((c,i)=>`<div style="display:flex;align-items:center;gap:12px;padding:10px 12px;background:var(--bg3);border:1px solid var(--border);border-radius:var(--r);margin-bottom:8px"><div style="font-size:14px;font-weight:700;color:var(--accent);font-family:monospace;min-width:90px">${c.code}</div><div style="flex:1;font-size:12px;color:var(--text2)">${c.emp}</div><div style="font-size:11px;color:var(--text3)">${c.dt}</div><span class="bdg ${c.used?'bg':'bb'}">${c.used?'Em uso':'Disponível'}</span><button class="btn g s" onclick="navigator.clipboard.writeText('${c.code}');this.innerHTML='<i class=fa-solid fa-check style=color:var(--green)></i>';setTimeout(()=>this.innerHTML='<i class=fa-solid fa-copy></i>',1500)"><i class="fa-solid fa-copy"></i></button>${!c.used?`<button class="btn g s" onclick="cnf('Excluir código?','${c.code} será removido.',()=>{DB.codigos.splice(${i},1);rCods();})"><i class="fa-solid fa-trash" style="color:var(--red)"></i></button>`:''}</div>`).join('');
}
function gnCod(){
  let n,c;do{n=Math.floor(100+Math.random()*900);c='AG123'+n;}while(DB.codigos.find(x=>x.code===c));
  DB.codigos.push({code:c,emp:'—',used:false,dt:new Date().toLocaleDateString('pt-BR')});rCods();
}

// ── AI ────────────────────────────────────────────────────────────────
function openAI(){document.getElementById('aip').classList.add('on');}
function closeAI(){document.getElementById('aip').classList.remove('on');}
async function sendAI(){
  const inp=document.getElementById('aiinp');const msg=inp.value.trim();if(!msg)return;
  const el=document.getElementById('aims');
  el.innerHTML+=`<div class="amsg u fi">${msg}</div>`;
  inp.value='';
  el.innerHTML+=`<div class="amsg b fi" id="ald"><i class="fa-solid fa-circle-notch spin" style="margin-right:6px"></i>Pensando...</div>`;
  el.scrollTop=el.scrollHeight;
  const ms=gMids();const ctx=ms.length?`Empresa tem ${ms.length} mídias, investimento R$${ms.reduce((s,m)=>s+m.inv,0)}, ${ms.reduce((s,m)=>s+m.led,0)} leads. `:'';
  try{
    const r=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,messages:[{role:'user',content:`Especialista em marketing digital. ${ctx}Responda em português, prático e direto. Pergunta: ${msg}`}]})});
    const d=await r.json();
    document.getElementById('ald').outerHTML=`<div class="amsg b fi">${(d.content?.map(b=>b.text||'').join('')||'Erro.').replace(/\n/g,'<br>')}</div>`;
  }catch(e){document.getElementById('ald').outerHTML=`<div class="amsg b fi" style="color:var(--red)">Erro ao conectar.</div>`;}
  el.scrollTop=el.scrollHeight;
}
async function gnIdeias(){
  const n=document.getElementById('nic').value.trim();if(!n){document.getElementById('nic').focus();return;}
  const r=document.getElementById('ires');r.style.display='block';r.textContent='Gerando ideias...';
  try{const x=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:900,messages:[{role:'user',content:`Nicho "${n}": 9 ideias de posts (3 Instagram, 3 TikTok/Reels, 3 YouTube/LinkedIn). Cada: título, formato, objetivo e gancho. Português.`}]})});const d=await x.json();r.textContent=d.content?.map(b=>b.text||'').join('')||'Erro.';}catch(e){r.textContent='Erro ao conectar.';}
}
async function gnDicas(){
  const n=document.getElementById('nicD').value.trim();const p=document.getElementById('platD').value;if(!n){document.getElementById('nicD').focus();return;}
  const l=document.getElementById('dicl');const r=document.getElementById('dicr');r.style.display='none';l.style.display='block';
  try{const x=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,messages:[{role:'user',content:`Grade semanal (seg a sex) para nicho "${n}" em ${p}. Cada dia: dia, plataforma, formato, tema e gancho criativo. Use emojis. Português.`}]})});const d=await x.json();const t=d.content?.map(b=>b.text||'').join('')||'Erro.';l.style.display='none';r.style.display='block';r.textContent=t;}catch(e){l.style.display='none';r.style.display='block';r.textContent='Erro ao conectar.';}
}
async function anROI(){
  const inp=document.getElementById('riai').value.trim();if(!inp){document.getElementById('riai').focus();return;}
  const inv=document.getElementById('ri1').value;const led=document.getElementById('ri2').value;const vnd=document.getElementById('ri3').value;const tck=document.getElementById('ri4').value;
  const r=document.getElementById('riar');r.style.display='block';r.textContent='Analisando...';
  try{const x=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:800,messages:[{role:'user',content:`Especialista ROI. Campanha: R$${inv} investido, ${led} leads, ${vnd} vendas, ticket R$${tck}. Pergunta: "${inp}". Análise prática. Português. Emojis.`}]})});const d=await x.json();r.textContent=d.content?.map(b=>b.text||'').join('')||'Erro.';}catch(e){r.textContent='Erro ao conectar.';}
}
// ── INTEGRAÇÕES ───────────────────────────────────────────────────────
const INT_PLATFORMS={
  ig:{id:'ig',label:'Instagram',icon:'fa-brands fa-instagram',color:'#e4405f',bg:'rgba(228,64,95,.08)',desc:'Perfil, seguidores, posts e Stories',scopes:'instagram_basic, instagram_content_publish',tip:'Acesse instagram.com → Configurações → Aplicativos e Sites → Tokens. Ou use o Meta for Developers para gerar um token de acesso de longa duração.',extra:''},
  meta:{id:'meta',label:'Meta Ads',icon:'fa-brands fa-facebook',color:'#1877f2',bg:'rgba(24,119,242,.08)',desc:'Campanhas, gastos, leads e métricas do Facebook + Instagram Ads',scopes:'ads_read, ads_management',tip:'Acesse business.facebook.com → Configurações → Acesso à API → Token de acesso de sistema. Selecione permissões: ads_read e ads_management.',extra:'<div class="mf"><label>ID da Conta de Anúncios</label><input type="text" id="int-adaccount" placeholder="act_123456789"></div>'},
  tiktok:{id:'tiktok',label:'TikTok',icon:'fa-brands fa-tiktok',color:'#1a1a2e',bg:'rgba(30,30,50,.06)',desc:'Perfil, vídeos, visualizações e métricas de conteúdo',scopes:'user.info.basic, video.list',tip:'Acesse developers.tiktok.com → Meu App → Credenciais → Token de acesso. Necessário ter conta TikTok for Business.',extra:''},
  youtube:{id:'youtube',label:'YouTube',icon:'fa-brands fa-youtube',color:'#ff0000',bg:'rgba(255,0,0,.06)',desc:'Canal, visualizações, inscritos e desempenho de vídeos',scopes:'youtube.readonly, yt-analytics.readonly',tip:'Acesse console.cloud.google.com → APIs e Serviços → Credenciais → Criar credenciais → Token OAuth. Ative a YouTube Data API v3.',extra:''},
  linkedin:{id:'linkedin',label:'LinkedIn',icon:'fa-brands fa-linkedin',color:'#0a66c2',bg:'rgba(10,102,194,.08)',desc:'Página da empresa, posts, alcance e métricas de anúncios',scopes:'r_organization_social, r_ads',tip:'Acesse linkedin.com/developers → Meu App → Auth → Tokens OAuth 2.0. Solicite as permissões r_organization_social e rw_organization_admin.',extra:'<div class="mf"><label>ID da Página / Empresa</label><input type="text" id="int-orgid" placeholder="urn:li:organization:12345"></div>'},
  google:{id:'google',label:'Google Ads',icon:'fa-brands fa-google',color:'#4a9eff',bg:'rgba(74,158,255,.08)',desc:'Campanhas de busca, gastos, cliques e conversões',scopes:'adwords, analytics.readonly',tip:'Acesse console.cloud.google.com → Google Ads API. Gere um token de desenvolvedor no Google Ads → Ferramentas → Centro de API. Necessário conta de desenvolvedor verificada.',extra:'<div class="mf"><label>ID do Cliente Google Ads</label><input type="text" id="int-customerid" placeholder="123-456-7890"></div>'},
};

// Armazena conexões por empresa
if(!DB.integracoes)DB.integracoes={};
function gInts(){return DB.integracoes[CU?.data?.id]||{};}
function sInts(o){if(CU?.data?.id)DB.integracoes[CU.data.id]=o;}

let _intMethod='', _intPlatform='';

function rInt(){
  const ints=gInts();
  const cards=document.getElementById('int-cards');
  cards.innerHTML=Object.values(INT_PLATFORMS).map(p=>{
    const conn=ints[p.id];
    return `<div style="background:var(--bg2);border:1px solid ${conn?p.color+'40':'var(--border)'};border-radius:var(--rl);padding:20px;box-shadow:var(--sh);transition:border-color .2s">
      <div style="display:flex;align-items:flex-start;gap:14px;margin-bottom:14px">
        <div style="width:44px;height:44px;border-radius:12px;background:${p.bg};display:flex;align-items:center;justify-content:center;flex-shrink:0">
          <i class="${p.icon}" style="color:${p.color};font-size:20px"></i>
        </div>
        <div style="flex:1">
          <div style="font-size:14px;font-weight:600;color:var(--text);margin-bottom:3px">${p.label}</div>
          <div style="font-size:11px;color:var(--text3);line-height:1.5">${p.desc}</div>
        </div>
        ${conn?`<div style="width:10px;height:10px;border-radius:50%;background:var(--green);flex-shrink:0;margin-top:4px" title="Conectado"></div>`:''}
      </div>
      ${conn?`
        <div style="background:var(--gbg);border:1px solid rgba(16,185,129,.2);border-radius:var(--r);padding:10px 12px;margin-bottom:12px">
          <div style="display:flex;align-items:center;gap:8px;margin-bottom:4px">
            <i class="fa-solid fa-circle-check" style="color:var(--green);font-size:12px"></i>
            <span style="font-size:12px;font-weight:600;color:var(--green)">Conectado</span>
          </div>
          <div style="font-size:11px;color:var(--text2)">Conta: <strong>${conn.nome||'—'}</strong></div>
          <div style="font-size:11px;color:var(--text3);margin-top:2px">Via ${conn.method==='oauth'?'OAuth':'Token manual'} · ${conn.dt}</div>
        </div>
        <div style="display:flex;gap:8px">
          <button class="btn s" style="flex:1;justify-content:center" onclick="verInt('${p.id}')"><i class="fa-solid fa-eye"></i>Ver detalhes</button>
          <button class="btn s d" onclick="desconectar('${p.id}')"><i class="fa-solid fa-link-slash"></i></button>
        </div>`:`
        <div style="font-size:11px;color:var(--text3);margin-bottom:12px;background:var(--bg3);border-radius:var(--r);padding:8px 10px">
          <i class="fa-solid fa-lock" style="margin-right:4px;opacity:.5"></i>Permissões: <em>${p.scopes}</em>
        </div>
        <button class="btn p" style="width:100%;justify-content:center" onclick="opInt('${p.id}')">
          <i class="fa-solid fa-plug"></i>Conectar ${p.label}
        </button>`}
    </div>`;
  }).join('');

  // Dados coletados
  const conectados=Object.values(ints);
  const ddiv=document.getElementById('int-dados');
  if(conectados.length){
    ddiv.style.display='block';
    document.getElementById('int-dados-inner').innerHTML=conectados.map(c=>{
      const p=INT_PLATFORMS[c.plat];
      return `<div style="display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--border)">
        <i class="${p.icon}" style="color:${p.color};font-size:16px;width:20px;text-align:center"></i>
        <div style="flex:1">
          <div style="font-size:13px;font-weight:500;color:var(--text)">${p.label} — ${c.nome||'—'}</div>
          <div style="font-size:11px;color:var(--text3)">Token: ${c.token?c.token.slice(0,20)+'…':'—'} · Conectado ${c.dt}</div>
        </div>
        <span class="bdg bg">Ativo</span>
      </div>`;
    }).join('');
  } else {
    ddiv.style.display='none';
  }
}

function opInt(pid){
  _intPlatform=pid;
  const p=INT_PLATFORMS[pid];
  document.getElementById('mintt').textContent='Conectar '+p.label;
  document.getElementById('intid').value=pid;
  intStep(1);
  opM('mint');
}

function intStep(step, method=''){
  if(method)_intMethod=method;
  document.getElementById('int-step1').style.display=step===1?'block':'none';
  document.getElementById('int-step-oauth').style.display=(step===2&&_intMethod==='oauth')?'block':'none';
  document.getElementById('int-step-token').style.display=(step===2&&_intMethod==='token')?'block':'none';
  if(step===2&&_intMethod==='token'){
    const p=INT_PLATFORMS[_intPlatform];
    document.getElementById('int-token-tip').textContent=p.tip;
    document.getElementById('int-token-extra').innerHTML=p.extra;
    document.getElementById('int-nome').value='';
    document.getElementById('int-token').value='';
    document.getElementById('int-user').value='';
  }
}

function simOAuth(){
  const p=INT_PLATFORMS[_intPlatform];
  const box=document.getElementById('oauth-status');
  box.innerHTML=`<div style="text-align:center;padding:10px 0">
    <i class="fa-solid fa-circle-notch spin" style="font-size:24px;color:var(--accent);margin-bottom:12px;display:block"></i>
    <div style="font-size:13px;font-weight:500;color:var(--text);margin-bottom:4px">Aguardando autorização...</div>
    <div style="font-size:11px;color:var(--text3)">Simulando janela de login do ${p.label}</div>
  </div>`;
  setTimeout(()=>{
    box.innerHTML=`<div style="text-align:center;padding:10px 0">
      <i class="fa-solid fa-circle-check" style="font-size:28px;color:var(--green);margin-bottom:12px;display:block"></i>
      <div style="font-size:14px;font-weight:600;color:var(--green);margin-bottom:6px">Autorização simulada com sucesso!</div>
      <div style="font-size:12px;color:var(--text3);margin-bottom:16px">Em produção, o token seria salvo automaticamente no servidor.</div>
      <button class="btn p" onclick="salvarOAuth()"><i class="fa-solid fa-check"></i>Confirmar Conexão (simulação)</button>
    </div>`;
  }, 2000);
}

function salvarOAuth(){
  const pid=document.getElementById('intid').value;
  const p=INT_PLATFORMS[pid];
  const ints=gInts();
  ints[pid]={plat:pid,nome:'@conta_simulada',token:'oauth_sim_token_'+Date.now(),user:'id_simulado',method:'oauth',dt:new Date().toLocaleDateString('pt-BR')};
  sInts(ints);clM('mint');rInt();
  showToast(p.label+' conectado via OAuth (simulação)!','green');
}

function svInt(){
  const pid=document.getElementById('intid').value;
  const p=INT_PLATFORMS[pid];
  const nome=document.getElementById('int-nome').value.trim();
  const token=document.getElementById('int-token').value.trim();
  const user=document.getElementById('int-user').value.trim();
  if(!token){alert('Cole o token de acesso para continuar.');return;}
  const ints=gInts();
  const extra={};
  if(pid==='meta'){const el=document.getElementById('int-adaccount');if(el)extra.adaccount=el.value.trim();}
  if(pid==='linkedin'){const el=document.getElementById('int-orgid');if(el)extra.orgid=el.value.trim();}
  if(pid==='google'){const el=document.getElementById('int-customerid');if(el)extra.customerid=el.value.trim();}
  ints[pid]={plat:pid,nome:nome||user||'Conta conectada',token,user,...extra,method:'token',dt:new Date().toLocaleDateString('pt-BR')};
  sInts(ints);clM('mint');rInt();
  showToast(p.label+' conectado com sucesso!','green');
}

function verInt(pid){
  const ints=gInts();const c=ints[pid];const p=INT_PLATFORMS[pid];
  document.getElementById('mint2t').textContent=p.label+' — Detalhes';
  document.getElementById('mint2body').innerHTML=`
    <div style="display:flex;align-items:center;gap:14px;margin-bottom:20px;padding:14px;background:${p.bg};border-radius:var(--r)">
      <div style="width:44px;height:44px;border-radius:12px;background:${p.color}15;display:flex;align-items:center;justify-content:center">
        <i class="${p.icon}" style="color:${p.color};font-size:20px"></i>
      </div>
      <div>
        <div style="font-size:14px;font-weight:600;color:var(--text)">${p.label}</div>
        <div style="font-size:12px;color:var(--green);margin-top:2px"><i class="fa-solid fa-circle-check" style="margin-right:4px"></i>Conectado</div>
      </div>
    </div>
    <div style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.07em;color:var(--text3);margin-bottom:10px">Informações da conexão</div>
    <div style="display:flex;flex-direction:column;gap:0">
      ${[['Conta / Perfil',c.nome||'—'],['Usuário / ID',c.user||'—'],['Método',c.method==='oauth'?'OAuth (autorização automática)':'Token manual'],['Data de conexão',c.dt],['Permissões',p.scopes],['Token',c.token?(c.token.slice(0,32)+'…'):'—']].map(([l,v])=>`<div style="display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--border)"><div style="width:140px;font-size:11px;font-weight:600;color:var(--text3);flex-shrink:0">${l}</div><div style="font-size:12px;color:var(--text);font-family:${l==='Token'?'monospace':'inherit'};font-size:${l==='Token'?'11px':'12px'}">${v}</div></div>`).join('')}
    </div>
    <div style="background:var(--abg);border:1px solid rgba(245,158,11,.2);border-radius:var(--r);padding:12px;margin-top:16px;font-size:12px;color:var(--text2)">
      <i class="fa-solid fa-triangle-exclamation" style="color:var(--amber);margin-right:6px"></i>
      O token está salvo apenas nesta sessão. Com o backend, ele será criptografado e armazenado com segurança.
    </div>`;
  document.getElementById('mint2del').onclick=()=>{desconectar(pid);clM('mint2');};
  opM('mint2');
}

function desconectar(pid){
  const p=INT_PLATFORMS[pid];
  cnf('Desconectar '+p.label+'?','A conexão será removida. Você poderá reconectar a qualquer momento.',()=>{
    const ints=gInts();delete ints[pid];sInts(ints);rInt();
    showToast(p.label+' desconectado.','amber');
  });
}

function showToast(msg, type='green'){
  const t=document.createElement('div');
  const cl={green:'var(--green)',amber:'var(--amber)',red:'var(--red)'}[type]||'var(--green)';
  t.style.cssText=`position:fixed;bottom:24px;right:24px;background:var(--bg2);border:1px solid ${cl}60;border-left:3px solid ${cl};border-radius:var(--r);padding:12px 18px;font-size:13px;font-weight:500;color:var(--text);box-shadow:var(--shm);z-index:9999;animation:fu .3s ease;display:flex;align-items:center;gap:10px`;
  t.innerHTML=`<i class="fa-solid fa-circle-check" style="color:${cl}"></i>${msg}`;
  document.body.appendChild(t);
  setTimeout(()=>t.remove(), 3000);
}

async function anSEO(){
  const t=document.getElementById('seot').value.trim();if(!t){document.getElementById('seot').focus();return;}
  const r=document.getElementById('seor');r.style.display='block';r.textContent='Analisando...';
  try{const x=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:800,messages:[{role:'user',content:`SEO expert. Para "${t}": 8 palavras-chave long tail, 3 títulos SEO, 3 dicas on-page. Português, emojis.`}]})});const d=await x.json();r.textContent=d.content?.map(b=>b.text||'').join('')||'Erro.';}catch(e){r.textContent='Erro ao conectar.';}
}
</script>
</body>
</html>
