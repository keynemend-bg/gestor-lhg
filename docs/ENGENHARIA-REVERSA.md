# Engenharia reversa — Gestor LHG

Análise do arquivo original `app.html` (393 KB, 3.075 linhas), clonado sem alteração de comportamento como `index.html` deste repositório.

## 1. Visão geral

Aplicativo de gestão de obras ("Gestão de Obras — Cronograma, diário de obra, custos e medições", id interno `gestao-obras`, cor `#a16207`, skin `industrial`, tela inicial `#painel`) construído sobre um núcleo reutilizável chamado **Mini Apps**: um motor genérico de CRUD local (interface, banco local, formulários, visões, gráficos, backup e impressão) dirigido por uma especificação declarativa (`SPEC`) que define entidades, campos e telas do app.

- **Sem dependências externas**: nenhum CDN, framework ou fonte externa. A única URL externa é `https://wa.me/...`, aberta apenas quando o usuário envia mensagem ao cliente.
- **Arquivo único**: CSS embutido (~750 linhas), núcleo JS (~1.600 linhas) e módulo do domínio obras (~730 linhas), em três blocos `<script>`/`<style>` no mesmo HTML.
- **Offline e local**: roda abrindo o arquivo no navegador; dados nunca saem do computador.

## 2. Arquitetura

| Camada | Implementação |
|---|---|
| Apresentação | CSS próprio com variáveis (`--bg`, `--sf`, `--tx`, `--c`…), tema claro/escuro (`prefers-color-scheme` + `data-theme`), 11 skins (clássico, executivo, editorial, console, industrial, natural, boutique, clínico, vitrine, balcão, startup), responsivo, ícones SVG embutidos (~110 ícones estilo Lucide) |
| Roteamento | Hash (`#painel`, `#curva`, `#cronograma`, `#diarios`, `#custos`, `#medicoes`, `#etapas`, `#obras`, `#_config`) |
| UI genérica | Tabelas com busca/filtros/filtros rápidos/períodos/ordenação, kanban, calendário, Gantt, formulários em gaveta (drawer) gerados a partir da definição dos campos, modais, toasts, paleta de comandos (`Ctrl+K`), gráficos SVG (barras, linha/curva S, pizza, progresso) |
| Banco local (`DB`) | Objeto em memória persistido em `localStorage` sob a chave do app, JSON `{v, app, meta, data}`, com compressão própria (`LZ`, prefixo `lz1:`) acima de ~2 KB; API `all/get/where/find/count/sum/add/update/batch/ref/title` |
| Arquivos (`FILES`) | IndexedDB `miniapps-arquivos`, store `f`; anexos referenciados por `fid` (`<app>:<uid>`) nos registros |
| Domínio | Objeto `SPEC` com `entities` (campos, tipos, validações, cálculos) e `views`; funções de cálculo próprias (avanço, curva S, IDC/IDP, medições) |
| Dados de exemplo | Gerador pseudoaleatório com semente fixa (`mulberry32`, seed `20261108`) que popula obras, etapas, custos, RDOs e medições coerentes entre si |
| Saídas | Impressão/PDF via `window.print()` com CSS `@media print`; CSV (importar/exportar/modelos); backup JSON completo com anexos em base64; mensagens de WhatsApp/e-mail |

Tipos de campo suportados pelo motor: texto, número, moeda, percentual/progresso, data, hora, seleção, referência a outra entidade, booleano, tags, arquivo/foto, itens repetíveis (ex.: equipe do RDO), histórico/log, campo calculado (`calc`) e HTML livre. Há máscaras e validação de CPF/CNPJ/CEP no núcleo.

## 3. Telas (views)

| Rota | Tela | Tipo | Conteúdo |
|---|---|---|---|
| `#painel` | Painel | custom | KPIs (etapas atrasadas, IDC geral, a pagar em 7 dias, medições a receber) e cartão por obra: tempo × físico × custo, o que está em andamento e o que começa |
| `#curva` | Curva S | custom | Previsto × realizado acumulado, físico e financeiro, mês a mês (grupo Acompanhamento) |
| `#cronograma` | Cronograma | gantt | Gantt das etapas agrupadas por obra, barras `inicioPrev`→`fimPrev` com progresso `pct` |
| `#diarios` | Diário de obra | tabela | RDOs com filtros por obra/condição e períodos (semana, mês, 30/90 dias) |
| `#custos` | Custos | tabela | Comprometido/lançado/pago, desvio e estimativa no término (grupo Financeiro) |
| `#medicoes` | Medições | tabela | Executado/medido/aprovado/recebido/retido por contrato (grupo Financeiro) |
| `#etapas` | Etapas | tabela | Orçado × realizado, peso, avanço e situação (grupo Cadastros) |
| `#obras` | Obras | tabela | Avanço, ritmo (semáforo) e prazo (grupo Cadastros) |
| `#_config` | Configurações | núcleo | Personalização (nome, cor, logo, skin), empresa, planilhas CSV, backup, dados, atalhos |

## 4. Entidades e campos

### 4.1 Obras (`obras`)
`nome`*, `cliente`, `fone` (WhatsApp), `email`, `endereco`, `tipo` (Residencial/Comercial/Reforma/Industrial), `status` (Orçamento/Em andamento/Paralisada/Concluída), `inicio`, `prazo` (término previsto), `area` (m²), `contrato` (valor), `retencao` (% contratual), `responsavel` (técnico), `conclusao`, `obs`, `historico` (log de eventos: Anotação/Andamento/Paralisação/Visita do cliente/Fiscalização/Conclusão), `bases` (linhas de base congeladas). Campos calculados: avanço físico, financeiro, tempo decorrido, semáforo de ritmo, orçamento das etapas, custo realizado, medido do contrato.

### 4.2 Etapas (`etapas`)
`obra` (ref), `nome`, `ordem`, `responsavel`/empreiteiro, `inicioPrev`, `fimPrev`, `inicioReal`, `fimReal`, `pct` (% concluído), `peso` (% na obra), `orcamento`, `obs`, `hist` (histórico datado de avanço `{d, p}`). Calculados: realizado (soma de custos não-compromisso da etapa), estouro orçamentário, situação.

### 4.3 Diário de obra / RDO (`diarios`)
`obra` (ref), `data`, `responsavel`, `climaManha`/`climaTarde` (Sol/Nublado/Chuva), `condicao` (Praticável/Parcialmente praticável/Impraticável), `equipe` (itens: `funcao`, `qtd`, `empresa` — 16 funções, de engenheiro a operador de máquina), `servicos`, `avancos` (itens: `etapa`, `pct` acumulado), `ocorrencias`, `foto`/`foto2` (anexos no IndexedDB). Calculados: efetivo total, número sequencial do RDO por obra.

### 4.4 Custos (`custos`)
`obra` (ref), `etapa` (ref, opcional), `data`, `categoria` (Material/Mão de obra/Equipamento/Taxas/Outros), `descricao`, `fornecedor`, `valor`, `nf`, `vencimento`, `compromisso` (bool — pedido/contrato fechado ainda não lançado), `pago` (bool), `pagoEm`. Situação calculada: Comprometido/Pago/Vencido/Vence em breve (≤7 dias)/A pagar. Há fluxo de "entrega/medição do empreiteiro" que converte compromisso em custo lançado.

### 4.5 Medições (`medicoes`)
`obra` (ref), `numero`, `periodoIni`, `periodoFim`, `pct` (% do contrato medido), `valor` (= contrato × pct), `status` (Em análise/Aprovada/Faturada/Recebida), `vencimento`, `recebidoEm`, `obs`. Calculados: retenção (valor × % de retenção da obra), líquido a receber, acumulado medido.

### 4.6 Meta/configuração (`DB.meta`)
Tema, marca (`brand`: nome, subtítulo, cor, logo, skin), dados da empresa (`org`: nome, documento, telefone, e-mail, endereço — usados no cabeçalho dos documentos), último backup, onboarding, preferência de atalhos.

## 5. Regras de cálculo

- **Avanço físico da obra** = Σ(peso da etapa × % da etapa) ÷ Σ(pesos); sem pesos, média simples dos %. (`fisicoDe`)
- **Físico previsto** = mesma ponderação usando o % planejado de cada etapa na data: distribuição **linear** entre `inicioPrev` e `fimPrev` (`planPct`, contando dias corridos inclusive). Não há calendário de dias úteis nem dependências entre etapas — portanto **não há cálculo de caminho crítico (CPM)**; o Gantt é visual, sem rede de precedências.
- **Avanço real em data passada** = último registro do histórico `hist` da etapa até aquela data (`realPct`) — é o que alimenta a curva S realizada.
- **Registro de avanço** (`setAvanco`): usado pelo formulário da etapa, pelo RDO e pelo botão de atualização; grava `hist` datado, preenche `inicioReal`/`fimReal`, gera log na obra e recusa avanço com data anterior ao último registrado.
- **Tempo decorrido** = (hoje − início + 1) ÷ (prazo − início + 1), limitado a 0–100%.
- **Semáforo da obra**: compara físico − tempo: ≥ −5 p.p. "No ritmo", ≥ −15 "Atenção", abaixo "Atrasada"; prazo vencido e não concluída = "Prazo vencido".
- **Situação da etapa**: concluída (100%), atrasada (fim previsto vencido), início atrasado, abaixo do previsto (% real + 10 < % planejado), em andamento, não iniciada.
- **Financeiro** = custo realizado (sem compromissos) ÷ orçamento total das etapas. Comprometido e pago são somados à parte.
- **Valor agregado (VA)** = Σ(orçamento da etapa × % feito). **Valor planejado (VP)** = Σ(orçamento × % previsto). **Custo real (CR)** = custos lançados.
  - **IDC** = VA ÷ CR (< 1 = gastando mais do que executou). **EAC (estimativa no término)** = orçamento ÷ IDC.
  - **IDP** = VA ÷ VP (< 1 = atrasada); projeção de término extrapolando o ritmo atual.
- **Curva S**: série mensal acumulada de físico previsto (linear por etapa), físico realizado (via `hist`), financeiro previsto (orçamento distribuído linearmente) e financeiro realizado (custos por data).
- **Linha de base**: snapshot das etapas `{id, nome, ini, fim, orc, peso}` congelado com data; a 1ª é a original e a última, a vigente; o físico previsto da base usa a mesma distribuição linear sobre as datas congeladas.
- **Contrato/medições**: executado = contrato × avanço físico; medido = Σ valores das medições; aprovado/faturado/recebido por status; retido = recebido × % de retenção; saldo a medir = contrato − medido, com alerta quando executado > medido.
- **Pesos automáticos** (`recalcPesos`): peso de cada etapa = participação no orçamento, ajustando a última para somar 100%.
- **Etapas-padrão** (`PADRAO`): modelos por tipo de obra com `[nome, início %, fim %, peso %]`; as datas são interpoladas linearmente entre início e prazo da obra e o orçamento é rateado pelo peso.

## 6. Armazenamento e portabilidade

- `localStorage`: um único registro JSON (comprimido com LZ próprio quando grande) contendo meta + todas as entidades. Limite prático é o do navegador (~5 MB por origem); a tela de configurações mostra o uso e alerta acima de 65%/85%.
- `IndexedDB` (`miniapps-arquivos`): blobs de anexos (fotos, logo), referenciados por `fid`; coleta de lixo remove arquivos órfãos ao excluir registros.
- **Backup**: JSON `{formato: "miniapp-backup", app, nome, exportado, meta, data, files}` com anexos embutidos; importação restaura tudo.
- **CSV**: exportação por entidade/lista filtrada, importação com mapeamento de colunas e modelo para download.

## 7. Observações e limites

- Sem backend, login, multiusuário ou sincronização: cada navegador tem sua base.
- Sem dependências entre tarefas, folgas ou caminho crítico; previsto é linear em dias corridos.
- Avanço é percentual informado manualmente (ou via RDO), sem quantitativos de serviço.
- O nome interno do app continua `gestao-obras` (chave de armazenamento e formato de backup); "Gestor LHG" é o nome do projeto/repositório e pode ser aplicado na tela em Configurações → Personalizar o app, sem alterar o comportamento.
