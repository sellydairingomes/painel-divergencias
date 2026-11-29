# Painel de Divergências: documentação técnica

Site de uma página só que mostra as senhas de recebimento com divergência **comercial** e/ou **tributária**, com foco no que ainda está **em aberto**. Versão de 27/11/2026. Desenvolvido por Selly Dairin.

## 1. Visão geral

- **Um único arquivo:** `index.html` (HTML, CSS e JavaScript juntos, sem framework e sem servidor).
- **Os dados não saem do navegador.** Cada pessoa carrega a base do dia (arquivo exportado do sistema) e o painel é calculado na hora. Nada é gravado em servidor.
- **O que é guardado:** apenas o mapa de categorias por fornecedor, no `localStorage` do navegador (chave `divCatMap`).
- **Hospedagem:** qualquer serviço que publique arquivos estáticos (hoje, Vercel via repositório no GitHub).

### Bibliotecas externas (carregadas da internet)

| Biblioteca | Uso | Origem |
|---|---|---|
| SheetJS (xlsx 0.18.5) | Ler arquivos .xlsx e .xls binários | cdnjs.cloudflare.com |
| html-to-image 1.11.13 | Botão "Capturar tela" | cdn.jsdelivr.net |
| Fontes Inter e Space Grotesk | Aparência | fonts.googleapis.com |

Sem internet, o painel funciona com a base .xls do Continuum (que é uma tabela HTML), com CSV e TXT. Só a leitura de .xlsx e a captura de tela dependem das bibliotecas.

## 2. Estrutura do arquivo

1. **`<head>`**: título, scripts das bibliotecas e fontes.
2. **`<style>`**: as cores ficam como variáveis em `:root` (`--bg`, `--fg`, `--accent`, `--com`, `--trib`, `--open`, `--ok`...), com valores para o tema claro e para o escuro (`prefers-color-scheme`). Mudar a aparência é mudar essas variáveis.
3. **Marcação (HTML)**: cabeçalho (logo, título, botões), abas e uma `<section data-view="...">` por aba: `painel`, `cats`, `base`, `ia`, `como`. Mais a janela de captura (`#capModal`) e o rodapé com a assinatura (`footer.mark`).
4. **`<script>`**: toda a lógica, em ordem: utilitários, leitura de arquivo, categorias, cálculos, renderização, eventos, Perguntar, captura de tela e a inicialização no final (`state.rows = []; prepare(); render();`).

A logo é uma imagem embutida em texto (base64) na tag `<img class="logo">`; por isso essa linha é muito longa. Para trocar, substitua o `src` por outra imagem em base64 ou por um arquivo ao lado do `index.html` (por exemplo `src="logo.png"`).

## 3. Fluxo dos dados

```
arquivo (.xls/.xlsx/.csv/.txt)
  -> handleFile -> readAny (decodifica e lê as linhas)
  -> detect (reconhece as colunas pelo nome)  [showMapping se faltar coluna obrigatória]
  -> buildRows (cria 1 linha por senha e remove duplicadas idênticas)
  -> prepare (agrupa fornecedores, marca o "último registro", calcula tempos)
  -> render (KPIs, pendências, rankings, tabelas)
```

### Colunas esperadas (constante `FIELDS`)

Obrigatórias: `SENHA`, `FORNECEDOR`, `INI DIV COM`, `FIM DIV COM`, `INI DIV TRIB`, `FIM DIV TRIB`. Opcionais: `CARGA`, `STATUS`, `NF`, `VALOR NF`, `CATEGORIA`. Cada campo tem uma lista de nomes aceitos; para aceitar outro nome de coluna, adicione-o na lista do campo.

O arquivo `.xls` do Continuum é, na verdade, uma tabela HTML; `htmlTable()` a lê com `DOMParser`. Arquivos de texto passam por `decodeBuf` (UTF-8, com plano B em windows-1252), `detectDelim` e `splitLine` (aceita aspas).

## 4. Modelo de dados

Cada linha (`mk()`):

```js
{ senha, carga, forn, key, cat, status, nf, valor,
  com:  { ini, fim, h, open, eh, th },   // divergência comercial (ou null)
  trib: { ini, fim, h, open, eh, th },   // divergência tributária (ou null)
  start }                                // início mais antigo entre as duas
```

- `ini`/`fim`: datas de início e de fim da divergência.
- `h`: horas entre início e fim (só se resolvida).
- `open`: `true` quando existe início e não existe fim.
- `eh`: horas decorridas até o **último registro da base** (`state.ref`), só para as em aberto.
- `th`: o tempo usado nos rankings = `eh` se em aberto, `h` se resolvida.

## 5. Regras de negócio

- **Em aberto**: tem data de início e não tem data de fim. **Resolvida**: tem início e fim.
- **Referência de tempo**: `state.ref` é a data/hora mais recente encontrada na base. O tempo de uma divergência em aberto é contado até ela, e não até "agora", para o resultado não mudar conforme o dia em que se abre o arquivo.
- **Top 10 fornecedores com mais divergências** (`topSuppliers`): conta cada divergência comercial e cada tributária; desempata por mais abertas e por nome.
- **Top 10 por maior tempo de resolução** (`topGroups`): média de `th` por fornecedor (ou por categoria, na aba Categorias), separado em comercial e tributária. As em aberto entram com o tempo decorrido.
- **Nomes de fornecedor** (`supKey`, `buildGroups`): normaliza acentos, caixa, pontuação e sufixos (LTDA, S.A., IND, COM...) e junta nomes por prefixo ("AMBEV" e "AMBEV S.A"). O filtro "Agrupar nomes parecidos" liga e desliga isso.
- **Filtro de período**: usa `start`, o início mais antigo da senha.
- **Categorias**: vêm de um TXT com as colunas `FORNECEDOR` e `COMPRADOR` (o comprador é a categoria, ex.: "DPH 1"). Se um fornecedor tem mais de um comprador, vale o mais frequente (`mostFreq`). Ajustes manuais na lista da aba Categorias têm prioridade. `catOf(r)` resolve a categoria de uma linha.

## 6. Principais funções

| Grupo | Funções |
|---|---|
| Utilitários | `esc`, `norm`, `fmtDT`, `fmtNum`, `fmtH`, `toDate`, `toNum` |
| Leitura | `htmlTable`, `decodeBuf`, `splitLine`, `detectDelim`, `readAoa`, `readAny`, `detect`, `buildRows`, `handleFile`, `load` |
| Fornecedores | `supKey`, `buildGroups`, `gkey` |
| Categorias | `loadCats`, `saveCats`, `indexCats`, `mapCat`, `catOf`, `importCatBase`, `renderCatTab` |
| Cálculo | `prepare`, `filtered`, `topSuppliers`, `topGroups`, `openTypes`, `counts` |
| Tela | `render`, `renderKpis`, `renderPend`, `renderSup`, `renderGroups`, `renderTable`, `renderCatBoards`, `renderCatWarn`, `goTab` |
| Perguntar | `answerQ`, `answerRow`, `findSenha`, `aiAsk` |
| Captura | `capRun`, `capSave`, `capCopy`, `capClose` |

`render()` redesenha tudo a partir de `state`; sempre que algo mudar (filtro, base, categoria), altere `state` e chame `render()`.

## 7. Aba Perguntar (sem IA)

A resposta é montada no próprio navegador por regras simples (`answerQ`):

1. Extrai da pergunta os números com 3 ou mais dígitos (a senha). Zeros à esquerda são ignorados.
2. Detecta a intenção por palavras: **tempo** (maior, tempo, demora, aberto...) e **motivo/tipo** (motivo, tipo, comercial, tributária...). Se não achar nenhuma, responde as duas.
3. Busca a senha na base e monta o texto com o maior tempo, a situação e o tipo.
4. Sem número de senha: se a pergunta pedir "divergência em aberto mais antiga", responde isso; senão pede o número.

A base só informa o **tipo** da divergência e as datas, não o motivo detalhado, e a resposta deixa isso claro. Para entender novas frases, ajuste as expressões regulares no início de `answerQ`.

## 8. Captura de tela

`capRun()` usa `htmlToImage.toBlob()` no elemento `.wrap` (cabeçalho, abas, aba aberta e rodapé). Detalhes importantes:

- Elementos com `data-nocap` (botão, janela de prévia) ficam fora da imagem.
- Tabelas largas ganham a largura necessária durante a captura (classe `capturing`).
- A margem automática da página é zerada com `style: { margin: '0' }`.
- Fontes não são embutidas (`skipFonts: true`), então a imagem pode usar uma fonte parecida.
- Salvar usa um link de download; "Copiar" usa `navigator.clipboard.write` (depende de o navegador permitir).

## 9. Como personalizar

| Quero... | Onde mexer |
|---|---|
| Trocar cores | Variáveis em `:root` (e as duas cópias para o tema escuro) |
| Trocar a logo | `src` da tag `<img class="logo">` |
| Trocar a assinatura | Texto dentro de `<footer class="mark">` |
| Mudar o tamanho do top 10 | `slice(0,10)` em `topSuppliers` e `topGroups` |
| Linhas por vez na Base detalhada | `state.shown` (100) e o botão "Mostrar mais 100" |
| Aceitar outro nome de coluna | Lista de nomes de cada campo em `FIELDS` |
| Mudar textos da aba Como usar | `<section data-view="como">` |

## 10. Publicação e atualização

1. O arquivo `index.html` fica na raiz de um repositório no GitHub.
2. A Vercel importa o repositório e publica sozinha (sem comando de build, sem configuração).
3. **Atualizar:** substituir o `index.html` no GitHub (Adicionar arquivo, Carregar arquivos, Confirmar alterações). A Vercel republica e o link não muda.

O link é público. Os dados não ficam no site, mas qualquer pessoa com o endereço abre a ferramenta. Para restringir o acesso é preciso usar a infraestrutura da empresa (intranet) ou recursos de proteção do serviço de hospedagem.

## 11. Limitações conhecidas

- A base do dia não é guardada: ao fechar a página, é preciso carregar de novo.
- As categorias ficam só no navegador de cada pessoa (não são compartilhadas).
- O painel depende dos nomes das colunas; mudanças no formato da exportação podem exigir ajuste em `FIELDS`.
- A aba Perguntar entende perguntas simples com o número da senha; não é uma IA.
- Não há testes automatizados no projeto. Foi validado manualmente com as bases reais de 08 e 09/11/2026 e com testes de navegador (Playwright) durante o desenvolvimento.
