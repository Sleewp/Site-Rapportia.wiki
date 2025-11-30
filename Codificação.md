# **Documentação Completa da Codificação**

Esta página explica **todo o HTML, CSS e JavaScript** do site Rapportia Games, com **comentários em cada linha do código** para facilitar o estudo e a manutenção.


---

# 🧱 **1. HTML**

## 🔹 **1.1 HEAD – Metadados e Importações**

```html
<head>
  <meta charset="UTF-8"> <!-- Define que os caracteres usarão UTF-8 (acentos funcionam) -->

  <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
  <!-- Faz o site ser responsivo em telas pequenas -->

  <link rel="stylesheet" href="./css/style.css"> 
  <!-- Importa o arquivo principal de estilos -->

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"/>
  <!-- Importa os ícones do Font Awesome -->

  <title>Rapportia Games</title> <!-- Título da aba do navegador -->
</head>
```

## 🔹 **1.2 HEADER – Logo, Menu e Botão Hamburguer**

```html
<header id="home"> <!-- Define o topo da página -->

  <img src="./assets/logo.png" alt="Rapportia Logo"> 
  <!-- Exibe o logotipo da empresa -->

  <button id="hamburguer" aria-label="Abrir menu">&#9776;</button>
  <!-- Botão hamburguer (☰) para abrir o menu no mobile -->

  <nav id="nav"> <!-- Área de navegação -->
    <ul>
      <li><a href="#sobre">SOBRE NÓS</a></li> <!-- Link para a seção Sobre -->
      <li><a href="#equipe">EQUIPE</a></li> <!-- Link para a seção Equipe -->
      <li><a href="#jogo">JOGOS</a></li> <!-- Link para a seção Jogo -->
      <li><a href="#parceria">PARCEIROS</a></li> <!-- Link para a seção Parcerias -->
      <li><a href="#contato">CONTATO</a></li> <!-- Link para a seção Contato -->
    </ul>
  </nav>

</header>
```

## 🔹 **1.3 CARROSSEL – Slider de Imagens**

```html
<section id="carrossel"> <!-- Seção do carrossel -->

  <button class="nav-button" id="prev">❮</button>
  <!-- Botão para voltar um slide -->

  <div id="slider"> <!-- Contêiner que guarda todas as imagens -->
    <img src="./assets/cidade.png" alt="Cidade"> <!-- Slide 1 -->
    <img src="./assets/caverna.png" alt="Caverna"> <!-- Slide 2 -->
    <img src="./assets/pantano.png" alt="Pântano"> <!-- Slide 3 -->
  </div>

  <button class="nav-button" id="next">❯</button>
  <!-- Botão para avançar um slide -->

  <div id="bolinhas"> <!-- Indicadores de progresso do carrossel -->
    <span class="bolinha active"></span> <!-- Primeira bolinha ativa -->
    <span class="bolinha"></span> <!-- Segunda bolinha -->
    <span class="bolinha"></span> <!-- Terceira bolinha -->
  </div>

</section>
```

##🔹 **1.4 SOBRE NÓS – Texto Institucional**

```html
<section id="sobre"> <!-- Seção Sobre Nós -->
  <h2>SOBRE NÓS</h2> <!-- Título da seção -->

  <p>
    <!-- Texto institucional explicando missão, visão e valores -->
    A Rapportia Games é uma desenvolvedora indie formada por estudantes...
  </p>
</section>
```

##🔹 **1.5 EQUIPE – Cards dos Integrantes**

```html
<section id="equipe"> <!-- Seção da equipe -->
  <h2>EQUIPE</h2>

  <div class="membro"> <!-- Card de um membro -->
    <img src="./assets/membro1.jpg" alt="Foto Membro"> <!-- Foto -->
    <h3>Nome</h3> <!-- Nome do membro -->
    <p>Função</p> <!-- Função desempenhada -->
  </div>

  <div class="membro"> <!-- Outro card -->
    <img src="./assets/membro2.jpg" alt="Foto Membro">
    <h3>Nome</h3>
    <p>Função</p>
  </div>

</section>
```

##🔹 **1.6 JOGO – Card com Trailer**

```html
<section id="jogo"> <!-- Seção de jogos -->
  <h2>A ÚLTIMA LUZ</h2>

  <div class="jogo-card"> <!-- Card do jogo -->
    <iframe src="https://www.youtube.com/embed/VIDEO" allowfullscreen></iframe> 
    <!-- Trailer incorporado do YouTube -->

    <p>Descrição do jogo...</p> <!-- Texto explicativo -->
  </div>

</section>
```

##🔹 **1.7 PARCEIROS – Logos das Entidades Parceiras**

```html
<section id="parceria"> <!-- Seção de parcerias -->
  <h2>PARCEIROS</h2>

  <div class="parceiros"> <!-- Grid de logos -->
    <img src="./assets/parceiro1.png"> <!-- Logo 1 -->
    <img src="./assets/parceiro2.png"> <!-- Logo 2 -->
    <img src="./assets/parceiro3.png"> <!-- Logo 3 -->
  </div>

</section>
```

##🔹 **1.8 CONTATO – Formulário com Confirmação**

```html
<section id="contato"> <!-- Seção Contato -->
  <h2>CONTATO</h2>

  <form id="form"> <!-- Formulário -->
    <input type="text" placeholder="Seu nome" required> <!-- Campo Nome -->
    <input type="email" placeholder="Seu email" required> <!-- Campo Email -->
    <textarea placeholder="Sua mensagem" required></textarea> <!-- Campo Mensagem -->
    <button type="submit">Enviar</button> <!-- Botão Enviar -->
  </form>

  <p id="confirmacao" style="display: none;">Mensagem enviada com sucesso!</p>
  <!-- Mensagem aparece apenas após enviar -->
</section>
```

##🔹 **1.9 FOOTER – Rodapé**

```html
<footer> <!-- Início do rodapé -->
  <p>&copy; Rapportia Games — Todos os direitos reservados.</p> <!-- Copyright -->

  <a href="#home" id="topo">↑ Voltar ao topo</a> 
  <!-- Link que leva de volta ao topo da página -->
</footer>
```

# 🎨 **2. CSS – Arquivo Comentado Linha por Linha**

```css
/* ====== RESET E CONFIGURAÇÕES INICIAIS ====== */

* {
  margin: 0; /* Remove margens padrão */
  padding: 0; /* Remove espaçamentos padrão */
  box-sizing: border-box; /* Facilita cálculo de tamanho */
}

html {
  scroll-behavior: smooth; /* Ativa rolagem suave */
}

/* ====== HEADER E MENU ====== */

header {
  display: flex; /* Organiza elementos lado a lado */
  justify-content: space-between; /* Logo à esquerda, menu à direita */
  align-items: center; /* Alinha verticalmente */
  padding: 15px; /* Espaçamento interno */
}

#hamburguer {
  display: none; /* Some no desktop */
}

#nav ul {
  display: flex; /* Menu horizontal */
  gap: 20px; /* Espaço entre itens */
}

/* ====== CARROSSEL ====== */

#carrossel {
  position: relative; /* Necessário para posicionar botões */
  overflow: hidden; /* Esconde imagens fora do quadro */
}

#slider {
  display: flex; /* Coloca slides lado a lado */
  transition: transform 0.5s; /* Anima a troca de slide */
}

#slider img {
  width: 100%; /* Faz cada slide ocupar toda a largura */
}

.nav-button {
  position: absolute; /* Botões sobrepostos */
  top: 50%; /* Centraliza verticalmente */
  transform: translateY(-50%);
}

/* ====== EQUIPE ====== */

.membro {
  display: grid; /* Layout em grid */
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); 
  /* Ajuste automático pela tela */
}

/* ====== FORMULÁRIO ====== */

#form {
  display: flex; /* Campos em coluna */
  flex-direction: column;
  gap: 10px; /* Espaço entre campos */
}

/* ====== RESPONSIVIDADE ====== */

@media (max-width: 768px) {
  #hamburguer {
    display: block; /* Aparece no mobile */
  }

  #nav ul {
    display: none; /* Menu some inicialmente */
    flex-direction: column; /* Menu vertical */
  }

  #nav.ativo ul {
    display: flex; /* Menu aparece ao clicar no hamburguer */
  }
}
```

# ⚙️ **3. JavaScript**

##🔹 **3.1 Menu Hamburguer**

```js
const btn = document.getElementById("hamburguer"); 
// Seleciona o botão hamburguer

const nav = document.getElementById("nav"); 
// Seleciona o menu

btn.addEventListener("click", () => { 
// Quando clicar no botão...
  nav.classList.toggle("ativo"); 
  // Adiciona/remove a classe que exibe o menu
});
```

##🔹 **3.2 Carrossel – Autoplay + Navegação**

```js
let indice = 0; 
// Começa no slide 0

function mostrarSlide(i) { 
  // Função que move o slider para o slide indicado
  const slider = document.getElementById("slider"); 
  // Contêiner dos slides

  const slides = slider.children; 
  // Lista de imagens

  const largura = slides[0].clientWidth; 
  // Largura de cada slide

  slider.style.transform = `translateX(${-i * largura}px)`; 
  // Move o slider para a esquerda
}

// Troca automática a cada 4s
setInterval(() => {
  indice = (indice + 1) % 3; 
  // Avança e volta ao início no fim

  mostrarSlide(indice); 
  // Exibe o slide atualizado

}, 4000);
```

##🔹 **3.3 Formulário – Mensagem de Confirmação**

```js
const form = document.getElementById("form"); 
// Seleciona o formulário

const confirmacao = document.getElementById("confirmacao"); 
// Seleciona a mensagem escondida

form.addEventListener("submit", (e) => { 
// Quando o formulário for enviado...
  e.preventDefault(); 
  // Evita o recarregamento da página

  confirmacao.style.display = "block"; 
  // Mostra a mensagem de sucesso
});
```