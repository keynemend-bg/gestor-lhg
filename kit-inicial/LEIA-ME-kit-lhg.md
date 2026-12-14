# Kit inicial — Gestor LHG (lançamentos das balsas)

Arquivos prontos para importar no Gestor LHG, já no formato que o app reconhece:

- `obras-lhg.csv` — 6 obras: LHG — Balsa 01 a 06, cliente LHG, tipo Industrial, em andamento, janela de 14 a 18/12/2026.
- `etapas-lhg.csv` — 24 etapas (4 por balsa): preparação e organização da área (20%), inspeção pré-lançamento (20%), lançamento (40%) e amarração e posicionamento final (20%).

## Como importar

1. Abra o Gestor LHG e, se quiser começar limpo, apague os dados de exemplo em Configurações.
2. Em Configurações → Planilhas, importe primeiro `obras-lhg.csv` no cadastro **Obras**.
3. Depois importe `etapas-lhg.csv` no cadastro **Etapas** (elas se ligam às obras pelo nome).
4. Em Configurações → Personalizar o app, troque o nome exibido para **Gestor LHG**.

## Ajustes necessários

- Os nomes "Balsa 01" a "06" são provisórios: renomeie para a identificação real de cada balsa (se renomear, faça isso nos dois arquivos antes de importar, ou direto no app depois).
- As datas são a janela da semana (14 a 18/12/2026), sem data fixa por balsa, como combinado. Ajuste início/fim de cada etapa para a data real conforme os lançamentos forem acontecendo e atualize o % concluído pelo RDO ou pela própria etapa.
- Orçamento e contrato ficaram em branco de propósito: preencha se quiser usar custos, medições e curva S financeira.
