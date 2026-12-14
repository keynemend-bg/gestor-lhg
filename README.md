# Gestor LHG

Aplicativo web de **gestão de obras** em um único arquivo HTML: cronograma (Gantt), diário de obra (RDO), custos, medições e curva S físico-financeira — com indicadores de valor agregado (IDC/IDP), linha de base, documentos para impressão/PDF e mensagens prontas para o cliente.

Funciona **offline, sem instalação, sem login e sem servidor**. Todos os dados ficam salvos no próprio navegador do usuário.

## Funcionalidades

- **Painel** — visão de cada obra: tempo decorrido × avanço físico × custo, obras em andamento, etapas atrasadas, índice de custo (IDC), contas a pagar em 7 dias e medições a receber.
- **Curva S** — previsto × realizado acumulado, físico e financeiro, mês a mês.
- **Cronograma** — gráfico de Gantt das etapas por obra, com o avanço de cada uma.
- **Diário de obra (RDO)** — clima (manhã/tarde), condição de trabalho, equipe por função, serviços executados, ocorrências, avanço das etapas e fotos do dia.
- **Custos** — comprometido, lançado e pago por obra/etapa, categoria (material, mão de obra, equipamento, taxas, outros), fornecedor, nota fiscal, vencimento, desvio orçamentário e estimativa no término (EAC).
- **Medições** — executado, medido, aprovado, faturado, recebido e retido por contrato, com retenção contratual e líquido a receber.
- **Etapas** — orçado × realizado, peso, avanço, situação (atrasada, abaixo do previsto etc.) e etapas-padrão por tipo de obra (residencial, comercial, reforma, industrial).
- **Obras** — cadastro com cliente, tipo, área, contrato, retenção, responsável técnico, avanço, ritmo (semáforo) e prazo.
- **Linha de base** — versões congeladas do cronograma (a primeira é a original, a última é a vigente) para comparar o previsto atual com o plano inicial.
- **Documentos** — RDO, medição, ficha da obra e relatório mensal ao cliente prontos para imprimir ou salvar em PDF.
- **Mensagens** — resumos prontos para enviar ao cliente (WhatsApp/e-mail), incluindo aviso de medição.
- **Backup e planilhas** — exportar/importar backup completo em JSON (com anexos) e importar/exportar cada cadastro em CSV, com modelos para preenchimento.
- **Personalização** — nome do app, subtítulo, cor principal, logotipo, tema claro/escuro e 12 estilos visuais (skins), com a skin **Juruá** como padrão.
- **Atalhos de teclado** — `Ctrl+K` comandos, `/` busca, `N` novo registro, `Esc` fecha, `Ctrl+Enter` salva, `Ctrl+Shift+Enter` salva e abre outro.
- **Dados de exemplo** — o app já abre com obras de demonstração para explorar; dá para apagar tudo e começar do zero nas configurações.

## Identidade visual — Estaleiro Juruá

O app segue o guia de marca do Estaleiro Juruá:

- **Cores principais** — Azul `#15156c` (Pantone 2146 C) e Branco `#ffffff`, presentes em toda a interface: menu lateral azul com o logo branco horizontal e fundo branco/cinza.
- **Cores secundárias** — Caramelo `#ca8d5b` (Pantone 722 C) nos botões de ação e destaques; Azul Sobretom `#2e2b90` (Pantone 2736 C) na hierarquia sobre o azul (item ativo do menu, grafismos); Cinza Claro `#ececec` (Pantone Cool Gray 1 C) na hierarquia sobre o branco.
- **Logo e símbolo** — logo branco horizontal no menu (172 px, acima do mínimo de 50 px do guia), símbolo branco sobre azul no favicon e logo azul horizontal no cabeçalho dos documentos impressos (RDO, medições, relatórios), tudo em SVG embutido no arquivo único.
- **Tipografia** — títulos em Ofelia Display Light em caixa alta e texto corrido em Ofelia Text, conforme o guia. A fonte Ofelia enviada é uma versão trial de uso pessoal, então ela **não é embutida nem redistribuída** no app: se a Ofelia estiver instalada no computador, o app a usa; caso contrário, cai para Arial, a fonte de sistema prevista no próprio guia. Para embutir a fonte de forma definitiva, é preciso a licença comercial da família Ofelia.

Quem já usava o app mantém todos os dados: a chave de armazenamento local (`gestao-obras`) não mudou. Nome, cor, logo e skin continuam editáveis em Configurações → Personalizar; “Restaurar o padrão” volta para a identidade Juruá.

## Como usar

### Opção 1 — abrir o arquivo

Baixe o `index.html` e abra no navegador (duplo clique). Não precisa de internet nem de servidor.

### Opção 2 — publicar no GitHub Pages

1. Suba este repositório para o GitHub.
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. O app fica disponível em `https://<usuario>.github.io/gestor-lhg/`.

> Atenção: os dados são salvos **por navegador e por endereço**. Se você usar o app pelo arquivo local e depois pelo GitHub Pages, são bases diferentes — use o backup JSON para migrar.

## Estrutura do repositório

```
gestor-lhg/
├── index.html                  # o aplicativo completo (HTML + CSS + JS em um arquivo)
├── README.md                   # este arquivo
├── docs/
│   └── ENGENHARIA-REVERSA.md   # análise detalhada da arquitetura e das regras de cálculo
└── .gitignore
```

## Armazenamento local

- **localStorage** — banco de dados principal (obras, etapas, diários, custos, medições e configurações), em JSON, com compressão própria quando o volume cresce.
- **IndexedDB** (`miniapps-arquivos`) — arquivos anexados (fotos do RDO, logotipo etc.).
- Nenhum dado sai do computador: não há chamadas de rede, exceto abrir o WhatsApp quando o usuário pede para enviar uma mensagem.
- Faça **backups regulares** em Configurações → Backup (arquivo `.json` com tudo, inclusive anexos).

## Tecnologia

HTML, CSS e JavaScript puros, sem frameworks e sem dependências externas. Ícones em SVG embutidos, gráficos em SVG gerados por código, roteamento por hash (`#painel`, `#cronograma`, …) e tema claro/escuro via variáveis CSS.

Detalhes da arquitetura, entidades, campos e fórmulas estão em [docs/ENGENHARIA-REVERSA.md](docs/ENGENHARIA-REVERSA.md).
