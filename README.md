<div align="center">
  <img src="./images/logos/logo_sem_texto.png" width="40" alt="Logo Médicos do Mundo">
  <h1>Landing Page - ONG Médicos do Mundo Brasil</h1>
  <p><strong>Associação Médicos do Mundo Brasil • Protótipo Institucional</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Status-Prot%C3%B3tipo-orange" alt="Status">
  <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

---

## Resumo do Projeto

Landing page institucional da **ONG Médicos do Mundo Brasil**, desenvolvida em HTML, CSS e JavaScript puros. Apresenta as ações humanitárias da organização, os projetos e missões em andamento, parcerias institucionais e os canais de doação e voluntariado.

🔗 **Produção:** [annajsussai.github.io/ong_mdm](https://annajsussai.github.io/ong_mdm/)


<div align="center">
  <img src="./images/homepage_mdm.png" alt="Captura de tela da homepage da Médicos do Mundo Brasil" width="100%">
</div>

<p align="center"><em>Homepage da landing page, com o hero principal e a navegação institucional.</em></p>

---

## Seções do Site

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Seção</th><th width="70%">Conteúdo</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Hero</strong></td><td>Imagem de destaque e chamada principal.</td></tr>
      <tr><td><strong>Quem Somos</strong></td><td>Apresentação institucional da ONG.</td></tr>
      <tr><td><strong>Nosso Trabalho</strong></td><td>Contadores animados com números de impacto.</td></tr>
      <tr><td><strong>Projetos e Missões</strong></td><td>Principais frentes de atuação.</td></tr>
      <tr><td><strong>Segurança das Equipes</strong></td><td>Parceria com o Insanos Moto Clube.</td></tr>
      <tr><td><strong>Nossos Parceiros</strong></td><td>Carrossel de instituições parceiras.</td></tr>
      <tr><td><strong>Seja Voluntário</strong></td><td>Canal de captação de voluntários.</td></tr>
      <tr><td><strong>Doações Financeiras</strong></td><td>Dados bancários e chave PIX.</td></tr>
      <tr><td><strong>Fale Conosco</strong></td><td>Formulário de contato.</td></tr>
    </tbody>
  </table>
</div>

---

## Funcionalidades Principais

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Funcionalidade</th><th width="70%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Menu mobile fullscreen</strong></td><td>Navegação dedicada para telas pequenas.</td></tr>
      <tr><td><strong>Header dinâmico</strong></td><td>Transparente no topo, ganha fundo sólido ao rolar (<code>.scrolled</code>).</td></tr>
      <tr><td><strong>Scroll suavizado</strong></td><td>Efeito de inércia (lerp 0.1) no desktop.</td></tr>
      <tr><td><strong>Contadores animados</strong></td><td>Números sobem ao entrar na viewport.</td></tr>
      <tr><td><strong>Carrossel de parceiros</strong></td><td><code>Swiper.js</code> com autoplay e responsivo.</td></tr>
      <tr><td><strong>Formulário de contato</strong></td><td>Preenchimento automático do campo Assunto via cards.</td></tr>
      <tr><td><strong>Acessibilidade</strong></td><td><code>VLibras</code> integrado (Libras para deficientes auditivos).</td></tr>
      <tr><td><strong>Animações de entrada</strong></td><td><code>AOS</code> ao rolar a página.</td></tr>
    </tbody>
  </table>
</div>

---

## Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Categoria</th><th width="70%">Tecnologias</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Frontend</strong></td><td><code>HTML5</code>, <code>CSS3</code>, <code>JavaScript Vanilla</code></td></tr>
      <tr><td><strong>Carrossel</strong></td><td><code>Swiper.js</code> (parceiros)</td></tr>
      <tr><td><strong>Animações</strong></td><td><code>AOS</code> (animações ao scroll)</td></tr>
      <tr><td><strong>Ícones</strong></td><td><code>Font Awesome</code></td></tr>
      <tr><td><strong>Tipografia</strong></td><td><code>Google Fonts</code> — Montserrat + Playfair Display</td></tr>
      <tr><td><strong>Acessibilidade</strong></td><td><code>VLibras</code> (Libras, padrão Gov.br)</td></tr>
    </tbody>
  </table>
</div>

---

## Design & UX/UI

### Identidade Visual
- Paleta institucional azul (`#003d82`) + vermelho (`#e63946`) da ONG
- Tipografia: **Montserrat** (textos e UI) + **Playfair Display** (títulos editoriais)
- Design tokens centralizados em variáveis CSS (`:root`)

### Layout & Responsividade
- Totalmente responsivo: mobile, tablet e desktop
- Grid e Flexbox nativos, sem frameworks CSS
- Breakpoints principais: 768px (mobile) e 1024px (desktop)
- Imagens com `object-fit: cover` para nunca distorcer

### Interações & Animações
- Scroll com inércia no desktop (efeito lerp, desativado no mobile)
- Animações de entrada ao scroll via **AOS** (`fade-up`, `zoom-in`, `fade-right`)
- Contadores numéricos animados ao entrar na viewport
- Header transparente que ganha fundo sólido ao rolar (`.scrolled`)
- Hover com transições suaves em botões, cards e links (25+ estados `:hover`)

### Navegação
- Navegável por teclado: todos os links e botões são elementos nativos (`<a>`, `<button>`)
- Foco visível nos campos do formulário (outline azul com box-shadow)
- Scroll suave por âncora entre seções (`scroll-behavior: smooth`)
- Menu mobile fecha automaticamente ao selecionar uma seção

### Acessibilidade
- **VLibras** integrado: tradução em Libras para deficientes auditivos (padrão Gov.br)
- Todas as imagens com atributo `alt` descritivo
- Hierarquia semântica de headings (`h1` → `h2` → `h3`)
- Contraste de cores adequado entre texto e fundo

---

*Uso exclusivo da Associação Médicos do Mundo Brasil - São Paulo, SP (2026).*<div align="center">
