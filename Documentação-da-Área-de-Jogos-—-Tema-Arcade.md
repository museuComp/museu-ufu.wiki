# Documentação da Área de Jogos — Tema Arcade

## 🏛️ Museu Virtual da FACOM/UFU

Este documento registra o desenvolvimento realizado na área de **Jogos Educativos** do projeto Museu Virtual da FACOM/UFU.

Ele foi escrito para servir como material de apoio na wiki do projeto e como guia para continuar o desenvolvimento.

---

## 📌 Objetivo do desenvolvimento

O trabalho teve como objetivo transformar a área de jogos em uma experiência visual mais consistente, com estética **arcade / 8-bit**, usando componentes do **NES.css** e um tema compartilhado para reduzir repetição de CSS entre os jogos.

Além da parte visual, também foi feito um esforço para melhorar a organização do catálogo de jogos e criar um padrão reutilizável para as páginas internas.

---

## Onde fica a área de jogos

A pasta principal trabalhada foi:

```bash
src/app/pages/games
```

Estrutura geral encontrada na pasta:

```bash
games/
├── games.component.ts
├── games.component.html
├── games.component.css
├── games-routing.module.ts
├── styles/
│   └── game-arcade-theme.css
├── quiz/
├── puzzles/
├── logic-challenge/
├── word-search/
├── truth-table/
├── math-quiz/
├── history-quiz/
├── museudle/
├── linux-puzzle/
├── computing-dungeons/
└── service/
```

---

# ✅ Resumo do que foi feito

## 1. Catálogo de jogos reformulado

A página principal de jogos foi reorganizada para funcionar como um catálogo arcade.

Arquivos principais:

```bash
src/app/pages/games/games.component.ts
src/app/pages/games/games.component.html
src/app/pages/games/games.component.css
```

### O que mudou

Antes, os cards dos jogos eram mais manuais e repetitivos. Agora os dados dos jogos ficam centralizados no TypeScript, dentro de uma lista chamada `games`.

Foi criado o tipo:

```ts
type GameCard = {
  title: string;
  description: string;
  image: string;
  imageAlt: string;
  route: string;
  iconClass: string;
  category: string;
};
```

E a lista:

```ts
games: GameCard[] = [
  // jogos exibidos no catálogo
];
```

No HTML, os cards são renderizados com:

```html
*ngFor="let game of games; trackBy: trackByGameTitle"
```

Isso facilita a manutenção. Para adicionar ou alterar um jogo no catálogo, a pessoa precisa editar principalmente o array `games` em:

```bash
src/app/pages/games/games.component.ts
```

---

## 2. Carrossel de destaque no catálogo

Foi adicionada uma área de **Destaque** no topo do catálogo.

Essa área usa:

```ts
featuredGameIndex = 0;
get featuredGame(): GameCard;
changeFeaturedGame(direction: 'previous' | 'next'): void;
```

No HTML, as setas laterais chamam:

```html
(click)="changeFeaturedGame('previous')"
(click)="changeFeaturedGame('next')"
```

Esse destaque usa o mesmo array `games`, então qualquer jogo cadastrado no catálogo pode aparecer no carrossel.

---

## 3. Grid de catálogo

Abaixo do destaque, os jogos aparecem em grid.

Estrutura usada no HTML:

```html
<div class="games-grid">
  <a
    class="game-card-link"
    *ngFor="let game of games; trackBy: trackByGameTitle"
    [routerLink]="game.route"
  >
    <section class="game-card nes-container is-dark with-title">
      ...
    </section>
  </a>
</div>
```

Cada card mostra:

- categoria;
- imagem;
- ícone;
- título;
- descrição;
- botão visual “Jogar agora”.

---

## 4. Uso do NES.css

Foi utilizado o **NES.css** para dar visual retrô/arcade aos containers e botões.

Classes usadas com frequência:

```html
nes-container
is-dark
with-title
nes-btn
is-success
is-warning
```

Exemplo:

```html
<section class="arcade-game-header nes-container is-dark with-title">
  <p class="title">Quiz</p>
  ...
</section>
```

```html
<button class="nes-btn is-success" type="button">
  Jogar Novamente
</button>
```

---

## 5. Tema arcade compartilhado

Foi criado um CSS compartilhado para evitar repetir o mesmo estilo em todos os jogos.

Arquivo:

```bash
src/app/pages/games/styles/game-arcade-theme.css
```

Esse arquivo deve ser importado no CSS global do projeto:

```css
@import './app/pages/games/styles/game-arcade-theme.css';
```

Ele trabalha junto com o NES.css, que também precisa estar importado globalmente:

```css
@import 'nes.css/css/nes.min.css';
```

---

# Como funciona o tema compartilhado

O arquivo `game-arcade-theme.css` contém as classes base que devem ser usadas nas páginas internas dos jogos.

## Classe principal

```html
<main class="arcade-scope">
```

A classe `arcade-scope` define a área do jogo como uma área arcade. Ela aplica:

- fundo roxo com grade;
- cores principais do tema;
- variáveis CSS;
- espaçamento geral;
- cor de texto branca.

Variáveis principais:

```css
--arcade-bg: #34185F;
--arcade-primary: #D953A7;
--arcade-action: #BEFF76;
--arcade-highlight: #A4F3FF;
--arcade-dark: #16072f;
--arcade-panel: rgba(22, 7, 47, 0.94);
```

---

## Estrutura padrão de uma página de jogo

A estrutura padrão criada foi esta:

```html
<main class="arcade-scope">
  <div class="arcade-game-shell">
    <a class="nes-btn arcade-back-link" routerLink="/games">
      ◀ Voltar aos jogos
    </a>

    <section class="arcade-game-header nes-container is-dark with-title">
      <p class="title">Categoria</p>

      <h1 class="arcade-game-title">
        Nome do jogo
      </h1>

      <p class="arcade-game-subtitle">
        Descrição curta do jogo.
      </p>
    </section>

    <section class="arcade-game-panel nes-container is-dark with-title">
      <p class="title">Área do jogo</p>

      <div class="arcade-game-board nome-do-jogo-arcade-board">
        <!-- conteúdo específico do jogo -->
      </div>
    </section>
  </div>
</main>
```

---

## Classes compartilhadas mais importantes

| Classe | Função |
|---|---|
| `arcade-scope` | Ativa o tema arcade na página |
| `arcade-game-shell` | Centraliza o conteúdo e limita a largura |
| `arcade-back-link` | Botão/link de voltar ao catálogo |
| `arcade-game-header` | Cabeçalho padrão dos jogos |
| `arcade-game-title` | Título principal do jogo |
| `arcade-game-subtitle` | Descrição curta do jogo |
| `arcade-game-panel` | Container principal do jogo |
| `arcade-game-board` | Área onde a mecânica do jogo acontece |
| `arcade-game-status` | Área para pontuação, tempo, tentativas etc. |
| `arcade-score-card` | Card pequeno para status |
| `arcade-game-actions` | Área padrão para botões |
| `arcade-game-message` | Mensagem geral do jogo |
| `arcade-game-message--success` | Mensagem de sucesso |
| `arcade-game-message--error` | Mensagem de erro |
| `arcade-game-message--info` | Mensagem informativa |
| `arcade-input` | Input com visual arcade |
| `arcade-choice` | Opção clicável com visual arcade |

---

# Separação entre CSS compartilhado e CSS específico

A regra adotada foi:

```text
game-arcade-theme.css = visual geral reaproveitável
CSS/SCSS do componente = ajustes específicos daquele jogo
```

Exemplo:

```html
<div class="arcade-game-board quiz-arcade-board">
```

Nesse caso:

- `arcade-game-board` vem do tema compartilhado;
- `quiz-arcade-board` é específico do Quiz.

Para novos jogos, usar o mesmo padrão:

```html
<div class="arcade-game-board nome-do-jogo-arcade-board">
```

---

# Jogos atualizados

## 1. Quiz de Computação

Pasta:

```bash
src/app/pages/games/quiz
```

Arquivos:

```bash
quiz.component.ts
quiz.component.html
quiz.component.css
```

### O que foi feito

- O Quiz foi usado como jogo piloto para o tema arcade.
- A página foi envolvida por `arcade-scope`.
- Foi adicionado o botão “Voltar aos jogos”.
- O cabeçalho passou a usar `arcade-game-header`.
- O painel principal passou a usar `arcade-game-panel`.
- Pontuação e questão atual passaram a usar `arcade-score-card`.
- As alternativas passaram a usar `nes-btn`.
- O feedback correto/incorreto passou a usar `arcade-game-message`.
- O CSS antigo foi reduzido para manter apenas estilos específicos do Quiz.

### Classes específicas

```css
.quiz-arcade-board
.quiz-status
.progress
.progress-bar
.question
.options
.quiz-option
.feedback
.quiz-completed
.result-message
.restart-button
```

---

## 2. Jogo da Memória

Pasta:

```bash
src/app/pages/games/puzzles
```

Arquivos:

```bash
puzzles.component.ts
puzzles.component.html
puzzles.component.css
```

### O que foi feito

- A página recebeu o padrão `arcade-scope`.
- Foi adicionado botão de voltar.
- O jogo passou a usar cabeçalho e painel arcade.
- O status passou a mostrar tempo e quantidade de cartas.
- O botão “Novo Jogo” passou a usar `nes-btn is-success`.
- O modal de vitória foi estilizado com NES.css.
- A acessibilidade por teclado e leitores de tela foi mantida.
- O CSS ficou focado apenas em grid, cartas, animação e modal.

### Classes específicas

```css
.memory-arcade-board
.memory-status
.memory-board
.cards-grid
.card
.card-inner
.card-front
.card-back
.game-over-modal
.modal-content
```

### Observação

As imagens das cartas não devem usar `image-rendering: pixelated`, porque isso deixa fotos e ilustrações com aparência serrilhada. O estilo arcade fica nas bordas, fundo e painel, mas as imagens podem continuar em qualidade normal.

---

## 3. Desafio Lógico

Pasta:

```bash
src/app/pages/games/logic-challenge
```

Arquivos:

```bash
logic-challenge.component.ts
logic-challenge.component.html
logic-challenge.component.css
```

### O que foi feito

- O jogo foi adaptado para o padrão arcade.
- Foi mantido o uso do Angular CDK Drag and Drop.
- Pontuação, tentativas e eventos passaram a usar `arcade-score-card`.
- Os botões de mover eventos usam `nes-btn`.
- O botão “Verificar Ordem” usa `nes-btn is-success`.
- Os estados correto/incorreto foram adaptados para verde/rosa do tema.
- A acessibilidade com `aria-live`, `aria-label` e botões de movimento foi mantida.

### Classes específicas

```css
.logic-arcade-board
.logic-instruction
.timeline-container
.timeline-event
.event-card
.event-image
.event-info
.event-controls
.move-button
.completion-screen
```

---

## 4. Caça-palavras

Pasta:

```bash
src/app/pages/games/word-search
```

Arquivos:

```bash
word-search.component.ts
word-search.component.html
word-search.component.scss
```

### O que foi feito

- A página foi colocada no padrão arcade.
- Foi adicionado botão de voltar.
- O status mostra tempo e quantidade de palavras encontradas.
- A grade de letras foi estilizada com bordas e cores do tema.
- Letras selecionadas e palavras encontradas têm estados visuais próprios.
- A lista de palavras usa `nes-container`.
- O botão “Reiniciar Jogo” usa `nes-btn is-success`.
- O modal de vitória foi adaptado ao tema arcade.
- A navegação por teclado e leitores de tela foi mantida.

### Classes específicas

```scss
.word-search-arcade-board
.word-search-status
.word-search-layout
.grid-container
.grid
.row
.cell
.cell.selected
.cell.found
.word-list
.modal-overlay
.modal-content
```

### Observação

O SCSS do Caça-palavras recebeu comentários simples para facilitar manutenção.

---

## 5. Tabela Verdade

Pasta:

```bash
src/app/pages/games/truth-table
```

Arquivos:

```bash
truth-table.component.ts
truth-table.component.html
truth-table.component.scss
```

### O que foi feito

- A tela inicial, tabela, feedback e telas finais foram adaptadas ao tema arcade.
- O jogo mantém `FormsModule`, pois usa `[(ngModel)]`.
- O botão de começar, verificar, limpar, avançar nível e reiniciar usam `nes-btn`.
- A tabela possui scroll horizontal em telas pequenas.
- Linhas corretas e incorretas recebem destaque visual.
- Feedbacks usam classes específicas e o padrão `arcade-game-message`.

### Classes específicas

```scss
.truth-table-arcade-board
.start-screen
.game-area
.current-expression
.table-container
.truth-table
.output-select
.feedback
.curiosity-box
.level-completion
.game-completion
```

### Atenção

O `FormsModule` não deve ser removido deste componente, porque os selects dependem de `ngModel`.

---

## 6. Quiz de Matemática

Pasta:

```bash
src/app/pages/games/math-quiz
```

Arquivos:

```bash
math-quiz.component.ts
math-quiz.component.html
math-quiz.component.scss
```

### O que foi feito

- Aplicado o mesmo padrão do Quiz de Computação.
- Adicionado botão de voltar.
- Pontuação e questão atual usam `arcade-score-card`.
- Alternativas usam `nes-btn`.
- Feedback correto/incorreto usa `arcade-game-message`.
- CSS antigo foi reduzido para barra de progresso, pergunta, alternativas e resultado.

### Classes específicas

```scss
.math-quiz-arcade-board
.math-quiz-status
.progress
.progress-bar
.question
.options
.math-quiz-option
.feedback
.quiz-completed
.result-message
.restart-button
```

---

## 7. Quiz de História

Pasta:

```bash
src/app/pages/games/history-quiz
```

Arquivos:

```bash
history-quiz.component.ts
history-quiz.component.html
history-quiz.component.scss
```

### O que foi feito

- Aplicado o mesmo padrão do Quiz de Computação e do Quiz de Matemática.
- Adicionado botão de voltar.
- Pontuação e questão atual usam `arcade-score-card`.
- Alternativas usam `nes-btn`.
- Feedback correto/incorreto usa `arcade-game-message`.
- CSS específico segue praticamente o mesmo modelo do Math Quiz, mas com classes próprias.

### Classes específicas

```scss
.history-quiz-arcade-board
.history-quiz-status
.progress
.progress-bar
.question
.options
.history-quiz-option
.feedback
.quiz-completed
.result-message
.restart-button
```

---

## 8. MuseuDle

Pasta:

```bash
src/app/pages/games/museudle
```

Arquivos:

```bash
museudle.component.ts
museudle.component.html
museudle.component.css
```

### O que foi feito

- O MuseuDle recebeu o padrão arcade.
- Foi adicionado botão de voltar.
- O input, legenda, lista lateral, tabela de palpites e modal foram reestilizados.
- Os botões usam `nes-btn`.
- Os toasts gerados pelo script também foram adaptados ao tema.
- A estrutura de IDs foi preservada para não quebrar o JavaScript externo.

### Ponto mais importante

O MuseuDle depende de scripts externos:

```bash
assets/games/museudle/itens.js
assets/games/museudle/script.js
```

Por isso, os IDs usados no HTML não devem ser alterados sem revisar os scripts.

IDs importantes:

```html
available-items-list
guess-input
guess-datalist
submit-btn
guesses-grid
game-over-modal
modal-title
modal-message
countdown
saiba-mais-btn
close-modal-btn
modal-primary-content
modal-secondary-content
```

### Detalhe técnico

O componente usa:

```ts
encapsulation: ViewEncapsulation.None
```

Isso permite que estilos do componente alcancem elementos criados dinamicamente pelos scripts.

---

## 9. Puzzle de Linux

Pasta:

```bash
src/app/pages/games/linux-puzzle
```

Arquivos:

```bash
linux-puzzle.component.ts
linux-puzzle.component.html
linux-puzzle.component.css
```

### O que foi feito

Neste jogo, a alteração foi intencionalmente limitada.

Foi aplicado o tema arcade apenas na tela inicial, antes do desafio começar.

A área do jogo após clicar em “Começar Puzzle” foi mantida com o visual original.

### O que mudou na tela inicial

- Adicionado `arcade-scope`.
- Adicionado botão “Voltar aos jogos”.
- Criado cabeçalho arcade.
- Criado painel inicial arcade.
- O botão “Começar Puzzle” usa `nes-btn is-success`.
- O atalho `Alt + 't'` foi mantido.

### Ponto mais importante

Não aplicar o tema compartilhado na área depois que `gameStarted` vira `true`, pois ela deve continuar com o visual original do Puzzle Linux.

Estrutura usada:

```html
<main class="arcade-scope linux-puzzle-start" *ngIf="!gameStarted">
  ...
</main>

<div class="puzzle-container" *ngIf="gameStarted">
  ...
</div>
```

---

# Jogo presente, mas não padronizado neste ciclo

## Computing Dungeons

Pasta:

```bash
src/app/pages/games/computing-dungeons
```

Este jogo está presente na pasta `games` e também aparece no catálogo, mas não foi padronizado com o tema compartilhado neste ciclo.

Ele possui estrutura própria e carrega script externo:

```bash
assets/games/computing-dungeons/main.js
```

Antes de aplicar o tema arcade nele, revisar com cuidado:

- IDs usados pelo script;
- menus internos;
- modais;
- seleção de personagem;
- tela de jogo;
- responsividade em celular.

---

# Padrão para continuar em novos jogos

Para aplicar o padrão arcade em um novo jogo, seguir estes passos.

## 1. Importar RouterModule

No componente TypeScript:

```ts
import { RouterModule } from '@angular/router';
```

Adicionar em `imports`:

```ts
imports: [CommonModule, RouterModule]
```

Se o componente já usar outros módulos, manter todos:

```ts
imports: [CommonModule, FormsModule, RouterModule]
```

ou:

```ts
imports: [CommonModule, RouterModule, ReactiveFormsModule]
```

---

## 2. Usar a estrutura base no HTML

```html
<main class="arcade-scope">
  <div class="arcade-game-shell">
    <a class="nes-btn arcade-back-link" routerLink="/games">
      ◀ Voltar aos jogos
    </a>

    <section class="arcade-game-header nes-container is-dark with-title">
      <p class="title">Categoria</p>
      <h1 class="arcade-game-title">Nome do Jogo</h1>
      <p class="arcade-game-subtitle">Descrição do jogo.</p>
    </section>

    <section class="arcade-game-panel nes-container is-dark with-title">
      <p class="title">Área do jogo</p>

      <div class="arcade-game-board nome-do-jogo-arcade-board">
        <!-- conteúdo específico -->
      </div>
    </section>
  </div>
</main>
```

---

## 3. Usar cards de status quando necessário

```html
<div class="arcade-game-status">
  <div class="arcade-score-card">
    Pontuação
    <strong>{{ score }}</strong>
  </div>

  <div class="arcade-score-card">
    Tentativas
    <strong>{{ attempts }}</strong>
  </div>
</div>
```

---

## 4. Usar botões NES.css

```html
<button class="nes-btn is-success" type="button">
  Confirmar
</button>
```

```html
<button class="nes-btn is-warning" type="button">
  Limpar
</button>
```

Sempre colocar:

```html
type="button"
```

para evitar comportamento indesejado em formulários.

---

## 5. Usar mensagens compartilhadas

```html
<div class="arcade-game-message arcade-game-message--success">
  Ação concluída com sucesso!
</div>
```

```html
<div class="arcade-game-message arcade-game-message--error">
  Resposta incorreta.
</div>
```

```html
<div class="arcade-game-message arcade-game-message--info">
  Informação importante.
</div>
```

---

## 6. Manter o CSS específico pequeno

O CSS/SCSS do jogo deve cuidar apenas da mecânica própria da página.

Exemplos:

```text
Quiz: barra de progresso e alternativas
Memória: cartas e animação de virar
Caça-palavras: grade e células
Tabela Verdade: tabela e selects
MuseuDle: elementos gerados por script
```

Evitar repetir no CSS do componente:

```text
fundo da página
container central
cabeçalho geral
painel principal
cards de status
mensagens gerais
responsividade base
```

Essas partes pertencem ao:

```bash
src/app/pages/games/styles/game-arcade-theme.css
```

---

# Imagens dos jogos no catálogo

As imagens usadas no catálogo seguem o padrão:

```bash
public/images/games/nome-da-imagem.png
```

Exemplos cadastrados:

```bash
public/images/games/quiz.png
public/images/games/memory-game.png
public/images/games/logic-challenge.png
public/images/games/word-search.png
public/images/games/truth-table.png
public/images/games/math-quiz.png
public/images/games/history-quiz.png
public/images/games/computing-dungeons.png
public/images/games/museudle.png
public/images/games/linux-puzzle.png
```

Para adicionar outro jogo ao catálogo, criar a imagem e cadastrar no array `games`.

---

# 🖱️ Cursor arcade

Foi usado um cursor personalizado para áreas arcade.

A lógica é:

- no catálogo, o componente adiciona a classe `arcade-games-page` no `body`;
- nas páginas internas, o escopo é controlado por `arcade-scope`.

No `games.component.ts`:

```ts
ngOnInit(): void {
  document.body.classList.add('arcade-games-page');
}

ngOnDestroy(): void {
  document.body.classList.remove('arcade-games-page');
}
```

O CSS global deve limitar o cursor ao catálogo e às páginas arcade, evitando afetar o restante do site.

---

# Rotas e pontos de atenção

O catálogo usa `routerLink` com os caminhos definidos no array `games`.

Exemplos:

```ts
route: './quiz'
route: './puzzles'
route: './logic-challenge'
route: './word-search'
route: './truth-table'
route: './math-quiz'
route: './history-quiz'
route: './museudle'
route: './linux-puzzle'
```

Ao adicionar ou alterar jogos, conferir também:

```bash
src/app/pages/games/games-routing.module.ts
```

## Atenção encontrada no snapshot enviado

No snapshot analisado, o catálogo contém cards para:

```text
Caça Palavras
Computing Dungeons
MuseuDle
```

mas o arquivo `games-routing.module.ts` precisa ser conferido para garantir que as rotas desses jogos estejam registradas corretamente.

Rotas registradas no arquivo analisado:

```text
logic-challenge
puzzles
quiz
linux-puzzle
truth-table
math-quiz
history-quiz
```

Antes de finalizar uma próxima entrega, conferir se todas as rotas usadas no catálogo existem no roteamento.

---

# ✅ Checklist para testar após alterações

Depois de alterar qualquer jogo, executar:

```bash
ng serve
```

Acessar:

```bash
http://localhost:4200/games
```

Testar:

```text
1. O catálogo abre normalmente.
2. O carrossel de destaque funciona.
3. O card do jogo leva para a rota correta.
4. O botão “Voltar aos jogos” funciona.
5. O visual arcade aparece somente onde deveria.
6. A lógica original do jogo continua funcionando.
7. Botões, inputs e mensagens continuam legíveis.
8. O layout funciona em tela menor.
9. Não há erros no console do navegador.
10. O cursor arcade não afeta outras páginas do site.
```

---

# Fluxo Git recomendado

Antes de começar uma nova alteração:

```bash
git status
```

Se estiver tudo limpo:

```bash
git checkout main
git pull origin main
git checkout feature/games-arcade-page
git merge main
```

Depois de alterar e testar:

```bash
git add .
git commit -m "feat: descrição da alteração"
git push
```

Se a branch já estiver vinculada ao remoto, `git push` envia para a própria branch.

Para conferir o vínculo:

```bash
git branch -vv
```

---

# 📌 Resumo final

O desenvolvimento deixou a área de jogos com um padrão visual mais consistente e reutilizável.

Principais resultados:

```text
Catálogo arcade com carrossel de destaque.
Cards dinâmicos gerados por array no TypeScript.
Imagens e categorias cadastradas para cada jogo.
NES.css aplicado nos containers e botões.
Tema compartilhado criado em game-arcade-theme.css.
Quiz usado como jogo piloto.
Padrão aplicado em vários jogos internos.
CSS individual reduzido para estilos específicos.
MuseuDle preservando IDs e scripts externos.
Puzzle Linux com alteração limitada à tela inicial.
Documentação preparada para continuidade do desenvolvimento.
```

A próxima pessoa que for continuar deve seguir a mesma separação:

```text
Tema compartilhado para estrutura geral.
CSS do componente apenas para lógica visual específica.
HTML com arcade-scope, arcade-game-shell, arcade-game-header e arcade-game-panel.
Botões com nes-btn.
Rotas conferidas no games-routing.module.ts.
```
