# Guia do modelo PGCR

Este guia descreve o visual e o comportamento da página *PGCR | Apresentação do curso*, versão de 16/12/2026. Use-o para criar páginas novas no mesmo modelo. O arquivo [`modelo/index.html`](modelo/index.html) é o ponto de partida. O arquivo [`exemplo/index.html`](exemplo/index.html) é a página original completa, para consulta.

## Estrutura do arquivo

- Uma página é um único arquivo `index.html` com CSS em `<style>` e JavaScript em `<script>` no fim do `<body>`. Não use framework, biblioteca de componentes nem build.
- A única dependência externa é a fonte Instrument Sans, do Google Fonts, nos pesos 400, 500, 600 e 700.
- Imagens ficam na mesma pasta, em `.webp` ou `.svg`, sempre com `width`, `height` e `alt`. Imagem decorativa leva `alt=""`.
- A primeira linha do `<head>` depois do `<meta charset>` é o `viewport`. O `<html>` leva `lang="pt-BR"`.
- Logo no início do `<head>`, o script `document.documentElement.classList.add('js')` marca que o JavaScript está ativo. As animações de entrada só escondem o conteúdo quando essa classe existe. Sem JavaScript, tudo aparece.

## Cores

Todas as cores ficam como variáveis em `:root`. Não escreva um valor novo no meio do CSS quando existir uma variável para ele.

| Variável | Valor | Uso |
| --- | --- | --- |
| `--bg` | `#061a3a` | Fundo das faixas escuras e da página |
| `--bg2` | `#04122a` | Faixa escura mais funda |
| `--card` | `#0b2a55` | Cartões e botões sobre fundo escuro |
| `--line` | `#22406c` | Bordas sobre fundo escuro |
| `--text` | `#f7f9fc` | Texto sobre fundo escuro |
| `--muted` | `#d6ddea` | Texto secundário sobre fundo escuro |
| `--dim` | `#8ea5c4` | Legendas e notas sobre fundo escuro |
| `--red` | `#a3243b` | Destaque: seta do botão, ponto de status, barra de leitura |
| `--red-d` | `#8e1f33` | Destaque sobre fundo claro: rótulos, títulos de cartão, ícones |
| `--sky` | `#b7c8de` | Palavra em destaque no título e rótulos sobre fundo escuro |
| `--sky2` | `#dde3ee` | Botão ativo e números em círculo |
| `--light` | `#ffffff` | Faixa clara |
| `--light2` | `#eef3fa` | Faixa clara alternativa |
| `--navy` | `#0b2a55` | Texto e títulos sobre fundo claro |
| `--soft` | `#4a5c78` | Texto secundário sobre fundo claro |
| `--lline` | `#d6ddea` | Bordas sobre fundo claro |

A paleta é azul-marinho, vermelho e branco. O vermelho marca ação e destaque, em pouca área. A sigla no topo usa `#e90012` na segunda metade, como no logo.

## Tipografia

- Uma família só: Instrument Sans. Títulos em peso 600, com `letter-spacing:-.02em`. Texto corrido em 400. Rótulos e botões em 600 ou 700.
- Tamanhos fluidos com `clamp()`: título da abertura `clamp(42px,6.2vw,86px)`, título de seção `clamp(30px,4.4vw,54px)`, frase de virada `clamp(42px,8vw,124px)`.
- Corpo com 17px no computador e 16px abaixo de 560px, altura de linha 1.55.
- Rótulo acima do título (classe `eyebrow`): 14px, peso 600, com um ícone SVG de 18px em traço.
- Marcador de parte (classe `part-tag`): caixa alta, 12,5px, com o número num círculo vermelho.

## Ritmo das faixas

A página alterna faixas escuras e claras. Duas faixas claras podem vir em sequência se uma usar `lt` (branco) e a outra `lt2` (azul muito claro). Nunca ponha duas faixas escuras iguais lado a lado sem uma mudança de fundo.

Sequência do exemplo, de cima para baixo: abertura escura, duas faixas claras, frase de virada escura, faixa clara, seção presa à rolagem escura, faixa clara, história presa à rolagem escura, percurso claro, faixa clara, avaliação escura, carrossel escuro, princípios escuros, equipe clara, faixa clara, fechamento escuro, perguntas claras, rodapé.

Espaçamento vertical das seções: `padding:clamp(70px,9vw,120px) 0`. Conteúdo com largura máxima de 1180px (`--wrap`) e margem lateral `clamp(18px,5vw,80px)` (`--pad`).

## Componentes

Cada linha aponta a classe usada no modelo ou no exemplo.

| Componente | Classe | Onde aparece | Regras |
| --- | --- | --- | --- |
| Topo fixo | `.topbar` | Modelo e exemplo | Transparente sobre a abertura. Ganha fundo escuro com desfoque e mostra o botão pequeno depois que a abertura sai da tela. Barra de leitura vermelha de 2px na base. |
| Menu em folha | `.sheet` | Modelo e exemplo | Substitui os links abaixo de 1100px (1260px no exemplo). Fecha com Esc e ao tocar num link. |
| Roteiro numerado | `.rail` | Exemplo | Círculos com o número de cada parte, à direita. Some abaixo de 1100px. Setas do teclado mudam de parte. |
| Abertura | `.hero` | Modelo e exemplo | Altura da tela. Duas colunas: texto à esquerda, cartão de destaque à direita, inclinado em 3D. Abaixo, uma faixa de palavras em movimento contínuo. |
| Título por palavra | `#h1` | Modelo e exemplo | Cada palavra sobe de dentro de uma máscara. A palavra principal fica em `--sky`. |
| Bloco "Para quem" | `.forwho` | Modelo e exemplo | Entre duas linhas finas, logo acima dos botões. |
| Status | `.status` | Modelo e exemplo | Ponto vermelho pulsando e uma frase sobre a situação real (turma, vagas, prazo). |
| Botão principal | `.cta` | Modelo e exemplo | Pílula branca com seta num círculo vermelho. A seta gira 45° ao passar o mouse. Versão `.dark` para fundo claro, `.sm` para o topo. |
| Botão secundário | `.ghost` | Modelo e exemplo | Pílula com borda fina, sem preenchimento. |
| Texto em duas colunas | `.two` (modelo), `.why-grid` (exemplo) | Faixas claras | Um parágrafo entra pela esquerda e o outro pela direita. |
| Cartões | `.pcard`, `.tc` | Faixas claras | Fundo branco ou `--light2`, borda `--lline`, raio 18px, sombra longa e suave. Rótulo pequeno em `--red-d` acima do título. |
| Frase de virada | `.punch` | Modelo e exemplo | Tela cheia escura com uma frase grande que aparece letra por letra e duas esferas flutuando. |
| Comparação arrastável | `#ba` | Exemplo | Mesma situação com e sem protocolo. A rolagem ou o arrasto move a divisória. |
| História presa | `#story` | Exemplo | A seção fica parada enquanto as frases acendem palavra por palavra. |
| Percurso com menu lateral | `.learn` | Exemplo | Menu fixo à esquerda marca o item visível. Cada nível tem um quadro com linhas, barras e etiquetas. |
| Carrossel em leque | `.deck` | Modelo e exemplo | Cartões em 3D. Setas, teclado, arrasto e botão Pausar. Gira sozinho a cada 4,6s enquanto visível, e para quando a pessoa interage. |
| Equipe | `.people` | Exemplo | Cartões com foto quadrada de 140px, nome, papel em `--red-d` e duas frases. |
| Perguntas frequentes | `.faq` | Modelo e exemplo | Título fixo à esquerda, perguntas à direita. O sinal + gira para virar ×. A resposta abre com transição de altura. |
| Fechamento | `.final` | Modelo e exemplo | Tela cheia escura com pontos de luz subindo, pergunta grande e o botão principal. |
| Rodapé | `footer` | Modelo e exemplo | Fundo `#030d1f`, texto centralizado, logo quando houver, créditos e o limite do conteúdo da página. |

## Movimento

- Entradas ao rolar usam `IntersectionObserver` e os atributos `data-reveal` (com os valores `left`, `right`, `up`, `blur`), `data-kids` (filhos em sequência), `data-fade` (título que escurece) e `data-split` (frase letra por letra).
- Curva de animação padrão: `cubic-bezier(.2,.8,.2,1)`, com duração entre 0,8s e 1,2s.
- Animações contínuas ficam restritas ao fundo: feixes de luz na abertura, faixa de palavras, esferas e pontos de luz.
- Decisões de 15/12/2026 que valem para páginas novas: sem brilho que atravessa cartões e botões, sem borda com brilho girando, sem linha de luz ao entrar na seção, e menos degradê. A cor fica em azul, vermelho e branco chapados.
- Com `prefers-reduced-motion: reduce`, todo o conteúdo aparece parado, o carrossel não gira sozinho e o botão Pausar some.

## Acessibilidade

- Link "Ir para o conteúdo" no início do `<body>`, visível só com foco.
- Foco visível em links e botões: contorno de 3px em `#4b8fd6`, ou em `--red-d` sobre fundo claro.
- Alvos de toque com pelo menos 44px de altura.
- Texto dividido para animação mantém a versão inteira para leitor de tela (`aria-label` ou um `span.sr`), e as partes ficam com `aria-hidden="true"`.
- Botões que abrem e fecham usam `aria-expanded`. Botões de alternância usam `aria-pressed`.
- O carrossel tem `role="region"`, `aria-roledescription="carrossel"` e anuncia a posição só depois que a pessoa usa as setas.
- Elementos decorativos levam `aria-hidden="true"`.
- Nenhuma rolagem horizontal entre 320px e 1440px de largura.

## Telas menores

| Largura | O que muda |
| --- | --- |
| até 1100px | Links do topo viram o botão Menu. O roteiro numerado some. |
| até 900px | Abertura, textos em duas colunas, grades de cartões e perguntas passam para uma coluna. O cartão da abertura perde a inclinação. |
| até 600px | As entradas laterais andam menos (46px em vez de 120px). |
| até 560px | Corpo em 16px. O carrossel ganha mais altura. |

## Texto

- Português do Brasil, frases curtas e diretas. Um título diz o assunto da seção, sem trocadilho.
- O status descreve a situação real. Se não houver turma, diga isso.
- Não prometa resultado. Nas perguntas frequentes do exemplo, a resposta para "o curso garante que os comportamentos vão parar?" é "Não. Nenhum curso garante isso."
- Diga o que um cadastro ou certificado não faz, quando houver risco de a pessoa entender mais do que ele oferece.
- Cite as referências com autor, ano e título.
- Não publique dados de pacientes, instruções de procedimentos físicos nem fotos de pessoas sem autorização delas.

## Antes de entregar uma página nova

1. Todas as cores vêm das variáveis de `:root`.
2. A página alterna faixas escuras e claras.
3. Nenhum texto entre colchetes do modelo sobrou.
4. A página abre sem erro no console.
5. Não há rolagem horizontal em 390px nem em 1366px.
6. Com movimento reduzido, todo o conteúdo aparece.
7. Tab percorre links e botões em ordem, com foco visível.
8. Toda imagem tem `alt`, `width` e `height`.
