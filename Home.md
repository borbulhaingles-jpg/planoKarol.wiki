<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Plano de Estudos · The Daily Standup · Karol Brainer</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#FDEFDB;font-family:'Montserrat',sans-serif;color:#2a2a2a}
.hdr{background:#1F4D3A;padding:44px 40px 36px;text-align:center}
.hdr-brand{font-size:10px;font-weight:700;letter-spacing:3px;color:rgba(253,239,219,.5);text-transform:uppercase;margin-bottom:3px}
.hdr-name{font-family:'Playfair Display',serif;font-size:26px;color:#FDEFDB;letter-spacing:1px}
.hdr-line{width:50px;height:2px;background:#DAA520;margin:12px auto}
.hdr-tag{display:inline-block;background:#DAA520;color:#1F4D3A;font-size:9px;font-weight:700;letter-spacing:2px;text-transform:uppercase;padding:4px 16px;border-radius:20px;margin-bottom:14px}
.hdr-title{font-family:'Playfair Display',serif;font-size:38px;color:#FDEFDB;line-height:1.15;margin-bottom:6px}
.hdr-sub{font-size:13px;font-weight:300;color:rgba(253,239,219,.6);letter-spacing:.5px;margin-bottom:24px;font-style:italic}
.hdr-meta{display:flex;justify-content:center;gap:48px;padding-top:20px;border-top:1px solid rgba(218,165,32,.2)}
.hdr-mi label{font-size:8px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:#DAA520;display:block;margin-bottom:3px}
.hdr-mi span{font-family:'Playfair Display',serif;font-size:15px;color:#FDEFDB}
.wrap{max-width:860px;margin:0 auto;padding:36px 20px}
.quote{background:#1F4D3A;border-radius:14px;margin-bottom:32px;padding:24px 36px;text-align:center}
.quote p{font-family:'Playfair Display',serif;font-size:17px;font-style:italic;color:#FDEFDB;line-height:1.65}
.quote cite{font-size:11px;color:#DAA520;display:block;margin-top:10px;font-weight:600;letter-spacing:1px;font-style:normal}
.prog{background:white;border-radius:12px;border:1px solid #E8DCCB;padding:18px 28px;margin-bottom:32px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px}
.prog-days{display:flex;align-items:center;gap:8px}
.pd{width:44px;height:44px;border-radius:50%;border:2px solid #E8DCCB;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:#bbb}
.pd.a{border-color:#1F4D3A;color:#1F4D3A}
.pl{width:24px;height:2px;background:#E8DCCB}
.prog-info{font-size:12px;color:#888;text-align:right}
.prog-info strong{color:#1F4D3A;font-size:15px;display:block}
.card{background:white;border-radius:16px;margin-bottom:28px;overflow:hidden;border:1px solid #E8DCCB}
.ch{padding:24px 32px;display:flex;align-items:center;gap:20px}
.ch.g{background:#1F4D3A}
.ch.y{background:#DAA520}
.ch.r{background:#B23A3A}
.dn{font-family:'Playfair Display',serif;font-size:52px;font-weight:600;color:white;opacity:.22;line-height:1;min-width:48px}
.di{flex:1}
.dt{font-size:9px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,.5);margin-bottom:3px}
.dti{font-family:'Playfair Display',serif;font-size:22px;color:white;margin-bottom:3px}
.df{font-size:12px;color:rgba(255,255,255,.68);font-style:italic}
.dbdg{background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.28);border-radius:20px;padding:6px 14px;font-size:11px;font-weight:600;color:white;white-space:nowrap;text-align:center}
.act{padding:20px 32px;border-bottom:1px solid #F5EEE5;display:flex;gap:14px;align-items:flex-start;transition:background .2s}
.act:last-child{border-bottom:none}
.act:hover{background:#FDFAF5}
.act.done{opacity:.58;background:#F9F6F0}
.chk{width:22px;height:22px;min-width:22px;border-radius:50%;border:2px solid #E8DCCB;cursor:pointer;display:flex;align-items:center;justify-content:center;margin-top:3px;transition:all .2s;background:white;font-size:11px;color:transparent;user-select:none}
.chk.on{background:#1F4D3A;border-color:#1F4D3A;color:white}
.ab{flex:1}
.atm{font-size:9px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:#DAA520;margin-bottom:4px}
.ati{font-size:15px;font-weight:600;color:#1F4D3A;margin-bottom:7px}
.ade{font-size:13px;color:#555;line-height:1.7;margin-bottom:10px}
.ph{background:#FDEFDB;border-left:3px solid #DAA520;border-radius:0 8px 8px 0;padding:10px 12px;margin:5px 0;display:flex;align-items:center;gap:12px}
.pt{flex:1}
.pe{font-size:13px;font-weight:600;color:#1F4D3A}
.pp{font-size:10px;color:#888;font-style:italic;margin-top:2px}
.pr{font-size:10px;color:#B23A3A;font-style:italic;margin-top:1px}
.bsp{width:30px;height:30px;min-width:30px;border-radius:50%;border:none;background:#1F4D3A;color:white;cursor:pointer;font-size:13px;display:flex;align-items:center;justify-content:center;transition:all .2s;flex-shrink:0}
.bsp:hover{background:#DAA520;transform:scale(1.1)}
.bsp.pl{background:#DAA520;animation:pu .8s infinite}
@keyframes pu{0%,100%{transform:scale(1)}50%{transform:scale(1.15)}}
.eg{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:10px}
.eig{background:#FDEFDB;border-radius:10px;padding:12px;text-align:center;border:1px solid #E8DCCB}
.es{font-family:'Playfair Display',serif;font-size:22px;font-weight:600;margin-bottom:6px}
.es.t{color:#1F4D3A}.es.d{color:#DAA520}.es.i{color:#B23A3A}
.ew{font-size:11px;color:#555;line-height:2}
.mg{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}
.mi{background:#FFF8EE;border:1px solid #DAA520;border-radius:8px;padding:11px 12px;display:flex;align-items:flex-start;justify-content:space-between;gap:8px}
.men{font-size:12px;font-weight:600;color:#1F4D3A;margin-bottom:3px}
.mpr{font-size:10px;color:#B23A3A;font-style:italic}
.gg{display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:10px}
.gi{background:#FDEFDB;border:1px solid #E8DCCB;border-radius:8px;padding:9px 12px;display:flex;align-items:center;justify-content:space-between;gap:8px}
.gte{font-size:12px;font-weight:600;color:#1F4D3A}
.gpr{font-size:10px;color:#B23A3A;font-style:italic}
.warn{background:#FFF5F5;border-left:3px solid #B23A3A;border-radius:0 8px 8px 0;padding:10px 14px;margin-top:10px;font-size:12px;color:#B23A3A;font-weight:500;line-height:1.6}
.tip{background:#F0FFF8;border-left:3px solid #1F4D3A;border-radius:0 8px 8px 0;padding:10px 14px;margin-top:10px;font-size:12px;color:#1F4D3A;font-weight:500;line-height:1.6}
.wa{background:linear-gradient(135deg,#EBF9F1,#FDEFDB);padding:24px 32px;text-align:center;border-top:1px solid #E8DCCB}
.wati{font-family:'Playfair Display',serif;font-size:18px;color:#1F4D3A;margin-bottom:6px}
.wade{font-size:13px;color:#555;line-height:1.65;margin-bottom:16px}
.wade strong{color:#1F4D3A}
.bwa{display:inline-flex;align-items:center;gap:10px;background:#25D366;color:white;font-family:'Montserrat',sans-serif;font-size:13px;font-weight:600;padding:12px 28px;border-radius:30px;text-decoration:none;transition:all .2s;letter-spacing:.5px}
.bwa:hover{background:#1EBE58;transform:translateY(-2px)}
.pb{padding:12px 32px;background:#FDFAF5;border-top:1px solid #EDE4D6;display:flex;align-items:center;gap:12px}
.pbo{flex:1;height:4px;background:#E8DCCB;border-radius:2px;overflow:hidden}
.pbi{height:100%;background:#1F4D3A;border-radius:2px;transition:width .4s;width:0%}
.pbl{font-size:11px;font-weight:600;color:#1F4D3A;min-width:60px;text-align:right}
.cl{display:flex;flex-direction:column;gap:7px;margin-top:10px}
.ci{background:white;border:1px solid #E8DCCB;border-radius:8px;padding:10px 14px;display:flex;align-items:center;gap:10px;cursor:pointer;transition:all .2s;font-size:13px;color:#444;font-weight:500}
.ci:hover{border-color:#DAA520;background:#FFFBF0}
.ci .dot{width:18px;height:18px;min-width:18px;border-radius:50%;border:2px solid #E8DCCB;transition:all .2s;background:white;flex-shrink:0}
.ci.ok .dot{background:#1F4D3A;border-color:#1F4D3A}
.ftr{background:#1F4D3A;padding:32px 40px;text-align:center}
.fb{font-size:9px;font-weight:700;letter-spacing:3px;color:rgba(253,239,219,.4);text-transform:uppercase;margin-bottom:3px}
.fn{font-family:'Playfair Display',serif;font-size:20px;color:#FDEFDB}
.fl{width:36px;height:1px;background:#DAA520;margin:10px auto}
.fh{font-size:12px;color:rgba(253,239,219,.45)}
@media(max-width:600px){
  .eg{grid-template-columns:1fr}
  .mg{grid-template-columns:1fr}
  .gg{grid-template-columns:1fr}
  .hdr-meta{gap:20px;flex-wrap:wrap}
  .ch{flex-direction:column;gap:12px;padding:20px}
  .dn{font-size:36px}
  .act{padding:16px 20px}
  .wa{padding:20px}
  .pb{padding:10px 20px}
}
</style>
</head>
<body>

<!-- HEADER -->
<div class="hdr">
  <div class="hdr-brand">Teacher</div>
  <div class="hdr-name">Karoline Oliveira</div>
  <div class="hdr-line"></div>
  <div class="hdr-tag">Business English · Método BERC</div>
  <div class="hdr-title">Plano de Estudos<br><em>The Daily Standup</em></div>
  <div class="hdr-sub">3 dias · 30 minutos por sessão · Prática guiada</div>
  <div class="hdr-meta">
    <div class="hdr-mi"><label>Aluna</label><span>Karol Brainer</span></div>
    <div class="hdr-mi"><label>Nível</label><span>A2 → B1</span></div>
    <div class="hdr-mi"><label>Foco</label><span>Passado · Futuro · Gerenciamento</span></div>
  </div>
</div>

<div class="wrap">

  <!-- QUOTE -->
  <div class="quote">
    <p>"You can do this standup. You just did it. Now the goal is making it automatic — not perfect, automatic."</p>
    <cite>Teacher Karoline Oliveira</cite>
  </div>

  <!-- PROGRESS -->
  <div class="prog">
    <div class="prog-days">
      <div class="pd a" id="pd1">1</div>
      <div class="pl"></div>
      <div class="pd" id="pd2">2</div>
      <div class="pl"></div>
      <div class="pd" id="pd3">3</div>
    </div>
    <div class="prog-info">
      <strong id="prog-pct">0%</strong>
      atividades concluídas esta semana
    </div>
  </div>

  <!-- ============================= DIA 1 ============================= -->
  <div class="card">
    <div class="ch g">
      <div class="dn">01</div>
      <div class="di">
        <div class="dt">Dia 1 · Build</div>
        <div class="dti">Fundação da Pronúncia</div>
        <div class="df">Antes de falar, o som tem que estar no corpo</div>
      </div>
      <div class="dbdg">⏱ 30 minutos</div>
    </div>

    <!-- Atividade 1 -->
    <div class="act" id="a1">
      <div class="chk" onclick="toggle(this,'a1')">✓</div>
      <div class="ab">
        <div class="atm">0 – 5 min</div>
        <div class="ati">As 3 Perguntas do Standup — Revisão em Voz Alta</div>
        <div class="ade">Leia cada pergunta em voz alta 2 vezes. Preste atenção na entonação — em inglês americano, a voz SOBE no meio e cai no final de perguntas com "do/did/are". Clique no 🔊 para ouvir antes de repetir.</div>
        <div class="ph"><div class="pt"><div class="pe">What did you do yesterday?</div><div class="pp">O que você fez ontem?</div><div class="pr">/uot did iu du iésterdêi?/</div></div><button class="bsp" onclick="speak('What did you do yesterday?',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">What are you going to do today?</div><div class="pp">O que você vai fazer hoje?</div><div class="pr">/uot âr iu gôing tu du tudêi?/</div></div><button class="bsp" onclick="speak('What are you going to do today?',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">Do you have any blockers?</div><div class="pp">Você tem algum impedimento?</div><div class="pr">/du iu hêv êni blókerz?/</div></div><button class="bsp" onclick="speak('Do you have any blockers?',this)">🔊</button></div>
      </div>
    </div>

    <!-- Atividade 2 -->
    <div class="act" id="a2">
      <div class="chk" onclick="toggle(this,'a2')">✓</div>
      <div class="ab">
        <div class="atm">5 – 15 min</div>
        <div class="ati">Drill: Verbos -ED — Os 3 Sons</div>
        <div class="ade">Este é o erro mais comum dos brasileiros: adicionar uma vogal extra no final — "talked-I", "worked-I". O -ED nunca vira sílaba extra (exceto com /ɪd/). Pratique cada grupo 3x em voz alta.</div>
        <div class="warn">🚫 NUNCA diga: "talked-<strong>I</strong>", "worked-<strong>I</strong>", "analyzed-<strong>I</strong>" — 1 som seco no final, sem vogal extra.</div>
        <div class="eg">
          <div class="eig"><div class="es t">/t/</div><button class="bsp" style="margin:0 auto 8px;display:flex" onclick="speak('talked, worked, analyzed',this)">🔊</button><div class="ew">talked<br>worked<br>analyzed</div></div>
          <div class="eig"><div class="es d">/d/</div><button class="bsp" style="margin:0 auto 8px;display:flex" onclick="speak('reviewed, planned, organized',this)">🔊</button><div class="ew">reviewed<br>planned<br>organized</div></div>
          <div class="eig"><div class="es i">/ɪd/</div><button class="bsp" style="margin:0 auto 8px;display:flex" onclick="speak('attended, completed, participated',this)">🔊</button><div class="ew">attended<br>completed<br>participated</div></div>
        </div>
        <div class="tip">💡 Regra rápida: -ED vira /ɪd/ só depois de T ou D (attended, competed). Nos outros verbos é /t/ ou /d/ — 1 som seco.</div>
      </div>
    </div>

    <!-- Atividade 3 -->
    <div class="act" id="a3">
      <div class="chk" onclick="toggle(this,'a3')">✓</div>
      <div class="ab">
        <div class="atm">15 – 25 min</div>
        <div class="ati">Drill: "WITH" /uíth/ — Língua Entre os Dentes</div>
        <div class="ade">O som "th" não existe em português. Coloque a ponta da língua levemente entre os dentes e sopre o ar. Repita cada frase 3x, exagerando o som "with" propositalmente no início.</div>
        <div class="warn">🚫 NÃO diga: /wis/ ou /wi/ — a língua PRECISA encostar nos dentes.</div>
        <div class="ph"><div class="pt"><div class="pe">I talked with my manager</div><div class="pr">/ai tôkt UÍTH mai mênidjer/</div></div><button class="bsp" onclick="speak('I talked with my manager',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">I met with the global team</div><div class="pr">/ai mét UÍTH da glôbol tim/</div></div><button class="bsp" onclick="speak('I met with the global team',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">I worked with the coordinator</div><div class="pr">/ai uörkt UÍTH da kouôrdineitor/</div></div><button class="bsp" onclick="speak('I worked with the coordinator',this)">🔊</button></div>
        <div class="tip">💡 Dica de percepção: grave seu celular dizendo "with" e ouça de volta. Você vai perceber imediatamente se a língua tocou os dentes.</div>
      </div>
    </div>

    <!-- Áudio D1 -->
    <div class="wa">
      <div class="wati">🎤 Atividade de Áudio — Dia 1</div>
      <div class="wade">Grave um áudio de <strong>2 minutos</strong> simulando o standup do seu dia de trabalho. Use os verbos do Simple Past e foque em pronunciar "with" corretamente. <strong>Não precisa ser perfeito — precisa sair.</strong></div>
      <a class="bwa" href="https://wa.me/5577999155856?text=Karol%20Brainer%20-%20Áudio%20Standup%20Dia%201%20🎤" target="_blank">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.122.554 4.117 1.523 5.847L.057 23.882a.5.5 0 0 0 .613.613l6.035-1.466A11.942 11.942 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.891 0-3.667-.523-5.187-1.435l-.372-.217-3.856.937.956-3.746-.239-.386A9.952 9.952 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        Enviar áudio para a Teacher
      </a>
    </div>

    <!-- Progress bar D1 -->
    <div class="pb">
      <div class="pbo"><div class="pbi" id="pb1"></div></div>
      <div class="pbl" id="pbl1">0/3 atividades</div>
    </div>
  </div>

  <!-- ============================= DIA 2 ============================= -->
  <div class="card">
    <div class="ch y">
      <div class="dn">02</div>
      <div class="di">
        <div class="dt">Dia 2 · Explore</div>
        <div class="dti">Vocabulário em Ação</div>
        <div class="df">Usar os termos certos muda como você é percebida na reunião</div>
      </div>
      <div class="dbdg">⏱ 30 minutos</div>
    </div>

    <!-- Atividade 4 -->
    <div class="act" id="a4">
      <div class="chk" onclick="toggle(this,'a4')">✓</div>
      <div class="ab">
        <div class="atm">0 – 5 min</div>
        <div class="ati">Glossário de Negócios — Pronúncia dos 11 Termos</div>
        <div class="ade">Ouça cada termo e repita 2x em voz alta. Hoje você vai usar pelo menos 2 deles no áudio final.</div>
        <div class="gg">
          <div class="gi"><div><div class="gte">go-live</div><div class="gpr">/gou láiv/</div></div><button class="bsp" onclick="speak('go-live',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">documentation</div><div class="gpr">/dokiumentêishon/</div></div><button class="bsp" onclick="speak('documentation',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">rollout</div><div class="gpr">/rôl-aut/</div></div><button class="bsp" onclick="speak('rollout',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">stakeholder</div><div class="gpr">/stêik-hôlder/</div></div><button class="bsp" onclick="speak('stakeholder',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">deadline</div><div class="gpr">/dédlain/</div></div><button class="bsp" onclick="speak('deadline',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">blocker</div><div class="gpr">/blóker/</div></div><button class="bsp" onclick="speak('blocker',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">global team</div><div class="gpr">/glôbol tim/</div></div><button class="bsp" onclick="speak('global team',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">coordinator</div><div class="gpr">/kouôrdineitor/</div></div><button class="bsp" onclick="speak('coordinator',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">EOD (end of day)</div><div class="gpr">/i-ou-di/</div></div><button class="bsp" onclick="speak('E O D, end of day',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">follow up</div><div class="gpr">/fólou âp/</div></div><button class="bsp" onclick="speak('follow up',this)">🔊</button></div>
          <div class="gi"><div><div class="gte">update</div><div class="gpr">/opdêit/</div></div><button class="bsp" onclick="speak('update',this)">🔊</button></div>
        </div>
      </div>
    </div>

    <!-- Atividade 5 -->
    <div class="act" id="a5">
      <div class="chk" onclick="toggle(this,'a5')">✓</div>
      <div class="ab">
        <div class="atm">5 – 15 min</div>
        <div class="ati">Frases de Gerenciamento — Praticar em Contexto</div>
        <div class="ade">Estas frases são o que separa quem parece confiante de quem trava numa reunião global. Pratique em voz alta imaginando que um colega falou rápido demais e você precisa reagir.</div>
        <div class="mg">
          <div class="mi"><div><div class="men">Could you repeat that, please?</div><div class="mpr">/cud iu ripít dêt, plís?/</div></div><button class="bsp" onclick="speak('Could you repeat that, please?',this)">🔊</button></div>
          <div class="mi"><div><div class="men">Can you speak more slowly?</div><div class="mpr">/kên iu spík môr slôli?/</div></div><button class="bsp" onclick="speak('Can you speak more slowly?',this)">🔊</button></div>
          <div class="mi"><div><div class="men">I didn't understand this part.</div><div class="mpr">/ai didnt ênderstand dis párt/</div></div><button class="bsp" onclick="speak('I did not understand this part.',this)">🔊</button></div>
          <div class="mi"><div><div class="men">Let me check if I understood.</div><div class="mpr">/lét mi tchék if ai ênderstúd/</div></div><button class="bsp" onclick="speak('Let me check if I understood.',this)">🔊</button></div>
        </div>
        <div class="tip">💡 Simulação rápida: peça para um familiar, amigo ou até colega falar uma frase em inglês rapidamente para você praticar usar essas respostas de forma natural.</div>
      </div>
    </div>

    <!-- Atividade 6 -->
    <div class="act" id="a6">
      <div class="chk" onclick="toggle(this,'a6')">✓</div>
      <div class="ab">
        <div class="atm">15 – 25 min</div>
        <div class="ati">Standup Round 1 — Responda as 3 Perguntas com Starters</div>
        <div class="ade">Use os starters abaixo e responda em voz alta como se fosse uma reunião real. Use o contexto real do SEU trabalho — é mais fácil lembrar o que é verdadeiro. Grave no celular e ouça de volta.</div>
        <div class="ph"><div class="pt"><div class="pe">Yesterday, I attended a meeting with...</div><div class="pp">Ontem eu participei de uma reunião com...</div></div><button class="bsp" onclick="speak('Yesterday, I attended a meeting with',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">I'm going to review the report by EOD.</div><div class="pp">Vou revisar o relatório até o fim do dia.</div></div><button class="bsp" onclick="speak('I am going to review the report by end of day.',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">I have a blocker — I'm waiting for...</div><div class="pp">Tenho um impedimento — estou aguardando...</div></div><button class="bsp" onclick="speak('I have a blocker. I am waiting for',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">No blockers today.</div><div class="pp">Sem impedimentos hoje.</div></div><button class="bsp" onclick="speak('No blockers today.',this)">🔊</button></div>
      </div>
    </div>

    <!-- Áudio D2 -->
    <div class="wa">
      <div class="wati">🎤 Atividade de Áudio — Dia 2</div>
      <div class="wade">Grave um standup de <strong>2 minutos</strong> usando <strong>pelo menos 2 termos do glossário</strong> (go-live, deadline, follow up, update...) e <strong>1 frase de gerenciamento</strong>. Contexto real do seu trabalho.</div>
      <a class="bwa" href="https://wa.me/5577999155856?text=Karol%20Brainer%20-%20Áudio%20Standup%20Dia%202%20🎤" target="_blank">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.122.554 4.117 1.523 5.847L.057 23.882a.5.5 0 0 0 .613.613l6.035-1.466A11.942 11.942 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.891 0-3.667-.523-5.187-1.435l-.372-.217-3.856.937.956-3.746-.239-.386A9.952 9.952 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        Enviar áudio para a Teacher
      </a>
    </div>
    <div class="pb">
      <div class="pbo"><div class="pbi" id="pb2"></div></div>
      <div class="pbl" id="pbl2">0/3 atividades</div>
    </div>
  </div>

  <!-- ============================= DIA 3 ============================= -->
  <div class="card">
    <div class="ch r">
      <div class="dn">03</div>
      <div class="di">
        <div class="dt">Dia 3 · Retain + Communicate</div>
        <div class="dti">Simulação Real — Sem Apoio</div>
        <div class="df">Nenhum cartão. Nenhum starter. Exatamente como a reunião verdadeira.</div>
      </div>
      <div class="dbdg">⏱ 30 minutos</div>
    </div>

    <!-- Atividade 7 -->
    <div class="act" id="a7">
      <div class="chk" onclick="toggle(this,'a7')">✓</div>
      <div class="ab">
        <div class="atm">0 – 8 min</div>
        <div class="ati">Aquecimento Rápido — Verbos + Frases Sem Parar</div>
        <div class="ade">Diga em voz alta, de memória, sem olhar para o material. O objetivo é ativar o vocabulário antes da simulação.</div>
        <div class="ph"><div class="pt"><div class="pe">Simple Past (7 verbos): attended, reviewed, analyzed, completed, worked on, talked with, had a meeting</div></div><button class="bsp" onclick="speak('attended, reviewed, analyzed, completed, worked on, talked with, had a meeting',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">Futuro (4 opções): I am going to, I will, I am working on, I am planning to</div></div><button class="bsp" onclick="speak("I'm going to, I will, I'm working on, I'm planning to",this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">Gerenciamento (4 frases): Could you repeat that? · Can you speak more slowly? · I didn't understand this part. · Let me check if I understood.</div></div><button class="bsp" onclick="speak('Could you repeat that? Can you speak more slowly? I did not understand this part. Let me check if I understood.',this)">🔊</button></div>
      </div>
    </div>

    <!-- Atividade 8 -->
    <div class="act" id="a8">
      <div class="chk" onclick="toggle(this,'a8')">✓</div>
      <div class="ab">
        <div class="atm">8 – 20 min</div>
        <div class="ati">Round 2 — Pressão Real, Sem Apoio</div>
        <div class="ade">Feche o material. Responda as 3 perguntas como se fosse uma reunião real com equipe global. Grave no celular enquanto faz isso. Depois ouça de volta e faça a revisão crítica na próxima atividade.</div>
        <div class="ph"><div class="pt"><div class="pe">What did you do yesterday?</div><div class="pp">Responda com 2-3 verbos no Simple Past + contexto real</div></div><button class="bsp" onclick="speak('What did you do yesterday?',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">What are you going to do today?</div><div class="pp">Use I'm going to / I will / I'm working on</div></div><button class="bsp" onclick="speak('What are you going to do today?',this)">🔊</button></div>
        <div class="ph"><div class="pt"><div class="pe">Do you have any blockers?</div><div class="pp">Seja honesta — blocker real ou "No blockers today"</div></div><button class="bsp" onclick="speak('Do you have any blockers?',this)">🔊</button></div>
        <div class="warn">🎯 Meta do Round 2: usar pelo menos 1 termo do glossário + 1 frase de gerenciamento naturalmente. Não precisa forçar — mas se aparecer a chance, use.</div>
      </div>
    </div>

    <!-- Atividade 9 -->
    <div class="act" id="a9">
      <div class="chk" onclick="toggle(this,'a9')">✓</div>
      <div class="ab">
        <div class="atm">20 – 25 min</div>
        <div class="ati">Auto-feedback — Revisão Crítica do Áudio</div>
        <div class="ade">Ouça o áudio que você gravou no Round 2 e marque cada item abaixo. Se algum não estiver OK, pratique só aquela parte mais 3 vezes antes de gravar o áudio final.</div>
        <div class="cl">
          <div class="ci" onclick="toggleCheck(this)"><div class="dot"></div> Usei "with" corretamente — língua entre os dentes, não /wis/</div>
          <div class="ci" onclick="toggleCheck(this)"><div class="dot"></div> Verbos -ED ficaram limpos — sem vogal extra no final</div>
          <div class="ci" onclick="toggleCheck(this)"><div class="dot"></div> Respondi as 3 perguntas sem parar no meio por mais de 3 segundos</div>
          <div class="ci" onclick="toggleCheck(this)"><div class="dot"></div> Usei pelo menos 1 termo do glossário (deadline, go-live, update...)</div>
          <div class="ci" onclick="toggleCheck(this)"><div class="dot"></div> Soei segura — tom de voz estável, não apressada</div>
        </div>
      </div>
    </div>

    <!-- Áudio D3 FINAL -->
    <div class="wa">
      <div class="wati">🎤 Áudio Final — Este é o áudio da semana</div>
      <div class="wade">Grave o standup completo, Round 2 style — <strong>2 minutos, sem consultar o material</strong>. Este é o áudio que você envia para a Teacher Karoline como tarefa da semana. <strong>Grave, ouça uma vez, e envie. Não regrave mais de 2x.</strong></div>
      <a class="bwa" href="https://wa.me/5577999155856?text=Karol%20Brainer%20-%20Áudio%20Final%20da%20Semana%20-%20Daily%20Standup%20🎤✅" target="_blank">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.122.554 4.117 1.523 5.847L.057 23.882a.5.5 0 0 0 .613.613l6.035-1.466A11.942 11.942 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.891 0-3.667-.523-5.187-1.435l-.372-.217-3.856.937.956-3.746-.239-.386A9.952 9.952 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        Enviar áudio final para a Teacher
      </a>
    </div>
    <div class="pb">
      <div class="pbo"><div class="pbi" id="pb3"></div></div>
      <div class="pbl" id="pbl3">0/3 atividades</div>
    </div>
  </div>

</div>

<!-- FOOTER -->
<div class="ftr">
  <div class="fb">Teacher</div>
  <div class="fn">Karoline Oliveira</div>
  <div class="fl"></div>
  <div class="fh">@teacherkarolineoliveira · Método BERC · Business English</div>
</div>

<script>
const days = {
  d1: ['a1','a2','a3'],
  d2: ['a4','a5','a6'],
  d3: ['a7','a8','a9']
};

function toggle(el, id) {
  el.classList.toggle('on');
  const act = document.getElementById(id);
  act.classList.toggle('done', el.classList.contains('on'));
  updateProgress();
}

function toggleCheck(el) {
  el.classList.toggle('ok');
}

function updateProgress() {
  let total = 9, done = 0;
  for (let d in days) {
    let dc = 0;
    days[d].forEach(id => {
      const chk = document.querySelector('#'+id+' .chk');
      if (chk && chk.classList.contains('on')) { done++; dc++; }
    });
    const pct = Math.round(dc/3*100);
    const pb = document.getElementById('pb'+d.slice(1));
    const pbl = document.getElementById('pbl'+d.slice(1));
    if (pb) pb.style.width = pct+'%';
    if (pbl) pbl.textContent = dc+'/3 atividades';
    const pd = document.getElementById('pd'+d.slice(1));
    if (pd) {
      pd.classList.remove('a');
      if (dc > 0) pd.classList.add('a');
    }
  }
  const pct = Math.round(done/total*100);
  document.getElementById('prog-pct').textContent = pct+'%';
}

let currentUtterance = null;
function speak(text, btn) {
  if (window.speechSynthesis.speaking) {
    window.speechSynthesis.cancel();
    document.querySelectorAll('.bsp.pl').forEach(b => b.classList.remove('pl'));
    if (currentUtterance && currentUtterance._btn === btn) return;
  }
  const u = new SpeechSynthesisUtterance(text);
  u.lang = 'en-US';
  u.rate = 0.82;
  u.pitch = 1;
  u._btn = btn;
  currentUtterance = u;
  btn.classList.add('pl');
  u.onend = () => { btn.classList.remove('pl'); currentUtterance = null; };
  u.onerror = () => { btn.classList.remove('pl'); currentUtterance = null; };
  window.speechSynthesis.speak(u);
}
</script>
</body>
</html>
Welcome to the planoKarol wiki!
