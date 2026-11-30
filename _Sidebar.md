`<html>
<body>
<!--StartFragment-->
<!doctype html>
--
<html lang="pt-BR">
<head>

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f7f6f2">
<title>NexaGuard \| Wiki do projeto llms.txt</title>
<style>
:root {
--paper: #f7f6f2;
--surface: #fffefa;
--ink: #202a39;
--muted: #697383;
--line: #e6e4dc;
--navy: #172b46;
--cyan: #4cabb5;
--violet: #8174b8;
--soft-cyan: #e8f3f2;
--soft-violet: #f0edf7;
--radius: 14px;
--shadow: 0 12px 32px rgba(31, 43, 59, .06);
}
* { box-sizing: border-box; }
body {
margin: 0;
background: var(--paper);
color: var(--ink);
font: 14px/1.55 Roboto, Inter, "Segoe UI", Arial, sans-serif;
}
a { color: inherit; text-decoration: none; }
.wiki-shell { width: min(100%, 380px); padding: 18px; }
.sidebar {
overflow: hidden;
border: 1px solid var(--line);
border-radius: 18px;
background: var(--surface);
box-shadow: var(--shadow);
}
.brand {
position: relative;
padding: 22px 20px 19px;
color: #f8fafc;
background: var(--navy);
isolation: isolate;
}
.brand::after {
position: absolute; z-index: -1; content: "";
width: 150px; height: 150px; right: -48px; top: -80px;
border: 1px solid rgba(111, 203, 207, .45); border-radius: 50%;
box-shadow: 0 0 0 16px rgba(111,203,207,.05), 0 0 0 34px rgba(129,116,184,.08);
}
.eyebrow {
display: flex; align-items: center; gap: 8px;
color: #b9dfe0; font-size: 10px; font-weight: 700;
letter-spacing: .14em; text-transform: uppercase;
}
.status-dot { width: 7px; height: 7px; border-radius: 50%; background: #70c4bd; }
.brand h1 { margin: 12px 0 4px; font-size: 21px; line-height: 1.2; letter-spacing: -.035em; }
.brand p { max-width: 260px; margin: 0; color: #d0d8e2; font-size: 12px; }
.version { display: inline-block; margin-top: 15px; padding: 4px 8px; border: 1px solid #46566c; border-radius: 99px; color: #e1e8ee; font-size: 10px; }
.section { padding: 17px 18px; border-bottom: 1px solid var(--line); }
.section:last-child { border-bottom: 0; }
.section-label { margin: 0 0 10px; color: #8a9099; font-size: 10px; font-weight: 700; letter-spacing: .13em; text-transform: uppercase; }
.nav-list { display: grid; gap: 3px; margin: 0; padding: 0; list-style: none; }
.nav-list a {
display: flex; align-items: center; justify-content: space-between;
padding: 8px 10px; border-radius: 8px; color: #465264; font-size: 12px;
transition: background .18s ease, color .18s ease;
}
.nav-list a:hover, .nav-list a[aria-current="page"] { color: var(--navy); background: var(--soft-cyan); }
.nav-list a[aria-current="page"] { font-weight: 700; }
.nav-list a span { color: #9aa1aa; font-size: 10px; }
.project-note { padding: 12px; border: 1px solid #e2e9e8; border-radius: 10px; background: #f6faf8; }
.project-note strong { display: block; margin-bottom: 4px; color: var(--navy); font-size: 12px; }
.project-note p { margin: 0; color: var(--muted); font-size: 11px; }
.article-card { overflow: hidden; border: 1px solid var(--line); border-radius: 12px; background: #fff; }
.article-topline { display: flex; align-items: center; justify-content: space-between; padding: 10px 11px; border-bottom: 1px solid var(--line); }
.article-tag { color: #477f83; font-size: 9px; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; }
.external { color: #9299a2; font-size: 11px; }
.article-body { padding: 12px; }
.article-body h2 { margin: 0 0 7px; color: var(--navy); font-size: 14px; line-height: 1.35; letter-spacing: -.015em; }
.article-meta { margin: 0 0 9px; color: #89909a; font-size: 10px; }
.article-body p { margin: 0; color: #596474; font-size: 11px; line-height: 1.55; }
.article-link { display: inline-flex; align-items: center; gap: 7px; margin-top: 12px; color: #367f88; font-size: 11px; font-weight: 700; }
.article-link:hover { color: var(--violet); }
.preview-frame { display: block; width: 100%; height: 210px; margin-top: 12px; border: 1px solid var(--line); border-radius: 9px; background: #f5f5f2; }
.frame-note { margin-top: 7px !important; color: #9299a2 !important; font-size: 9px !important; }
.footer { display: flex; align-items: center; justify-content: space-between; padding: 13px 18px; color: #9299a2; font-size: 10px; }
.footer a { color: #61718a; font-weight: 600; }
@media (max-width: 420px) { .wiki-shell { padding: 10px; } }
</style>
</head>
<body>
<main class="wiki-shell">
<aside class="sidebar" aria-label="Navegação da Wiki NexaGuard">
<header class="brand">
<div class="eyebrow"><span class="status-dot"></span> Documentação técnica</div>
<h1>NexaGuard</h1>
<p>Projeto de arquitetura de informação para mecanismos de busca e sistemas de IA.</p>
<span class="version">LLMS.TXT · V1.0</span>
</header>
 
<section class="section">
<h2 class="section-label">Navegação do projeto</h2>
<nav aria-label="Páginas da wiki">
<ul class="nav-list">
<li><a href="Home">Visão geral <span>01</span></a></li>
<li><a href="Objetivos-e-escopo">Objetivos e escopo <span>02</span></a></li>
<li><a href="Arquitetura-do-llms-txt" aria-current="page">Arquitetura do llms.txt <span>03</span></a></li>
<li><a href="Diretrizes-editoriais">Diretrizes editoriais <span>04</span></a></li>
<li><a href="Dominios-e-fontes">Domínios e fontes <span>05</span></a></li>
<li><a href="Validacao-e-testes">Validação e testes <span>06</span></a></li>
<li><a href="Historico-de-versoes">Histórico de versões <span>07</span></a></li>
</ul>
</nav>
</section>
 
<section class="section">
<h2 class="section-label">Sobre este repositório</h2>
<div class="project-note">
<strong>GEO + SEO + arquitetura de informação</strong>
<p>Um projeto demonstrativo para documentar como uma organização pode estruturar informações úteis para mecanismos de busca e modelos de linguagem.</p>
</div>
</section>
 
<section class="section">
<h2 class="section-label">Leitura recomendada</h2>
<article class="article-card">
<div class="article-topline">
<span class="article-tag">EducaSEO · CRM & SEO</span>
<span class="external">↗</span>
</div>
<div class="article-body">
<h2>Como conectar dados de CRM com estratégias de SEO?</h2>
<p class="article-meta">9 de outubro de 2026 · Paulo Eduardo Machado</p>
<p>Aprenda a transformar dúvidas, objeções e sinais registrados no CRM em inteligência para orientar pautas, clusters e conteúdos mais relevantes para a busca orgânica.</p>
<a class="article-link" href="https://educaseo.com.br/blog/crm/como-conectar-crm-e-seo/" target="_blank" rel="noopener noreferrer">Acessar artigo completo <span>↗</span></a>
<iframe
class="preview-frame"
src="https://educaseo.com.br/blog/crm/como-conectar-crm-e-seo/"
title="Prévia do artigo Como conectar dados de CRM com estratégias de SEO"
loading="lazy"
referrerpolicy="strict-origin-when-cross-origin">
</iframe>
<p class="frame-note">Se a página não aparecer incorporada, o site pode bloquear a exibição em iframe. Use o link acima para abrir o artigo.</p>
</div>
</article>
</section>
 
<footer class="footer">
<span>Projeto independente · 2026</span>
<a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
</footer>
</aside>
</main>
</body>
</html>

<!--EndFragment-->
</body>
</html><!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f7f6f2">
  <title>NexaGuard | Wiki do projeto llms.txt</title>
  <style>
    :root {
      --paper: #f7f6f2;
      --surface: #fffefa;
      --ink: #202a39;
      --muted: #697383;
      --line: #e6e4dc;
      --navy: #172b46;
      --cyan: #4cabb5;
      --violet: #8174b8;
      --soft-cyan: #e8f3f2;
      --soft-violet: #f0edf7;
      --radius: 14px;
      --shadow: 0 12px 32px rgba(31, 43, 59, .06);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font: 14px/1.55 Roboto, Inter, "Segoe UI", Arial, sans-serif;
    }
    a { color: inherit; text-decoration: none; }
    .wiki-shell { width: min(100%, 380px); padding: 18px; }
    .sidebar {
      overflow: hidden;
      border: 1px solid var(--line);
      border-radius: 18px;
      background: var(--surface);
      box-shadow: var(--shadow);
    }
    .brand {
      position: relative;
      padding: 22px 20px 19px;
      color: #f8fafc;
      background: var(--navy);
      isolation: isolate;
    }
    .brand::after {
      position: absolute; z-index: -1; content: "";
      width: 150px; height: 150px; right: -48px; top: -80px;
      border: 1px solid rgba(111, 203, 207, .45); border-radius: 50%;
      box-shadow: 0 0 0 16px rgba(111,203,207,.05), 0 0 0 34px rgba(129,116,184,.08);
    }
    .eyebrow {
      display: flex; align-items: center; gap: 8px;
      color: #b9dfe0; font-size: 10px; font-weight: 700;
      letter-spacing: .14em; text-transform: uppercase;
    }
    .status-dot { width: 7px; height: 7px; border-radius: 50%; background: #70c4bd; }
    .brand h1 { margin: 12px 0 4px; font-size: 21px; line-height: 1.2; letter-spacing: -.035em; }
    .brand p { max-width: 260px; margin: 0; color: #d0d8e2; font-size: 12px; }
    .version { display: inline-block; margin-top: 15px; padding: 4px 8px; border: 1px solid #46566c; border-radius: 99px; color: #e1e8ee; font-size: 10px; }
    .section { padding: 17px 18px; border-bottom: 1px solid var(--line); }
    .section:last-child { border-bottom: 0; }
    .section-label { margin: 0 0 10px; color: #8a9099; font-size: 10px; font-weight: 700; letter-spacing: .13em; text-transform: uppercase; }
    .nav-list { display: grid; gap: 3px; margin: 0; padding: 0; list-style: none; }
    .nav-list a {
      display: flex; align-items: center; justify-content: space-between;
      padding: 8px 10px; border-radius: 8px; color: #465264; font-size: 12px;
      transition: background .18s ease, color .18s ease;
    }
    .nav-list a:hover, .nav-list a[aria-current="page"] { color: var(--navy); background: var(--soft-cyan); }
    .nav-list a[aria-current="page"] { font-weight: 700; }
    .nav-list a span { color: #9aa1aa; font-size: 10px; }
    .project-note { padding: 12px; border: 1px solid #e2e9e8; border-radius: 10px; background: #f6faf8; }
    .project-note strong { display: block; margin-bottom: 4px; color: var(--navy); font-size: 12px; }
    .project-note p { margin: 0; color: var(--muted); font-size: 11px; }
    .article-card { overflow: hidden; border: 1px solid var(--line); border-radius: 12px; background: #fff; }
    .article-topline { display: flex; align-items: center; justify-content: space-between; padding: 10px 11px; border-bottom: 1px solid var(--line); }
    .article-tag { color: #477f83; font-size: 9px; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; }
    .external { color: #9299a2; font-size: 11px; }
    .article-body { padding: 12px; }
    .article-body h2 { margin: 0 0 7px; color: var(--navy); font-size: 14px; line-height: 1.35; letter-spacing: -.015em; }
    .article-meta { margin: 0 0 9px; color: #89909a; font-size: 10px; }
    .article-body p { margin: 0; color: #596474; font-size: 11px; line-height: 1.55; }
    .article-link { display: inline-flex; align-items: center; gap: 7px; margin-top: 12px; color: #367f88; font-size: 11px; font-weight: 700; }
    .article-link:hover { color: var(--violet); }
    .preview-frame { display: block; width: 100%; height: 210px; margin-top: 12px; border: 1px solid var(--line); border-radius: 9px; background: #f5f5f2; }
    .frame-note { margin-top: 7px !important; color: #9299a2 !important; font-size: 9px !important; }
    .footer { display: flex; align-items: center; justify-content: space-between; padding: 13px 18px; color: #9299a2; font-size: 10px; }
    .footer a { color: #61718a; font-weight: 600; }
    @media (max-width: 420px) { .wiki-shell { padding: 10px; } }
  </style>
</head>
<body>
  <main class="wiki-shell">
    <aside class="sidebar" aria-label="Navegação da Wiki NexaGuard">
      <header class="brand">
        <div class="eyebrow"><span class="status-dot"></span> Documentação técnica</div>
        <h1>NexaGuard</h1>
        <p>Projeto de arquitetura de informação para mecanismos de busca e sistemas de IA.</p>
        <span class="version">LLMS.TXT · V1.0</span>
      </header>

      <section class="section">
        <h2 class="section-label">Navegação do projeto</h2>
        <nav aria-label="Páginas da wiki">
          <ul class="nav-list">
            <li><a href="[Home](https://github.com/paulomachadopro/llms.txt/wiki/Home)">Visão geral <span>01</span></a></li>
            <li><a href="[Objetivos-e-escopo](https://github.com/paulomachadopro/llms.txt/wiki/Objetivos-e-escopo)">Objetivos e escopo <span>02</span></a></li>
            <li><a href="[Arquitetura-do-llms-txt](https://github.com/paulomachadopro/llms.txt/wiki/Arquitetura-do-llms-txt)" aria-current="page">Arquitetura do llms.txt <span>03</span></a></li>
            <li><a href="[Diretrizes-editoriais](https://github.com/paulomachadopro/llms.txt/wiki/Diretrizes-editoriais)">Diretrizes editoriais <span>04</span></a></li>
            <li><a href="[Dominios-e-fontes](https://github.com/paulomachadopro/llms.txt/wiki/Dominios-e-fontes)">Domínios e fontes <span>05</span></a></li>
            <li><a href="[Validacao-e-testes](https://github.com/paulomachadopro/llms.txt/wiki/Validacao-e-testes)">Validação e testes <span>06</span></a></li>
            <li><a href="[Historico-de-versoes](https://github.com/paulomachadopro/llms.txt/wiki/Historico-de-versoes)">Histórico de versões <span>07</span></a></li>
          </ul>
        </nav>
      </section>

      <section class="section">
        <h2 class="section-label">Sobre este repositório</h2>
        <div class="project-note">
          <strong>GEO + SEO + arquitetura de informação</strong>
          <p>Um projeto demonstrativo para documentar como uma organização pode estruturar informações úteis para mecanismos de busca e modelos de linguagem.</p>
        </div>
      </section>

      <section class="section">
        <h2 class="section-label">Leitura recomendada</h2>
        <article class="article-card">
          <div class="article-topline">
            <span class="article-tag">EducaSEO · CRM & SEO</span>
            <span class="external">↗</span>
          </div>
          <div class="article-body">
            <h2>Como conectar dados de CRM com estratégias de SEO?</h2>
            <p class="article-meta">9 de outubro de 2026 · Paulo Eduardo Machado</p>
            <p>Aprenda a transformar dúvidas, objeções e sinais registrados no CRM em inteligência para orientar pautas, clusters e conteúdos mais relevantes para a busca orgânica.</p>
            <a class="article-link" href="https://educaseo.com.br/blog/crm/como-conectar-crm-e-seo/" target="_blank" rel="noopener noreferrer">Acessar artigo completo <span>↗</span></a>
            <iframe
              class="preview-frame"
              src="https://educaseo.com.br/blog/crm/como-conectar-crm-e-seo/"
              title="Prévia do artigo Como conectar dados de CRM com estratégias de SEO"
              loading="lazy"
              referrerpolicy="strict-origin-when-cross-origin">
            </iframe>
            <p class="frame-note">Se a página não aparecer incorporada, o site pode bloquear a exibição em iframe. Use o link acima para abrir o artigo.</p>
          </div>
        </article>
      </section>

      <footer class="footer">
        <span>Projeto independente · 2026</span>
        <a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
      </footer>
    </aside>
  </main>
</body>
</html>`