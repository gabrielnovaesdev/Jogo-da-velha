<div align="center">

<img src=".github/readme/banner.svg" alt="Jogo da Velha: dois jogadores, um tabuleiro" width="100%">

<br>

<p>Jogo da velha para <b>dois jogadores no navegador</b>, um dos meus primeiros projetos com JavaScript.</p>

<img src="https://img.shields.io/badge/HTML5-1a1a1c?style=for-the-badge&logo=html5&logoColor=ffd83d" alt="HTML5">
<img src="https://img.shields.io/badge/JavaScript-1a1a1c?style=for-the-badge&logo=javascript&logoColor=ffd83d" alt="JavaScript">
<img src="https://img.shields.io/badge/jQuery-2.2-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=jquery&logoColor=ffd83d" alt="jQuery 2.2">
<img src="https://img.shields.io/badge/Ano-2023-1a1a1c?style=for-the-badge&labelColor=0b0b0c" alt="Ano 2023">

<br>

<sub>

**[Sobre](#-sobre)** &nbsp;·&nbsp; **[Como funciona](#-como-funciona)** &nbsp;·&nbsp; **[Rodando localmente](#-rodando-localmente)** &nbsp;·&nbsp; **[Situação atual](#-situação-atual)** &nbsp;·&nbsp; **[Estrutura](#-estrutura)**

</sub>

</div>

<br>

## ◆ Sobre

Um dos meus primeiros projetos com JavaScript. Dois jogadores informam seus apelidos, começam a partida e se alternam marcando as casas do tabuleiro. A cada jogada o programa confere linhas, colunas e diagonais e anuncia o vencedor.

## ◆ Como funciona

- **Tabuleiro como matriz:** cada casa guarda `-1` para o jogador 1, `1` para o jogador 2 e `0` quando está vazia.
- **Vitória pela soma:** se uma linha, coluna ou diagonal soma `-3`, o jogador 1 venceu; se soma `3`, o jogador 2.
- **Turnos alternados:** um contador de rodadas define de quem é a vez (ímpar para o jogador 1, par para o jogador 2).
- **jQuery:** cuida dos cliques, da troca entre a tela inicial e o tabuleiro e da marcação das casas.

## ◆ Rodando localmente

```bash
git clone https://github.com/gabrielnovaesdev/Jogo-da-velha.git
cd Jogo-da-velha
start index.html   # Windows
open index.html    # macOS
```

## ◆ Situação atual

> [!WARNING]
> A pasta `imagens/`, com os ícones dos jogadores, o botão de iniciar e as marcações do tabuleiro, não foi enviada para o repositório. Por isso a página abre sem esses elementos e a partida não consegue começar. A lógica do jogo em `jogo.js` está completa.

Melhorias que ficaram para uma próxima versão:

- Enviar a pasta `imagens/` ou trocar as imagens por texto e CSS (`X` e `O`)
- Impedir que uma casa já marcada seja marcada de novo
- Detectar empate e oferecer uma nova partida
- Substituir o jQuery por JavaScript moderno

## ◆ Estrutura

```text
Jogo-da-velha/
├── index.html         # Tela inicial e tabuleiro
├── jogo.js            # Regras, turnos e verificação de vitória
└── jquery-2.2.1.js    # Biblioteca jQuery
```

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.vercel.app/">Portfólio</a></sub>

</div>
