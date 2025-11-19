<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Agência do Design — Planos</title>
<meta name="description" content="Agência do Design — camisetas, cartazes e artes premium.">

<style>
/* Use sua fonte BUSTER (local) */
@font-face {
  font-family: 'BusterVintage';
  src: url('/mnt/data/BUSTER.otf') format('opentype');
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

:root{
  --bg:#020305;
  --accent:#4fb3ff;
  --accent-2:#0b3b6f;
  --muted:rgba(223,234,255,0.92);
  --card:#071223;
  --glass: rgba(255,255,255,0.03);
}

*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%}
body{
  background:var(--bg);
  color:var(--muted);
  font-family:'BusterVintage', system-ui, -apple-system, 'Segoe UI', Roboto, Arial;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  line-height:1.25;
}

/* NAV */
.header{
  position:fixed;left:0;right:0;top:0;z-index:120;
  display:flex;align-items:center;justify-content:space-between;
  padding:18px 6%;backdrop-filter: blur(6px);
  background: linear-gradient(180deg, rgba(2,3,5,0.7), rgba(2,3,5,0.25));
  border-bottom:1px solid rgba(79,179,255,0.04);
}
.brand { display:flex; gap:14px; align-items:center; }
.logo{
  width:72px; height:72px; border-radius:14px;
  background:linear-gradient(135deg,var(--accent),#86e0ff);
  display:flex;align-items:center;justify-content:center;color:#00131a;font-weight:900;font-size:28px;
  box-shadow:0 10px 40px rgba(79,179,255,0.08);
}
.brand h1{font-size:20px;color:var(--accent);letter-spacing:1px;margin:0}
.navlinks{display:flex;gap:18px;align-items:center}
.navlinks a{color:var(--muted);text-decoration:none;font-weight:800;padding:8px 12px;border-radius:8px}
.navlinks a.cta{background:linear-gradient(90deg,var(--accent),#9fe6ff);color:#00131a;box-shadow:0 8px 36px rgba(79,179,255,0.10)}

/* HERO */
.hero{
  min-height:84vh;padding:140px 6% 60px 6%;display:flex;gap:40px;align-items:center;
}
.hero-left{flex:1;max-width:920px}
.eyebrow{display:inline-block;padding:8px 14px;border-radius:999px;background:rgba(79,179,255,0.06);color:var(--accent);font-weight:900;margin-bottom:18px;font-size:16px}
.hero h2{font-size:64px;line-height:0.98;margin:6px 0;color:var(--accent);text-shadow:0 10px 30px rgba(79,179,255,0.06)}
.hero p{font-size:20px;color:var(--muted);max-width:760px;margin-top:12px}
.actions{display:flex;gap:14px;margin-top:22px}
.btn{padding:16px 22px;border-radius:12px;border:none;cursor:pointer;font-weight:900;font-size:18px}
.btn.primary{background:linear-gradient(90deg,var(--accent),#9fe6ff);color:#00131a;box-shadow:0 18px 60px rgba(79,179,255,0.12)}
.btn.ghost{background:transparent;border:2px solid rgba(255,255,255,0.04);color:var(--muted)}

/* SECTION LAYOUT */
.section{padding:90px 6%}
.section .wrap{max-width:1200px;margin:0 auto}

/* PLANS (4) */
.plans{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:26px;margin-top:28px}
.plan{
  background:linear-gradient(180deg,var(--card), rgba(255,255,255,0.01));
  padding:28px;border-radius:16px;border:1px solid var(--glass);
  box-shadow:0 30px 60px rgba(0,0,0,0.6);text-align:center;
}
.plan h3{font-size:22px;color:var(--accent);margin-bottom:8px}
.plan .price{font-size:44px;font-weight:900;color:#fff;margin:10px 0}
.plan ul{list-style:none;padding:0;margin:14px 0;color:var(--muted);font-size:16px}
.plan li{margin-bottom:10px}
.plan button{padding:14px 18px;border-radius:12px;border:none;background:var(--accent);color:#00131a;font-weight:900;cursor:pointer;font-size:16px;box-shadow:0 14px 40px rgba(79,179,255,0.12)}
.plan button:hover{transform:translateY(-4px)}

/* BENEFITS / HOW */
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:22px;border-radius:12px;border:1px solid var(--glass);color:var(--muted)}
.card h4{color:var(--accent);margin-bottom:10px}

/* FORM */
.form-wrap{max-width:900px;margin:30px auto;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:28px;border-radius:14px;border:1px solid var(--glass)}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.form-grid input,.form-grid textarea{padding:14px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);background:transparent;color:var(--muted);font-size:16px}
textarea{grid-column:span 2;min-height:160px}
.form-actions{display:flex;justify-content:flex-end;gap:12px;margin-top:12px}

/* FOOTER */
.footer{padding:40px 6%;text-align:center;color:rgba(223,234,255,0.6);margin-top:40px}

/* RESPONSIVE */
@media (max-width:980px){
  .hero{padding:120px 6% 60px;flex-direction:column}
  .hero h2{font-size:36px}
  .grid-2{grid-template-columns:1fr}
  .form-grid{grid-template-columns:1fr}
  textarea{grid-column:span 1}
}
</style>
</head>
<body>

<header class="header">
  <div class="brand">
    <div class="logo">AD</div>
    <div>
      <h1>Agência do Design</h1>
      <div style="font-size:12px;color:var(--muted)">Camisetas • Cartazes • Arte</div>
    </div>
  </div>

  <nav class="navlinks">
    <a href="#benefits">Benefícios</a>
    <a href="#how">Como funciona</a>
    <a href="#planos">Planos</a>
    <a href="#contato">Contato</a>
    <a class="cta" href="https://instagram.com/agencia_dodesign" target="_blank">Instagram</a>
  </nav>
</header>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="eyebrow">Design Premium</div>
    <h2>Quatro planos claros<br/>para sua arte profissional</h2>
    <p>Escolha o plano que combina com você — client idea ou criação da nossa equipe. Tudo pronto para estampar e com atendimento via WhatsApp.</p>

    <div class="actions">
      <button class="btn primary" onclick="openWhatsappIntro()">Quero contratar</button>
      <button class="btn ghost" onclick="document.querySelector('#planos').scrollIntoView({behavior:'smooth'})">Ver planos</button>
    </div>
  </div>

  <div class="hero-right" aria-hidden="true">
    <div class="mockup">
      <div class="placeholder">Mockup / imagem aqui</div>
    </div>
  </div>
</section>

<!-- BENEFÍCIOS -->
<section id="benefits" class="section">
  <div class="wrap">
    <h2 class="section-title">Benefícios</h2>
    <div class="grid-2" style="margin-top:18px">
      <div class="card">
        <h4>Arte pronta para estampar</h4>
        <p>Receba arquivos em PNG, PDF e AI, otimizados para impressão e estamparia.</p>
      </div>
      <div class="card">
        <h4>Atendimento via WhatsApp</h4>
        <p>Respostas rápidas, revisões e alinhamento de detalhes direto no chat.</p>
      </div>
    </div>
  </div>
</section>

<!-- COMO FUNCIONA -->
<section id="how" class="section">
  <div class="wrap">
    <h2 class="section-title">Como funciona</h2>
    <div class="grid-2" style="margin-top:18px">
      <div class="card">
        <h4>1. Briefing</h4>
        <p>Você envia a ideia, público e referências.</p>
      </div>
      <div class="card">
        <h4>2. Entrega</h4>
        <p>Receba arte final com revisões conforme o plano escolhido.</p>
      </div>
    </div>
  </div>
</section>

<!-- PLANOS (4) -->
<section id="planos" class="section">
  <div class="wrap">
    <h2 class="section-title">Planos</h2>

    <div class="plans">
      <!-- 1 -->
      <div class="plan">
        <h3>Camiseta — Ideia do Comprador</h3>
        <div class="price">R$ 29,00</div>
        <ul>
          <li>Você envia a ideia</li>
          <li>Arte pronta para estampar</li>
          <li>1 revisão rápida</li>
        </ul>
        <button onclick="choosePlan('Camiseta - Ideia do Comprador - R$29,00')">Escolher plano</button>
      </div>

      <!-- 2 -->
      <div class="plan">
        <h3>Camiseta — Ideia do Vendedor</h3>
        <div class="price">R$ 39,00</div>
        <ul>
          <li>Nossa equipe cria a ideia</li>
          <li>Arquivo final em alta</li>
          <li>2 revisões</li>
        </ul>
        <button onclick="choosePlan('Camiseta - Ideia do Vendedor - R$39,00')">Escolher plano</button>
      </div>

      <!-- 3 -->
      <div class="plan">
        <h3>Cartaz — Ideia do Comprador</h3>
        <div class="price">R$ 19,99</div>
        <ul>
          <li>Você envia o tema</li>
          <li>Arquivo pronto para impressão</li>
          <li>Entrega rápida</li>
        </ul>
        <button onclick="choosePlan('Cartaz - Ideia do Comprador - R$19,99')">Escolher plano</button>
      </div>

      <!-- 4 -->
      <div class="plan">
        <h3>Cartaz — Ideia do Vendedor</h3>
        <div class="price">R$ 29,99</div>
        <ul>
          <li>Design profissional completo</li>
          <li>Mockup incluso</li>
          <li>Entrega com qualidade</li>
        </ul>
        <button onclick="choosePlan('Cartaz - Ideia do Vendedor - R$29,99')">Escolher plano</button>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section id="faq" class="section">
  <div class="wrap">
    <h2 class="section-title">Perguntas frequentes</h2>
    <div style="margin-top:18px">
      <div class="card" style="margin-bottom:12px"><h4>Prazo de entrega</h4><p>Normalmente 24–72 horas dependendo do plano.</p></div>
      <div class="card" style="margin-bottom:12px"><h4>Revisões</h4><p>Quantidade de revisões depende do plano escolhido.</p></div>
    </div>
  </div>
</section>

<!-- ORÇAMENTO / CONTATO -->
<section id="contato" class="section">
  <div class="wrap">
    <h2 class="section-title">Solicitar Orçamento</h2>
    <div class="form-wrap">
      <form id="orcamentoForm" class="form-grid" onsubmit="handleOrcamento(event)">
        <input id="nome" type="text" placeholder="Nome completo" required>
        <input id="dtnasc" type="date" required>
        <textarea id="ideia" placeholder="Descreva a ideia, evento, cores, quantidade..." required></textarea>
        <div class="form-actions" style="grid-column:span 2">
          <button type="button" class="btn ghost" onclick="clearForm()">Limpar</button>
          <button type="submit" class="btn primary">Enviar no WhatsApp</button>
        </div>
      </form>
    </div>
  </div>
</section>

<footer class="footer">
  © 2025 Agência do Design • WhatsApp: (61) 99956-6182 • Instagram: @agencia_dodesign
</footer>

<script>
const WA = '5561999566182';

function openWhatsappIntro(){
  const msg = 'Olá! Quero fazer um pedido. Preciso de informações sobre camisetas e cartazes.';
  window.open(`https://wa.me/${WA}?text=${encodeURIComponent(msg)}`, '_blank');
}

function choosePlan(planName){
  const msg = `Olá! Tenho interesse no plano: ${planName}`;
  window.open(`https://wa.me/${WA}?text=${encodeURIComponent(msg)}`, '_blank');
}

function handleOrcamento(e){
  e.preventDefault();
  const nome = document.getElementById('nome').value.trim();
  const dtnasc = document.getElementById('dtnasc').value;
  const ideia = document.getElementById('ideia').value.trim();
  if(!nome || !dtnasc || !ideia){ alert('Por favor, preencha todos os campos.'); return; }
  const mensagem = `Olá! Quero um orçamento personalizado.%0A%0ANome: ${nome}%0AData de nascimento: ${dtnasc}%0AIdeia: ${ideia}`;
  window.open(`https://wa.me/${WA}?text=${mensagem}`, '_blank');
}

function clearForm(){
  document.getElementById('orcamentoForm').reset();
}
</script>
</body>
</html>
