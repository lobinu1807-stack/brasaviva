[index.html](https://github.com/user-attachments/files/28533953/index.html)
<!doctype html>
<html lang="pt-BR">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Emissora Brasa Viva &amp; Desperta.BrasaViva</title>
  <script src="/_sdk/element_sdk.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&amp;family=Open+Sans:wght@300;400;600;700&amp;display=swap" rel="stylesheet">
  <style>
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{background:#050505;color:#fff;font-family:'Open Sans',sans-serif;overflow-x:hidden;padding-top:81px;image-rendering:crisp-edges;}
img{content-visibility:auto;}

:root{
--cor-preto:#0c0f12;
--cor-preto-card:#14191f;
--cor-azul-escuro:#102a43;
--cor-azul-brilhante:#0052cc;
--cor-dourado:#d4af37;
--cor-dourado-gradiente:linear-gradient(135deg,#e5c05b,#b89123);
--cor-branco:#ffffff;
--cor-cinza-texto:#b0bec5;
--preto:#050505;
--douradoClaro:#f4c95d;
--marrom:#2a1a0f;
}

/* PLAYER FIXO */
.player-topo{position:fixed;top:0;left:0;width:100%;height:31px;z-index:10000;background:#000;box-shadow:0 2px 10px rgba(0,0,0,0.5);}

/* MENU FIXO */
.menu-fixo{position:fixed;top:31px;left:0;width:100%;height:50px;z-index:9999;background:rgba(0,0,0,0.95);backdrop-filter:blur(10px);border-bottom:1px solid rgba(212,175,55,0.25);display:flex;align-items:center;justify-content:center;gap:10px;padding:0 20px;}
.menu-fixo a{color:#fff;text-decoration:none;font-weight:600;padding:8px 20px;border-radius:6px;transition:.3s;font-size:0.9rem;text-transform:uppercase;letter-spacing:1px;}
.menu-fixo a:hover,.menu-fixo a.active{color:#000;background:linear-gradient(to bottom,#f1cb66,#b88920);}
.menu-fixo .logo-mini{display:flex;align-items:center;gap:8px;margin-right:auto;}
.menu-fixo .logo-mini img{width:32px;height:32px;border-radius:4px;}
.menu-fixo .logo-mini span{font-family:'Cinzel',serif;font-size:1rem;color:var(--cor-dourado);}

/* PÁGINAS */
.pagina{display:none;}
.pagina.ativa{display:block;}

/* ============ RÁDIO ============ */
.hero-section{background:linear-gradient(rgba(12,15,18,0.85),rgba(12,15,18,0.95)),url('https://images.unsplash.com/photo-1504280390367-361c6d9f38f4?auto=format&fit=crop&q=80&w=1200') no-repeat center/cover;padding:4rem 2rem;border-bottom:2px solid rgba(212,175,55,0.3);}
.hero-container-radio{max-width:1100px;margin:0 auto;display:flex;align-items:center;gap:4rem;}
.hero-logo-radio{flex-shrink:0;display:flex;justify-content:center;}
.logo-img{width:320px;height:320px;object-fit:cover;border-radius:8px;border:2px solid var(--cor-dourado);box-shadow:0 10px 30px rgba(0,0,0,0.7);content-visibility:auto;}
.hero-conteudo{flex-grow:1;}
.hero-conteudo h1{font-size:3rem;color:#fff;text-transform:uppercase;letter-spacing:2px;margin-bottom:0.2rem;}
.hero-bordao{color:var(--cor-dourado);font-size:1.1rem;font-weight:600;text-transform:uppercase;letter-spacing:1px;margin-bottom:2rem;}
.historia-texto{color:var(--cor-cinza-texto);font-size:1.05rem;line-height:1.7;}
.historia-texto p{margin-bottom:1.2rem;}
.secao-missao{margin-top:1.5rem;padding-top:1.5rem;border-top:1px solid rgba(255,255,255,0.1);}
.secao-missao h3{color:#fff;font-size:1.2rem;margin-bottom:0.5rem;text-transform:uppercase;letter-spacing:1px;}
.btn-conhecer{display:inline-block;background:var(--cor-dourado-gradiente);color:var(--cor-preto);font-weight:bold;text-transform:uppercase;padding:0.8rem 2rem;border-radius:6px;text-decoration:none;letter-spacing:1px;margin-top:1rem;box-shadow:0 4px 15px rgba(212,175,55,0.3);transition:transform 0.2s,box-shadow 0.2s;}
.btn-conhecer:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(212,175,55,0.5);}
.container-radio{max-width:1100px;margin:3rem auto;padding:0 2rem;}
.programacao-box{background-color:var(--cor-preto-card);border:1px solid rgba(212,175,55,0.2);border-radius:12px;padding:2.5rem;margin-bottom:4rem;box-shadow:0 10px 30px rgba(0,0,0,0.5);}
.programacao-box h2{color:var(--cor-dourado);text-align:center;margin-bottom:2.5rem;font-size:2rem;text-transform:uppercase;letter-spacing:1px;border-bottom:1px solid rgba(212,175,55,0.2);padding-bottom:0.8rem;}
.cronograma{display:grid;grid-template-columns:repeat(2,1fr);gap:1.5rem;}
.programa-item{display:flex;align-items:center;gap:1.2rem;padding:1.2rem;border-radius:8px;background-color:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.05);transition:transform 0.2s,box-shadow 0.2s;}
.programa-item:nth-child(odd){background-color:rgba(0,82,204,0.08);border-left:4px solid var(--cor-azul-brilhante);}
.programa-item:nth-child(even){background-color:rgba(212,175,55,0.04);border-left:4px solid var(--cor-dourado);}
.programa-item:hover{transform:translateY(-2px);box-shadow:0 6px 15px rgba(0,0,0,0.4);}
.locutor-foto{width:65px;height:65px;border-radius:50%;border:2px solid var(--cor-dourado);overflow:hidden;flex-shrink:0;background-color:var(--cor-preto);}
.locutor-foto img{width:100%;height:100%;object-fit:cover;content-visibility:auto;}
.programa-info .horario{display:inline-block;background-color:var(--cor-dourado);color:var(--cor-preto);font-weight:bold;padding:2px 8px;border-radius:4px;font-size:0.8rem;margin-bottom:0.4rem;text-transform:uppercase;}
.programa-info h3{font-size:1.1rem;color:#fff;line-height:1.4;margin-bottom:0.2rem;}
.programa-info p{font-size:0.95rem;color:var(--cor-cinza-texto);}
.apps-section{text-align:center;margin-bottom:4rem;}
.apps-section h2{color:#fff;margin-bottom:2rem;font-size:1.8rem;text-transform:uppercase;letter-spacing:1px;}
.apps-botoes{display:flex;justify-content:center;gap:2rem;flex-wrap:wrap;margin-bottom:4rem;}
.btn-app{display:flex;flex-direction:column;align-items:flex-start;background-color:var(--cor-preto-card);border:1px solid rgba(212,175,55,0.4);color:#fff;padding:1rem 2rem;border-radius:8px;text-decoration:none;min-width:250px;transition:transform 0.2s,background-color 0.2s,border-color 0.2s;}
.btn-app span{font-size:0.75rem;text-transform:uppercase;color:var(--cor-dourado);margin-bottom:0.2rem;}
.btn-app strong{font-size:1.15rem;}
.btn-app:hover{transform:translateY(-3px);background-color:rgba(0,82,204,0.15);border-color:var(--cor-azul-brilhante);}
.carrossel-container{position:relative;max-width:850px;margin:0 auto;padding:0 45px;overflow:hidden;}
.carrossel-wrapper{overflow:hidden;width:100%;border-radius:8px;border:1px solid rgba(212,175,55,0.3);background-color:var(--cor-preto-card);}
.carrossel-trilho{display:flex;transition:transform 0.4s cubic-bezier(0.25,1,0.5,1);width:100%;}
.carrossel-slide{min-width:100%;aspect-ratio:16/9;position:relative;background:#000;display:flex;align-items:center;justify-content:center;}
.video-thumb-wrapper{position:absolute;top:0;left:0;width:100%;height:100%;cursor:pointer;z-index:2;display:flex;align-items:center;justify-content:center;}
.video-thumb-img{width:100%;height:100%;object-fit:cover;content-visibility:auto;}
.play-custom-btn{position:absolute;width:65px;height:65px;background:rgba(16,42,67,0.9);border:2px solid var(--cor-dourado);border-radius:50%;display:flex;align-items:center;justify-content:center;transition:transform 0.2s,background-color 0.2s;box-shadow:0 4px 15px rgba(0,0,0,0.5);}
.play-custom-btn::before{content:"";display:block;width:0;height:0;border-style:solid;border-width:10px 0 10px 18px;border-color:transparent transparent transparent var(--cor-dourado);margin-left:4px;}
.video-thumb-wrapper:hover .play-custom-btn{transform:scale(1.1);background:var(--cor-azul-brilhante);border-color:#fff;}
.video-thumb-wrapper:hover .play-custom-btn::before{border-color:transparent transparent transparent #fff;}
.carrossel-slide iframe{width:100%;height:100%;border:none;z-index:1;}
.carrossel-btn{position:absolute;top:50%;transform:translateY(-50%);width:40px;height:40px;background-color:var(--cor-azul-escuro);border:1px solid var(--cor-dourado);color:var(--cor-dourado);border-radius:50%;cursor:pointer;z-index:10;display:flex;align-items:center;justify-content:center;font-weight:bold;font-size:1.2rem;transition:background-color 0.2s,color 0.2s;box-shadow:0 4px 8px rgba(0,0,0,0.5);}
.carrossel-btn:hover{background-color:var(--cor-dourado);color:var(--cor-preto);}
.carrossel-btn.btn-esq{left:0;}
.carrossel-btn.btn-dir{right:0;}

/* ============ TEOLOGIA ============ */
.hero-teologia{min-height:90vh;display:flex;align-items:center;padding:100px 8% 80px;background:linear-gradient(rgba(0,0,0,.82),rgba(0,0,0,.92)),url('https://images.unsplash.com/photo-1504052434569-70ad5836ab65');background-size:cover;background-position:center;}
.hero-teo-container{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;width:100%;}
.hero-teo-logo{text-align:center;}
.hero-teo-logo img{width:100%;max-width:420px;animation:flutuar 4s ease-in-out infinite;filter:drop-shadow(0px 0px 25px rgba(0,0,0,.8));content-visibility:auto;}
.hero-teo-texto h2{color:var(--cor-dourado);letter-spacing:7px;margin-bottom:10px;font-family:'Cinzel',serif;}
.hero-teo-texto h1{font-size:5rem;line-height:.95;margin-bottom:20px;font-family:'Cinzel',serif;}
.hero-teo-texto h3{color:var(--cor-dourado);letter-spacing:5px;margin-bottom:30px;font-weight:400;font-family:'Cinzel',serif;}
.hero-teo-texto p{color:#ddd;line-height:1.9;margin-bottom:35px;}
.btn-teo{display:inline-block;background:linear-gradient(to bottom,#f1cb66,#b88920);color:#000;text-decoration:none;font-weight:bold;padding:15px 34px;border-radius:6px;transition:.3s;}
.btn-teo:hover{transform:translateY(-4px);box-shadow:0 0 25px rgba(212,175,55,.35);}
.titulo-teo{text-align:center;font-size:3rem;color:var(--cor-dourado);margin-bottom:70px;font-family:'Cinzel',serif;}
.cursos-section{padding:110px 8%;background:linear-gradient(rgba(0,0,0,.90),rgba(0,0,0,.95)),url('https://images.unsplash.com/photo-1512820790803-83ca734da794');background-size:cover;background-position:center;background-attachment:fixed;}
.grid-cursos{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:35px;}
.card-teo{background:rgba(10,10,10,.92);border:1px solid rgba(212,175,55,.20);border-radius:10px;overflow:hidden;transition:.4s;}
.card-teo:hover{transform:translateY(-10px);border-color:var(--cor-dourado);box-shadow:0 0 25px rgba(212,175,55,.18);}
.card-teo img{width:100%;height:220px;object-fit:fill;content-visibility:auto;will-change:transform;}
.card-teo-content{padding:30px;}
.card-teo h3{color:var(--cor-dourado);margin-bottom:18px;font-size:1.5rem;font-family:'Cinzel',serif;}
.card-teo p{color:#ddd;line-height:1.8;margin-bottom:25px;}
.card-destaque{box-shadow:0 0 10px #f4c95d;background:rgba(25,39,100,0.92)!important;grid-column:1/-1;}
.card-destaque img{height:auto!important;}
.sobre-section{padding:100px 8%;background:linear-gradient(rgba(20,10,0,.92),rgba(10,10,10,.96)),url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee');background-size:cover;background-position:center;}
.biblioteca-section{padding:120px 8%;background:linear-gradient(rgba(0,0,0,.82),rgba(0,0,0,.90)),url('https://images.unsplash.com/photo-1524995997946-a1c2e315a42f');background-size:cover;background-position:center;}
#carouselBanner{position:relative;width:100%;max-width:900px;height:300px;margin:auto;overflow:hidden;background:#111;border-radius:12px;}
#carouselBanner .slide-bib{position:absolute;width:100%;height:100%;display:none;align-items:center;justify-content:center;}
#carouselBanner .slide-bib.ativo{display:flex;}
#carouselBanner .slide-bib a{width:100%;height:100%;display:flex;justify-content:center;align-items:center;}
#carouselBanner .slide-bib img{max-width:100%;max-height:100%;object-fit:contain;}
.carousel-btn-bib{position:absolute;top:50%;transform:translateY(-50%);background:rgba(0,0,0,0.5);color:#fff;border:none;font-size:28px;width:45px;height:45px;border-radius:50%;cursor:pointer;z-index:10;}
.carousel-btn-bib.esq{left:10px;}
.carousel-btn-bib.dir{right:10px;}

/* MODAL */
.modal-curso{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.90);z-index:99999;justify-content:center;align-items:center;padding:20px;}
.modal-curso-content{padding:40px;width:100%;max-width:1000px;background:#111;border:1px solid rgba(212,175,55,.30);border-radius:12px;overflow-y:auto;max-height:90%;}
.modal-curso-topo{display:flex;justify-content:space-between;align-items:center;padding-bottom:20px;border-bottom:1px solid rgba(212,175,55,.20);}
.modal-curso-topo h2{color:var(--cor-dourado);font-family:'Cinzel',serif;}
.fechar-modal{cursor:pointer;font-size:2rem;color:#fff;}
.video-container-modal{position:relative;width:100%;padding-top:56.25%;margin-top:20px;}
.video-container-modal iframe{position:absolute;top:0;left:0;width:100%;height:100%;border:none;}
.modal-curso-info{padding-top:20px;}
.modal-curso-info p{color:#ddd;line-height:1.8;margin-bottom:25px;}

/* WHATSAPP */
.whatsapp-fixo{position:fixed;bottom:25px;right:25px;width:60px;height:60px;background-color:#25d366;border-radius:50%;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 15px rgba(0,0,0,0.5);z-index:9999;transition:transform 0.2s;text-decoration:none;}
.whatsapp-fixo:hover{transform:scale(1.1);}
.whatsapp-icone{width:35px;height:35px;}

/* FOOTER */
.footer-geral{text-align:center;padding:2.5rem;background:#06080a;font-size:0.9rem;color:rgba(255,255,255,0.4);border-top:1px solid rgba(212,175,55,0.1);}

@keyframes flutuar{0%{transform:translateY(0)}50%{transform:translateY(-12px)}100%{transform:translateY(0)}}

@media(max-width:1024px){
.hero-section{padding:3rem 1.5rem;}
.hero-container-radio{gap:2.5rem;}
.logo-img{width:280px;height:280px;}
.hero-conteudo h1{font-size:2.5rem;}
.cursos-section{padding:80px 4%;}
}

@media(max-width:900px){
.hero-container-radio{flex-direction:column;gap:2rem;text-align:center;}
.logo-img{width:240px;height:240px;}
.hero-conteudo h1{font-size:2.2rem;}
.cronograma{grid-template-columns:1fr;}
.carrossel-container{padding:0 20px;}
.carrossel-btn{width:35px;height:35px;font-size:1rem;}
.hero-teo-container{grid-template-columns:1fr;text-align:center;}
.hero-teo-texto h1{font-size:3.2rem;}
.menu-fixo{flex-wrap:wrap;height:auto;padding:8px 10px;gap:5px;}
.menu-fixo .logo-mini{margin-right:0;width:100%;justify-content:center;}
}

@media(max-width:768px){
.hero-section{padding:2.5rem 1rem;}
.logo-img{width:200px;height:200px;}
.hero-conteudo h1{font-size:1.8rem;}
.programacao-box{padding:1.5rem;}
.apps-botoes{gap:1.5rem;}
.hero-teologia{padding:80px 4% 60px;}
.titulo-teo{font-size:2.2rem;}
.grid-cursos{grid-template-columns:repeat(auto-fit,minmax(280px,1fr));}
#carouselBanner{height:250px;}
}

@media(max-width:600px){
body{padding-top:85px;}
.menu-fixo{top:31px;}
.menu-fixo a{font-size:0.75rem;padding:5px 12px;}
.hero-section{padding:2rem 1rem;}
.logo-img{width:180px;height:180px;}
.hero-conteudo h1{font-size:1.6rem;}
.historia-texto{font-size:0.95rem;}
.container-radio{padding:0 1rem;}
.programacao-box{padding:1.2rem 1rem;}
.programacao-box h2{font-size:1.4rem;}
.programa-item{padding:0.9rem;gap:0.9rem;}
.locutor-foto{width:50px;height:50px;}
.apps-section h2{font-size:1.4rem;}
.apps-botoes{flex-direction:column;align-items:center;gap:1rem;margin-bottom:2.5rem;}
.btn-app{width:100%;max-width:300px;}
.hero-teo-logo img{max-width:280px;}
.hero-teo-texto h1{font-size:2rem;}
.titulo-teo{font-size:1.8rem;}
.grid-cursos{grid-template-columns:1fr;gap:15px;}
.card-teo img{height:150px;}
.card-teo-content{padding:15px;}
#carouselBanner{height:200px;}
.modal-curso-content{padding:20px;}
}

@media(max-width:480px){
.hero-section{padding:1.5rem 0.8rem;}
.logo-img{width:150px;height:150px;}
.hero-conteudo h1{font-size:1.4rem;}
.historia-texto{font-size:0.9rem;}
.programacao-box h2{font-size:1.2rem;}
.programa-item{padding:0.8rem;}
.locutor-foto{width:45px;height:45px;}
.btn-app{max-width:100%;}
.hero-teo-texto h1{font-size:1.8rem;}
.titulo-teo{font-size:1.5rem;}
.card-teo img{height:130px;}
#carouselBanner{height:170px;}
}
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com/3.4.17" type="text/javascript"></script>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="/_sdk/telemetry_sdk.js"></script>
 <script src="/_sdk/telemetry_sdk.js"></script></head>
 <body><!-- PLAYER FIXO -->
  <div class="player-topo"><iframe src="https://player.conectastm.com/player-barra/9876/000000" frameborder="0" width="100%" height="31"></iframe>
  </div><!-- MENU FIXO -->
  <nav class="menu-fixo">
   <div class="logo-mini"><img src="https://play-lh.googleusercontent.com/IF0NKpfrWMzn_c73PfcEhKchXCqLYx5bMzF1_I9ZfVa-D_nn_hZcX1BzrSLADjmEsQ=w240-h480-rw" alt="Logo"> <span>Brasa Viva</span>
   </div><a href="#" onclick="trocarPagina('radio',event)" class="active" id="nav-radio">Rádio</a> <a href="#" onclick="trocarPagina('teologia',event)" id="nav-teologia">Escola Teológica</a>
  </nav><!-- ============================================== --> <!-- PÁGINA DA RÁDIO --> <!-- ============================================== -->
  <div class="pagina ativa" id="pagina-radio">
   <section class="hero-section">
    <div class="hero-container-radio">
     <div class="hero-logo-radio"><img src="https://play-lh.googleusercontent.com/IF0NKpfrWMzn_c73PfcEhKchXCqLYx5bMzF1_I9ZfVa-D_nn_hZcX1BzrSLADjmEsQ=w240-h480-rw" alt="Logotipo Emissora Brasa Viva" class="logo-img" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
     </div>
     <div class="hero-conteudo">
      <h1 id="titulo-radio">Emissora Brasa Viva</h1>
      <div class="hero-bordao">
       "Aqui toca o que toca o seu coração"
      </div>
      <div class="historia-texto">
       <p>Somos uma rádio que surgiu em Setembro 2016, com o intuito de levar a cada lar uma programação de muita qualidade e agradável de ouvir!</p>
       <p>Nosso foco principal é te abençoar todos os dias com as ministrações da Palavra de Deus, orações e te convidar para adorar ao Senhor conosco com os mais belos louvores!</p>
       <p>Nosso maior prazer é atender com carinho a cada ouvinte que participa da nossa programação ao Vivo. Com a sua ajuda, a nossa rádio chegará em todos os estados brasileiros além de alcançar o exterior também em mais de 20 países além do Brasil. Baixe nosso aplicativo e compartilhe com seus amigos e familiares!</p>
       <div class="secao-missao">
        <h3>Nossa Missão &amp; Visão</h3>
        <p>A nossa missão é contribuir para que a sabedoria transformadora da Bíblia seja compreensível e acessível a todos. A nossa visão é que pessoas de todas as nações possam experimentar um relacionamento pessoal com Cristo, crescer à Sua semelhança e servi-lo numa igreja local.</p>
        <p>Por mais de 7 anos, temos testemunhado a fidelidade divina na missão de transmitir a palavra de DEUS; E sabemos que é só por meio de sua cooperação, de sua família, amigos, sua igreja e seu apoio que podemos compartilhar o EVANGELHO DE CRISTO, o verdadeiro amor, graça e perdão de Deus, em todo o mundo.</p>
       </div>
      </div><a href="#programacao" class="btn-conhecer">Ver Programação</a>
     </div>
    </div>
   </section>
   <main class="container-radio">
    <section class="programacao-box" id="programacao">
     <h2>Programações da Rádio</h2>
     <div class="cronograma">
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://via.placeholder.com/65" alt="Foto Locutor" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">08:00</span>
        <h3>"Bom dia Espírito Santo"</h3>
        <p>Pastor Marcio Vieira</p>
       </div>
      </div>
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://i.postimg.cc/RhtJKc2T/Brasao-teologia.jpg" alt="Brasão Teologia" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">Terças-Feiras</span>
        <h3>"Debates bíblicos - Assuntos da atualidade e estudo teológico"</h3>
        <p>Convidados</p>
       </div>
      </div>
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://via.placeholder.com/65" alt="Foto Locutor" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">17:00</span>
        <h3>"Caminhando com Cristo"</h3>
        <p>Pastor Gilson Araújo</p>
       </div>
      </div>
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://via.placeholder.com/65" alt="Foto Locutor" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">20:00</span>
        <h3>"Boa noite Espírito Santo"</h3>
        <p>Pastor Clayton Brasil</p>
       </div>
      </div>
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://via.placeholder.com/65" alt="Foto Locutor" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">22:00</span>
        <h3>"Ouve ó Deus o meu clamor"</h3>
        <p>Programação Especial</p>
       </div>
      </div>
      <div class="programa-item">
       <div class="locutor-foto">
        <img src="https://via.placeholder.com/65" alt="Foto Locutor" loading="lazy">
       </div>
       <div class="programa-info">
        <span class="horario">Seg, Sex e Dom - 12:00 / 00:00</span>
        <h3>"A voz da cura"</h3>
        <p>Programação Especial</p>
       </div>
      </div>
     </div>
    </section>
    <section class="apps-section">
     <h2>Baixe Nossos Aplicativos</h2>
     <div class="apps-botoes"><a href="https://play.google.com/store/apps/details?id=com.rdioemisyhwe2jjebvousxonggnqqo6" target="_blank" rel="noopener noreferrer" class="btn-app"><span>Baixar para</span><strong>Android (Play Store)</strong></a> <a href="https://player.conectastm.com/player-moderno/9876" target="_blank" rel="noopener noreferrer" class="btn-app"><span>Baixar para</span><strong>iOS (App Store)</strong></a>
     </div>
     <div class="carrossel-container"><button class="carrossel-btn btn-esq" id="ctrl-esq">❮</button>
      <div class="carrossel-wrapper">
       <div class="carrossel-trilho" id="meu-carrossel-trilho"></div>
      </div><button class="carrossel-btn btn-dir" id="ctrl-dir">❯</button>
     </div>
    </section>
   </main>
  </div><!-- ============================================== --> <!-- PÁGINA DA TEOLOGIA --> <!-- ============================================== -->
  <div class="pagina" id="pagina-teologia">
   <section class="hero-teologia" id="inicio-teo">
    <div class="hero-teo-container">
     <div class="hero-teo-logo"><img src="https://drive.google.com/uc?export=view&amp;id=1XyQd8zhHTPf3KLMIZog4KmSbV3frw1E7" alt="Brasão" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
     </div>
     <div class="hero-teo-texto">
      <h2>DESPERTA.</h2>
      <h1>BRASAVIVA</h1>
      <h3>ESCOLA BÍBLICA E TEOLOGIA</h3>
      <p>Desperte para o propósito de Deus através do conhecimento da Sua Palavra. Formação bíblica sólida, profunda e transformadora.</p><a href="#cursos-teo" class="btn-teo">CONHECER CURSOS</a>
     </div>
    </div>
   </section>
   <section class="cursos-section" id="cursos-teo">
    <h2 class="titulo-teo">CURSOS DISPONÍVEIS</h2>
    <div class="grid-cursos">
     <div class="card-teo"><img src="https://i.postimg.cc/d1cVgL3L/basico-biblico.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Curso Bíblico Básico</h3>
       <p>Ideal para quem deseja iniciar sua caminhada no estudo da Bíblia, compreendendo os fundamentos da fé cristã.</p><button class="btn-teo" onclick="abrirCurso('Curso Bíblico Básico','https://www.youtube.com/embed/VIDEO2','Curso básico de bibliologia.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo"><img src="https://i.postimg.cc/26NSgVy3/novo-testamento.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Teologia Sistemática — Novo Testamento</h3>
       <p>Uma visão profunda das doutrinas do Novo Testamento, explorando a obra de Cristo e a Igreja.</p><button class="btn-teo" onclick="abrirCurso('Teologia Sistemática — Novo Testamento','https://www.youtube.com/embed/VIDEO3','Curso baseado na caminhada de cristo na terra.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo"><img src="https://i.postimg.cc/jSJKKtGD/quatro-evangelhos.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Os Quatro Evangelhos</h3>
       <p>Estude Mateus, Marcos, Lucas e João, compreendendo a vida e os ensinamentos de Jesus.</p><button class="btn-teo" onclick="abrirCurso('Os Quatro Evangelhos','https://www.youtube.com/embed/VIDEO4','Curso teológico dos evangelhos sinóticos.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo"><img src="https://i.postimg.cc/CKP4NpxB/atos-dos-apostolos.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Atos dos Apóstolos</h3>
       <p>Descubra o nascimento da Igreja e a atuação do Espírito Santo na expansão cristã.</p><button class="btn-teo" onclick="abrirCurso('Atos dos Apóstolos','https://www.youtube.com/embed/VIDEO5','Curso que mostra o papel do Espírito Santo à igreja.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo"><img src="https://i.postimg.cc/RZn994jJ/cartas-paulinas.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Cartas Paulinas</h3>
       <p>Explore as doutrinas centrais ensinadas pelo apóstolo Paulo e sua aplicação prática.</p><button class="btn-teo" onclick="abrirCurso('Cartas Paulinas','https://www.youtube.com/embed/VIDEO6','Curso fundamentado nos ensinamentos de Paulo.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo"><img src="https://i.postimg.cc/L8ZRR2rY/hebreus.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Livro de Hebreus</h3>
       <p>Um estudo profundo sobre Cristo como supremo sacerdote e a perseverança da fé.</p><button class="btn-teo" onclick="abrirCurso('Livro de Hebreus','https://www.youtube.com/embed/VIDEO7','Curso fundamentado à tipologia do Cristo e o tabernáculo.')">VISUALIZAR</button>
      </div>
     </div>
     <div class="card-teo card-destaque"><img src="https://i.postimg.cc/rwGtvhPT/1920x900.jpg" loading="lazy" onerror="this.style.background='#1a1a2e';this.alt='Imagem indisponível';">
      <div class="card-teo-content">
       <h3>Formação Teológica Completa</h3>
       <p>Tenha acesso completo a todos os módulos da Escola Bíblica Desperta.BrasaViva em uma formação profunda, organizada e transformadora.</p><button class="btn-teo" onclick="abrirCurso('Formação Teológica Completa','https://www.youtube.com/embed/VIDEO1','Curso completo de formação teológica.')">VISUALIZAR</button>
      </div>
     </div>
    </div>
   </section>
   <section class="sobre-section" id="sobre-teo">
    <h2 class="titulo-teo">SOBRE NÓS</h2>
    <div style="max-width:900px;margin:auto;text-align:center;line-height:2;color:#ddd;font-size:1.05rem;">
     A Desperta.BrasaViva existe para formar discípulos fundamentados na Palavra de Deus, capacitando cristãos para servir ao Reino com conhecimento, sabedoria e prática.
    </div>
   </section>
   <section class="biblioteca-section" id="biblioteca-teo">
    <h2 class="titulo-teo">BIBLIOTECA CRISTÃ</h2>
    <div id="carouselBanner">
     <div class="slide-bib ativo">
      <a href="#" target="_blank" rel="noopener noreferrer"><img src="https://i.postimg.cc/26NSgVy3/novo-testamento.jpg" alt="Slide 1" loading="lazy"></a>
     </div>
     <div class="slide-bib">
      <a href="#" target="_blank" rel="noopener noreferrer"><img src="https://i.postimg.cc/d1cVgL3L/basico-biblico.jpg" alt="Slide 2" loading="lazy"></a>
     </div>
     <div class="slide-bib">
      <a href="#" target="_blank" rel="noopener noreferrer"><img src="https://i.postimg.cc/jSJKKtGD/quatro-evangelhos.jpg" alt="Slide 3" loading="lazy"></a>
     </div><button class="carousel-btn-bib esq" onclick="mudarSlideBib(-1)">❮</button> <button class="carousel-btn-bib dir" onclick="mudarSlideBib(1)">❯</button>
    </div>
    <div style="text-align:center;margin-top:30px;">
     <a href="#" class="btn-teo">ACESSAR BIBLIOTECA</a>
    </div>
   </section>
  </div><!-- MODAL CURSOS -->
  <div id="modalCurso" class="modal-curso">
   <div class="modal-curso-content">
    <div class="modal-curso-topo">
     <h2 id="tituloCurso">Curso</h2><span class="fechar-modal" onclick="fecharCurso()">×</span>
    </div>
    <div class="video-container-modal"><iframe id="videoCurso" src="" allowfullscreen></iframe>
    </div>
    <div class="modal-curso-info">
     <p id="descricaoCurso">Descrição</p><a id="linkCompra" href="#" class="btn-teo">COMPRAR AGORA</a>
    </div>
   </div>
  </div><!-- WHATSAPP --> <a href="https://chat.whatsapp.com/JgNt3z53o4J4Q5ioftTLF2" target="_blank" rel="noopener noreferrer" class="whatsapp-fixo" title="Fale Conosco no WhatsApp">
   <svg viewbox="0 0 32 32" class="whatsapp-icone">
    <path d="M16 2a13 13 0 0 0-11.26 19.5L3 29l7.75-2A13 13 0 1 0 16 2zm6.75 18.33c-.3.84-1.48 1.54-2.42 1.64c-.64.07-1.47.1-2.31-.17c-.52-.17-1.18-.38-2.06-.76c-3.7-1.55-6.07-5.3-6.26-5.55c-.18-.25-1.52-2-1.52-3.86c0-1.85.97-2.76 1.32-3.12c.35-.36.76-.45 1-.45s.5 0 .72.01c.23.01.54-.09.84.63c.32.77 1.09 2.66 1.18 2.85c.1.19.16.41.03.65c-.12.24-.27.39-.54.71c-.27.32-.57.71-.81.96c-.27.28-.55.59-.24 1.12a11.45 11.45 0 0 0 2.08 2.58a10.23 10.23 0 0 0 3 1.86c.53.25.84.22 1.15-.13c.31-.35 1.32-1.54 1.67-2.07c.36-.53.71-.44 1.2-.26c.49.18 3.12 1.47 3.66 1.74c.54.27.9.4.1.03c-.27-.22-1.17-.89-1.21-.92z" fill="#fff" />
   </svg></a> <!-- FOOTER -->
  <footer class="footer-geral">
   <p>© 2026 Emissora Brasa Viva &amp; Desperta.BrasaViva. Todos os direitos reservados.</p>
   <p style="margin-top:8px;font-style:italic;">"Lâmpada para os meus pés é a tua palavra, e luz para o meu caminho."</p>
  </footer>
  <script>
// ===== NAVEGAÇÃO ENTRE PÁGINAS =====
function trocarPagina(pagina, event) {
    event.preventDefault();
    document.querySelectorAll('.pagina').forEach(p => p.classList.remove('ativa'));
    document.querySelectorAll('.menu-fixo a').forEach(a => a.classList.remove('active'));
    document.getElementById('pagina-' + pagina).classList.add('ativa');
    document.getElementById('nav-' + pagina).classList.add('active');
    window.scrollTo(0, 0);
}

// ===== CARROSSEL RÁDIO (YouTube) =====
const linksDoYoutube = [
    "https://www.youtube.com/watch?v=eEcI6oE6YVs&t=125s",
    "https://www.youtube.com/watch?v=w7FF406NokA&t=48s",
    "https://www.youtube.com/watch?v=IyxkKdc9arM&t=662s"
];

(function() {
    const trilho = document.getElementById('meu-carrossel-trilho');
    const btnEsq = document.getElementById('ctrl-esq');
    const btnDir = document.getElementById('ctrl-dir');
    let indiceAtual = 0;
    const colecaoVideos = [];

    function analisarLinkYoutube(url) {
        let videoId = null, tempoInicio = 0;
        try {
            const matchId = url.match(/^.*(youtu.be\/|v\/|u\/\w\/|embed\/|watch\?v=|\&v=)([^#\&\?]*).*/);
            if (matchId && matchId[2].length === 11) videoId = matchId[2];
            const matchTempo = url.match(/[?&]t=(\d+)/);
            if (matchTempo) tempoInicio = parseInt(matchTempo[1], 10);
        } catch (e) {}
        return { videoId, tempoInicio };
    }

    linksDoYoutube.forEach((link, idx) => {
        const { videoId, tempoInicio } = analisarLinkYoutube(link);
        if (!videoId) return;
        const slide = document.createElement('div');
        slide.className = 'carrossel-slide';
        const thumbWrapper = document.createElement('div');
        thumbWrapper.className = 'video-thumb-wrapper';
        const imgThumb = document.createElement('img');
        imgThumb.className = 'video-thumb-img';
        imgThumb.src = `https://img.youtube.com/vi/${videoId}/maxresdefault.jpg`;
        imgThumb.alt = "Capa do Vídeo";
        imgThumb.onerror = function() { this.src = `https://img.youtube.com/vi/${videoId}/hqdefault.jpg`; };
        const playBtn = document.createElement('div');
        playBtn.className = 'play-custom-btn';
        thumbWrapper.appendChild(imgThumb);
        thumbWrapper.appendChild(playBtn);
        slide.appendChild(thumbWrapper);
        thumbWrapper.addEventListener('click', () => {
            thumbWrapper.style.display = 'none';
            const iframe = document.createElement('iframe');
            iframe.src = `https://www.youtube-nocookie.com/embed/${videoId}?autoplay=1&enablejsapi=1&rel=0&start=${tempoInicio}`;
            iframe.allow = "accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture";
            iframe.allowFullscreen = true;
            slide.appendChild(iframe);
            colecaoVideos[idx] = iframe;
        });
        trilho.appendChild(slide);
        colecaoVideos.push(null);
    });

    const totalSlides = trilho.children.length;
    function pararVideoAtivo() {
        if (colecaoVideos[indiceAtual]) {
            const slideEl = trilho.children[indiceAtual];
            const iframe = slideEl.querySelector('iframe');
            const thumb = slideEl.querySelector('.video-thumb-wrapper');
            if (iframe) iframe.remove();
            if (thumb) thumb.style.display = 'flex';
            colecaoVideos[indiceAtual] = null;
        }
    }
    function atualizarCarrossel() { trilho.style.transform = `translateX(-${indiceAtual * 100}%)`; }
    btnDir.addEventListener('click', () => { pararVideoAtivo(); indiceAtual = (indiceAtual + 1) % totalSlides; atualizarCarrossel(); });
    btnEsq.addEventListener('click', () => { pararVideoAtivo(); indiceAtual = (indiceAtual - 1 + totalSlides) % totalSlides; atualizarCarrossel(); });
})();

// ===== MODAL CURSOS =====
function abrirCurso(titulo, video, descricao) {
    document.getElementById("modalCurso").style.display = "flex";
    document.getElementById("tituloCurso").innerText = titulo;
    document.getElementById("descricaoCurso").innerText = descricao;
    document.getElementById("videoCurso").src = video;
}
function fecharCurso() {
    document.getElementById("modalCurso").style.display = "none";
    document.getElementById("videoCurso").src = "";
}
window.addEventListener('click', function(event) {
    if (event.target === document.getElementById("modalCurso")) fecharCurso();
});

// ===== CARROSSEL BIBLIOTECA =====
let slideBibAtual = 0;
function mudarSlideBib(dir) {
    const slides = document.querySelectorAll('#carouselBanner .slide-bib');
    slides[slideBibAtual].classList.remove('ativo');
    slideBibAtual = (slideBibAtual + dir + slides.length) % slides.length;
    slides[slideBibAtual].classList.add('ativo');
}
setInterval(() => mudarSlideBib(1), 5000);

// ===== ELEMENT SDK =====
const defaultConfig = { site_title: 'Emissora Brasa Viva', background_color: '#050505', text_color: '#ffffff', accent_color: '#d4af37', font_family: 'Open Sans' };

window.elementSdk.init({
    defaultConfig,
    onConfigChange: async (config) => {
        const title = config.site_title || defaultConfig.site_title;
        const el = document.getElementById('titulo-radio');
        if (el) el.textContent = title;
        document.body.style.backgroundColor = config.background_color || defaultConfig.background_color;
        document.body.style.color = config.text_color || defaultConfig.text_color;
        document.body.style.fontFamily = (config.font_family || defaultConfig.font_family) + ', sans-serif';
    },
    mapToCapabilities: (config) => ({
        recolorables: [
            { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
            { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
            { get: () => config.accent_color || defaultConfig.accent_color, set: (v) => { config.accent_color = v; window.elementSdk.setConfig({ accent_color: v }); } }
        ],
        borderables: [],
        fontEditable: { get: () => config.font_family || defaultConfig.font_family, set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); } },
        fontSizeable: undefined
    }),
    mapToEditPanelValues: (config) => new Map([
        ["site_title", config.site_title || defaultConfig.site_title]
    ])
});
</script>
  <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a052c6512c8b4b3f',t:'MTc4MDM2NDY4NA=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a052dd7bcf5031fd',t:'MTc4MDM2NTYzMw=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
