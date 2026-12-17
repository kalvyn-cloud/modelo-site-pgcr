# modelo-site-pgcr

Modelo visual da página *PGCR | Apresentação do curso* (versão de 16/12/2026), organizado para que um assistente, como o ChatGPT, crie páginas novas com o mesmo visual.

| Arquivo | Conteúdo |
| --- | --- |
| [GUIA.md](GUIA.md) | Cores, fonte, ritmo das faixas, componentes, movimento, acessibilidade, telas menores, regras de texto e a lista de conferência |
| [AGENTS.md](AGENTS.md) | Instruções curtas para assistentes de código |
| [modelo/index.html](modelo/index.html) | Página base com o visual completo e o conteúdo entre colchetes, pronta para copiar e preencher |
| [exemplo/index.html](exemplo/index.html) | A página original do PGCR, para consulta. As fotos da equipe foram trocadas por uma imagem ilustrativa. |

Para ver as páginas, baixe a pasta e abra o `index.html` no navegador.

## Como usar com o ChatGPT

O ChatGPT não guarda o modelo de uma conversa para outra. Ele precisa ler estes arquivos a cada trabalho. Há três caminhos, do mais estável para o mais simples.

### 1. Projeto do ChatGPT com os arquivos

Crie um projeto no ChatGPT e anexe `GUIA.md`, `AGENTS.md` e `modelo/index.html` aos arquivos do projeto. Nas instruções do projeto, cole o texto abaixo. Toda conversa dentro do projeto vai partir desses arquivos.

```text
Você cria páginas no modelo do PGCR. Antes de escrever código, leia GUIA.md e AGENTS.md. Comece sempre por uma cópia de modelo/index.html, mantenha o CSS, as classes e o script, e troque só o conteúdo. Entregue um único index.html. Use apenas as informações que eu fornecer; o que faltar fica entre colchetes. No fim, confira a lista "Antes de entregar uma página nova" do GUIA.md e diga o que ficou pendente.
```

Quando o modelo mudar aqui, troque os arquivos anexados no projeto.

### 2. Conector do GitHub

Conecte o GitHub ao ChatGPT e autorize este repositório. O conector só lê os arquivos. Depois, peça na conversa: "Leia GUIA.md, AGENTS.md e modelo/index.html do repositório kalvyn-cloud/modelo-site-pgcr e crie uma página para [assunto]". O passo a passo oficial está em [Connecting GitHub to ChatGPT](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt).

### 3. Links diretos

Como o repositório é público, dá para colar os links dos arquivos na conversa. Esse caminho depende de o ChatGPT conseguir abrir links naquele momento.

- https://raw.githubusercontent.com/kalvyn-cloud/modelo-site-pgcr/main/GUIA.md
- https://raw.githubusercontent.com/kalvyn-cloud/modelo-site-pgcr/main/AGENTS.md
- https://raw.githubusercontent.com/kalvyn-cloud/modelo-site-pgcr/main/modelo/index.html

## O que fica fora

- Fotos de pessoas. O exemplo usa uma imagem ilustrativa no lugar das fotos da equipe.
- A página publicada não se atualiza a partir daqui, e este repositório também não acompanha mudanças nela. Se uma das duas mudar, a outra precisa ser atualizada à parte.
