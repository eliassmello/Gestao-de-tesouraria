# SCT — Sistema de Controle de Tesouraria

Aplicativo **HTML único** (`sct_index.html`) para a tesouraria de igrejas/entidades: contribuições, despesas, saldos, **orçamento**, **conciliação bancária** (importação de extrato Excel/PDF), relatórios e **fechamento mensal**. Roda 100% no navegador, sem instalação e sem servidor — os dados ficam **no próprio dispositivo**.

É um porte modernizado do antigo sistema Clipper de tesouraria (`sct.prg`), preservando seus mecanismos (a chave `GLOBAL`, o motor de fórmulas e o fechamento de saldos) e acrescentando recursos atuais.

> ⚠️ **Privacidade (LGPD):** o app guarda nomes de contribuintes (dado pessoal). **Não publique seus dados reais** — o repositório versiona apenas o app. Faça backups com o `.sctbak` **criptografado**.

---

## Como usar

- **Abrir:** baixe `sct_index.html` e dê duplo-clique, **ou** sirva a pasta por HTTP (`python -m http.server` → `http://localhost:8000/sct_index.html`).
- **Dados:** ficam salvos na **memória do navegador (IndexedDB)** automaticamente a cada alteração — ao atualizar a página, tudo continua lá.
- **Backup:** na aba *Backup / Dados* gere o **arquivo único** `sct-dados.json` ou um **backup criptografado** `.sctbak` (com senha).
- **Começar do zero (modelo para outra igreja):** *Backup / Dados → Zerar dados* apaga lançamentos e contribuintes, mantendo o plano de contas e as configurações.

No cabeçalho ficam sempre: **Mês de trabalho** (que comanda as telas), selo **🔒 fechado**, **🔄 Fechar mês** e **📂 Carregar**.

---

## A chave GLOBAL

Cada lançamento é identificado por uma **chave de 15 caracteres** que concentra, em posições fixas:

```
  C   A02   10/91   DIZ   401
 Tipo Contrib Mês  Espécie Conta
 [1] [2-4]  [5-9] [10-12][13-15]
```

| Pos | Campo | Significado |
|----:|-------|-------------|
| 1 | **Tipo** | natureza do lançamento (C receita, D despesa, E saldo anterior, S saldo, B bens, X extra, …) |
| 2–4 | **Contribuinte** | código de quem contribuiu (`---` se não se aplica) |
| 5–9 | **Mês** | competência `mm/aa` |
| 10–12 | **Espécie** | subtipo (dízimo, oferta…) |
| 13–15 | **Conta** | conta do plano de contas |

Tabelas: **Movimento** (lançamentos), **Contribuintes** (código + nome) e **Plano de contas**. Cada lançamento também tem um **id único** e um campo **CONTRIB** (código do contribuinte, formato `A001`).

---

## Fórmulas (`+VC`, `+VB`, …)

Calculam saldos e totais. Sintaxe: tokens `SXN|SXN|…` (barra final obrigatória), cada um com **Sinal** + **Escopo** + **Alvo**:

| Sinal | | Escopo | Soma | Alvo |
|:--:|--|:--:|---|---|
| `+ - * /` | | `V` | valor por **tipo** no mês | letra do tipo |
| | | `C` | valor por **conta** no mês | código da conta |
| | | `v` / `c` | saldo orçado por tipo / conta (plano) | letra / código |
| | | `$` | valor fixo | número |

> Em `VC`, o `V` é o escopo (*por tipo*) e `C` é o tipo. Em `C553`, o `C` é o escopo (*por conta*) e `553` a conta. Maiúsculas leem o movimento; minúsculas, o plano.

Exemplos: `+VC|` receitas · `+VD|` despesas · `+VB|` bens · `+VD|-C552|-C553|` despesas operacionais · `+VC|+VE|-VD|-VB|+VX|+VY|` saldo em banco. Teste em **Relatórios → Testar fórmula** (por mês ou por ano).

---

## Telas

- **Movimento** — lançamentos do mês de trabalho (ou todos os meses). O formulário de **+ Lançamento** é dinâmico: mostra só os campos que o tipo exige e filtra a conta pelo mesmo tipo. Cada linha tem indicador de **conciliação** (○/✓).
- **Conta Corrente** — importa **extrato Excel/PDF**, mapeia 5 colunas (Data, Descrição, Documento, Crédito, Débito) e, para cada linha, escolhe a conta (lista só receitas para créditos, despesas para débitos). Ao transferir, vira lançamento no Movimento; se já existir um lançamento igual (conta/valor/±5 dias) ele é **conciliado em vez de duplicado**. Importações **acumulam** (vários bancos) e não duplicam ao reimportar.
- **Contribuintes** — cadastro (código `A001` = 1 letra + 3 números). Renomear um código atualiza os lançamentos.
- **Plano de contas** — contas + **Orçamento anual**, Vencimento e Fórmula (editáveis).
- **Orçamento** — por ano, compara orçamento × saídas realizadas (tipos com flag *Orç*), com alerta **⚠ ESTOUROU**.
- **Relatórios** — Boletim mensal, **Relatório anual**, Relação de contribuições, **Informe anual do contribuinte** (total por contribuinte no ano — útil para recibos), Relação de pagamentos, Plano de contas e Testar fórmula.
- **Configuração** — grupos, **tipos** (criar/editar/excluir, flags, espécies) e **linhas dos relatórios** editáveis (com reordenar e avisos de validação).
- **Backup / Dados** — arquivo único, backup criptografado, zerar dados e recarregar.

## Fechamento do mês

**🔄 Fechar mês** cria as contas fixas, calcula os saldos (fórmulas) e transporta os saldos para o mês seguinte (S → E). Valida a cadeia de saldos (E do mês = S do anterior), **trava** o mês contra edição acidental (selo 🔒) e permite **reabrir**.

---

## Publicação no GitHub

- O `.gitignore` versiona **apenas** `sct_index.html`, `sct.html`, `README.md`, `LICENSE` e `.gitignore`. Todos os dados (`.json`, `.dbf`, `.mem`, `.sctbak`, …) ficam de fora. **Confira `git status` antes do primeiro commit** para garantir que nenhum dado pessoal foi adicionado.
- **GitHub Pages:** para abrir direto pela URL, renomeie/duplique `sct_index.html` como `index.html`.
- A leitura de **Excel/PDF** usa bibliotecas (SheetJS / pdf.js) baixadas da internet na 1ª vez; o restante do app funciona offline.

## Limitações conhecidas

- Single-device: os dados vivem no navegador (IndexedDB); a portabilidade é via backup. Não há multiusuário/nuvem.
- Não é contabilidade de partida dobrada (não há balancete que feche em zero).
- Excel/PDF dependem de CDN na primeira leitura.

## Licença

[MIT](LICENSE) — uso livre, inclusive para distribuir a outras igrejas.

---

*`sct_index.html` é a versão atual (com escape de HTML, conciliação, informe do contribuinte, trava de fechamento etc.). `sct.html` é a versão anterior, mantida como referência.*
