<div align="center">

# 📈 Market-Line

### Do dado bruto à inteligência de vendas.

**Pipeline de Engenharia de Dados que transforma transações de uma cafeteria em conjuntos analíticos usando PySpark, Databricks, Delta Lake e Amazon S3.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PySpark](https://img.shields.io/badge/PySpark-Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/docs/latest/api/python/)
[![Databricks](https://img.shields.io/badge/Databricks-Platform-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-Data_Format-00ADD8?style=for-the-badge)](https://delta.io/)
[![AWS S3](https://img.shields.io/badge/AWS-S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)

**Projeto pessoal de estudo e prática em Engenharia de Dados**

[Sobre o projeto](#-sobre-o-projeto) · [Pipeline ETL](#-pipeline-de-dados) · [Demonstração](#-demonstração-visual) · [Arquitetura](#-arquitetura) · [Dados gerados](#-dados-gerados-na-camada-gold) · [Execução](#-executando-no-databricks)

</div>

---

## 💡 Sobre o projeto

Operações comerciais geram registros de vendas que, em seu formato bruto, nem sempre estão prontos para análises. Antes de utilizá-los em relatórios ou indicadores, é necessário padronizar campos, tratar valores inválidos, organizar o armazenamento e consolidar métricas relevantes.

O **Market-Line** é um projeto de Engenharia de Dados que implementa esse fluxo para um conjunto de transações de uma cafeteria. O pipeline recebe um arquivo CSV armazenado no Amazon S3, processa os registros com PySpark no Databricks e organiza os dados em três camadas da arquitetura **Medallion: Bronze, Silver e Gold**.

Na camada final, são geradas tabelas analíticas em formato Delta com indicadores gerais de vendas, desempenho por produto, métodos de pagamento, localização dos pedidos e datas das transações.

> [!IMPORTANT]
> O Market-Line é um projeto de pipeline de dados executado em ambiente Databricks. O repositório contém os notebooks de processamento e imagens de demonstração; não contém uma aplicação web, dashboard de BI, API ou infraestrutura local baseada em Docker. As tabelas Gold ficam disponíveis no S3 para consumo por ferramentas analíticas externas.

## ✨ Funcionalidades

| Área | O que o pipeline realiza |
|:--|:--|
| **Ingestão de dados** | Lê o arquivo `raw_cafe_sales.csv` no S3, interpreta o cabeçalho e infere os tipos das colunas. |
| **Camada Bronze** | Renomeia as colunas para um padrão técnico e salva os registros em formato Delta. |
| **Limpeza e padronização** | Converte valores como `unknown` e `error` em nulos, remove registros com valores nulos e padroniza campos categóricos. |
| **Conversão de tipos** | Converte quantidade e valores monetários para `double` e interpreta a data da transação no formato `yyyy-MM-dd`. |
| **Camada Silver** | Persiste os dados tratados em Delta Lake, preparados para análises posteriores. |
| **Camada Gold** | Produz tabelas analíticas com indicadores gerais, contagem por produto, frequência de pagamentos, localização e datas. |
| **Armazenamento em nuvem** | Utiliza um bucket Amazon S3 para armazenar o CSV de origem e os resultados das camadas Bronze, Silver e Gold. |

## 🔄 Pipeline de dados

O processamento está dividido em três notebooks, executados nesta ordem:

### 01 · Ingestão — Raw → Bronze

O notebook [`00_ingest_raw_to_bronze.ipynb`](notebooks/00_ingest_raw_to_bronze.ipynb) lê o CSV de origem e prepara a primeira camada do Data Lake.

- Lê `s3://datalake-filipe-teste/raw/raw_cafe_sales.csv`.
- Utiliza a primeira linha como cabeçalho e infere o schema do arquivo.
- Renomeia as colunas para identificadores padronizados, como `transaction_id`, `price_per_unit` e `payment_method`.
- Grava os dados no caminho `s3://datalake-filipe-teste/bronze/sales/` em formato Delta.

### 02 · Limpeza — Bronze → Silver

O notebook [`01_clean_bronze_to_silver.ipynb`](notebooks/01_clean_bronze_to_silver.ipynb) aplica as transformações necessárias para preparar os registros para análise.

- Lê os dados Delta da camada Bronze.
- Substitui valores textuais como `unknown`, `error`, `UNKNOWN` e `ERROR` por valores nulos.
- Remove registros que contenham valores nulos.
- Padroniza `item`, `payment_method` e `location` com letras minúsculas.
- Converte `price_per_unit`, `quantity` e `total_spent` para `double`.
- Converte `transaction_date` para tipo de data utilizando o padrão `yyyy-MM-dd`.
- Grava o resultado em `s3://datalake-filipe-teste/silver/sales/` em formato Delta.

### 03 · Análise — Silver → Gold

O notebook [`02_analyze_silver_to_gold.ipynb`](notebooks/02_analyze_silver_to_gold.ipynb) lê a camada Silver e gera conjuntos de dados agregados para análises comerciais.

- Calcula a quantidade de registros e a soma de `total_spent` para um indicador geral.
- Agrupa registros por produto e preço unitário, calculando a contagem de ocorrências.
- Conta a frequência de utilização de cada método de pagamento.
- Conta a quantidade de transações por localização.
- Separa os identificadores e as datas das transações para análises temporais.
- Persiste cada conjunto analítico em seu próprio diretório Delta na camada Gold.

## 🖼️ Demonstração visual

### 01 · Job no Databricks

Registro visual da configuração de execução do pipeline no ambiente Databricks.

<div align="center">
  <img src="imgs/job_databricks.png" alt="Configuração do Job do Market-Line no Databricks" width="100%" />
</div>

### 02 · Transformação entre camadas

Demonstração do fluxo de processamento dos dados entre as camadas do pipeline.

<div align="center">
  <img src="imgs/bronze_to_silver.png" alt="Processamento dos dados da camada Bronze para Silver" width="100%" />
</div>

### 03 · Armazenamento no Amazon S3

Visão da organização dos dados no bucket utilizado pelo projeto.

<div align="center">
  <img src="imgs/bucket_architecture.png" alt="Estrutura de armazenamento do Data Lake no Amazon S3" width="100%" />
</div>

---

## 🧱 Arquitetura

O Market-Line utiliza a arquitetura **Medallion**, separando os dados de acordo com seu estágio de processamento. O Amazon S3 atua como camada de armazenamento, enquanto o Databricks executa os notebooks de ingestão, transformação e análise com PySpark.

```mermaid
flowchart TB
    CSV[CSV de transações — raw_cafe_sales.csv]
    S3RAW[(Amazon S3 — Raw)]
    JOB[Databricks — Job / execução dos notebooks]
    N0[00 · Ingestão — Raw → Bronze]
    S3BRONZE[(Bronze — Delta Lake)]
    N1[01 · Limpeza e padronização — Bronze → Silver]
    S3SILVER[(Silver — Delta Lake)]
    N2[02 · Agregações analíticas — Silver → Gold]
    GOLD[(Gold · Tabelas analíticas — Delta Lake)]
    BI[Consumo por ferramentas — de BI e análise]

    CSV --> S3RAW
    S3RAW --> JOB
    JOB --> N0
    N0 --> S3BRONZE
    S3BRONZE --> N1
    N1 --> S3SILVER
    S3SILVER --> N2
    N2 --> GOLD
    GOLD -.-> BI
```

### Camadas do Data Lake

| Camada | Responsabilidade | Resultado |
|:--|:--|:--|
| **Raw** | Armazenar o arquivo original recebido, sem as transformações dos notebooks. | `raw_cafe_sales.csv` |
| **Bronze** | Registrar os dados ingeridos e com nomes de colunas padronizados. | Dados em Delta no diretório `bronze/sales/`. |
| **Silver** | Armazenar os dados após limpeza, padronização e conversão de tipos. | Dados tratados em Delta no diretório `silver/sales/`. |
| **Gold** | Disponibilizar conjuntos agregados e dados selecionados para análises. | Tabelas Delta organizadas por indicador em `gold/kpi/`. |

### Stack utilizada

| Camada | Tecnologias | Responsabilidade |
|:--|:--|:--|
| **Linguagem** | Python | Linguagem utilizada nos notebooks de processamento. |
| **Processamento distribuído** | Apache Spark, PySpark | Leitura, transformação, limpeza e agregação dos dados. |
| **Ambiente de execução** | Databricks | Ambiente Spark utilizado para executar os notebooks e organizar o processamento. |
| **Formato de armazenamento** | Delta Lake | Persistência dos dados nas camadas Bronze, Silver e Gold. |
| **Armazenamento em nuvem** | Amazon S3 | Armazenamento do arquivo de origem e dos dados processados. |
| **Orquestração** | Databricks Jobs | Execução encadeada dos notebooks no ambiente Databricks, conforme configuração do Job. |

### Por que essas decisões?

- **PySpark:** permite trabalhar com DataFrames e aplicar transformações usando a API do Apache Spark.
- **Arquitetura Medallion:** separa ingestão, tratamento e disponibilização analítica, facilitando a compreensão e a evolução do pipeline.
- **Delta Lake:** mantém os dados das camadas em um formato transacional baseado em arquivos Parquet e log Delta.
- **Amazon S3:** oferece armazenamento de objetos para manter o dado de origem e os resultados do processamento.
- **Databricks:** reúne o ambiente Spark e a execução dos notebooks em uma plataforma gerenciada.

## 🧾 Dados de entrada

O arquivo `raw_cafe_sales.csv` contém registros de transações. Durante a ingestão, os nomes originais das colunas são convertidos para identificadores padronizados:

| Coluna no CSV | Nome utilizado no pipeline |
|:--|:--|
| `Transaction ID` | `transaction_id` |
| `Item` | `item` |
| `Quantity` | `quantity` |
| `Price Per Unit` | `price_per_unit` |
| `Total Spent` | `total_spent` |
| `Payment Method` | `payment_method` |
| `Location` | `location` |
| `Transaction Date` | `transaction_date` |

Os tipos são inicialmente inferidos na leitura do CSV. Na etapa Silver, `quantity`, `price_per_unit` e `total_spent` são convertidos para `double`, enquanto `transaction_date` é convertido para data.

## 📊 Dados gerados na camada Gold

A camada Gold contém cinco conjuntos de dados. Cada um é gravado em formato Delta e em um diretório separado no bucket S3.

| Conjunto | Caminho no S3 | Conteúdo produzido |
|:--|:--|:--|
| **Indicadores gerais** | `gold/kpi/general/` | Contagem de registros (`total_sales`) e soma de `total_spent`. |
| **Vendas por produto** | `gold/kpi/product_sales/` | Produto, preço unitário, quantidade de ocorrências (`item_sales`) e campo `yearly_revenue`. |
| **Métodos de pagamento** | `gold/kpi/payment_qnt/` | Método de pagamento e quantidade de registros (`payment_qtd`). |
| **Localização dos pedidos** | `gold/kpi/order_location/` | Localização e quantidade de registros (`qtd`). |
| **Datas das transações** | `gold/kpi/dates/` | Identificador da transação e data correspondente. |

### Indicadores disponíveis

Com os conjuntos gerados, é possível analisar:

- Volume total de registros de vendas.
- Soma dos valores registrados em `total_spent`.
- Número de ocorrências por produto e preço unitário.
- Frequência de utilização dos métodos de pagamento.
- Distribuição de transações por localização.
- Datas associadas às transações para análises temporais.

> [!NOTE]
> A camada Gold deste repositório é composta por tabelas de indicadores e conjuntos analíticos. O código atual não implementa um modelo dimensional em esquema estrela com tabelas fato e dimensão, nem constrói dashboards de visualização.

## 🪣 Estrutura do bucket

A estrutura de diretórios utilizada pelos notebooks é:

```text
datalake-filipe-teste/
├── raw/
│   └── raw_cafe_sales.csv
├── bronze/
│   └── sales/                         # Dados ingeridos em Delta
├── silver/
│   └── sales/                         # Dados limpos em Delta
└── gold/
    └── kpi/
        ├── general/                   # Indicadores gerais
        ├── product_sales/              # Dados por produto
        ├── payment_qnt/                # Frequência por pagamento
        ├── order_location/             # Frequência por localização
        └── dates/                      # Identificadores e datas
```

Os diretórios de saída são gravados pelos notebooks usando o formato Delta. O bucket e os caminhos estão definidos diretamente no código dos notebooks.

## 🚀 Executando no Databricks

O projeto foi desenvolvido para execução em um workspace Databricks com acesso ao Amazon S3. Os notebooks utilizam a sessão Spark disponibilizada pelo próprio ambiente, portanto não constituem um script Python independente para execução local.

### Pré-requisitos

- Workspace Databricks com cluster ou compute compatível com PySpark e Delta Lake.
- Bucket Amazon S3 acessível pelo ambiente Databricks.
- Permissões de leitura no caminho `raw/` e permissões de escrita nos caminhos `bronze/`, `silver/` e `gold/`.
- Arquivo `raw_cafe_sales.csv` disponível no caminho configurado.

### 1. Clone o repositório

```bash
git clone https://github.com/filipemtr/Market-Line.git
cd Market-Line
```

### 2. Configure o acesso ao S3

Configure no workspace Databricks uma forma segura de acesso ao bucket, preferencialmente utilizando uma IAM Role ou mecanismo de credenciais gerenciado pela plataforma. Evite inserir chaves AWS diretamente nos notebooks ou versioná-las no Git.

O código utiliza atualmente o bucket `datalake-filipe-teste`. Caso utilize outro bucket, atualize os caminhos `s3://datalake-filipe-teste/...` nos três notebooks.

### 3. Importe os notebooks

Importe os arquivos da pasta `notebooks/` para o workspace Databricks:

```text
notebooks/
├── 00_ingest_raw_to_bronze.ipynb
├── 01_clean_bronze_to_silver.ipynb
└── 02_analyze_silver_to_gold.ipynb
```

### 4. Execute na ordem do pipeline

Execute os notebooks no mesmo ambiente Spark, respeitando a sequência:

1. `00_ingest_raw_to_bronze.ipynb`
2. `01_clean_bronze_to_silver.ipynb`
3. `02_analyze_silver_to_gold.ipynb`

Ao final, os conjuntos analíticos estarão disponíveis nos diretórios da camada Gold no S3.

### Orquestração com Databricks Jobs

O README anterior do projeto registra uma configuração de Job com execução a cada hora, tentativas adicionais em caso de falha (*retries*) e notificação por e-mail. Entretanto, a definição exportada do Job não está versionada neste repositório. Esses parâmetros dependem da configuração existente no workspace Databricks e não podem ser reproduzidos apenas a partir dos arquivos aqui disponibilizados.

Para automatizar a execução em outro workspace, configure um Job com os três notebooks na ordem apresentada anteriormente e defina o agendamento e as notificações diretamente na plataforma.

## 🔎 Qualidade dos dados e limitações conhecidas

O código implementa etapas básicas de limpeza e preparação, mas ainda há pontos importantes para evoluir antes de utilizar o pipeline em um ambiente produtivo:

- **Remoção de nulos:** o `dropna()` remove qualquer registro que contenha ao menos um valor nulo após a substituição de `unknown` e `error`. Isso pode descartar linhas com campos ausentes que talvez pudessem ser tratados de outra forma.
- **Schema de entrada:** a ingestão utiliza `inferSchema`; o schema é inferido a partir do CSV, em vez de ser definido explicitamente no código.
- **Duplicidade:** não há uma etapa explícita de identificação ou remoção de transações duplicadas.
- **Modo de gravação:** as saídas utilizam `mode("overwrite")`. Cada execução substitui os dados existentes nos respectivos caminhos, em vez de implementar ingestão incremental ou histórico por lote.
- **Cálculo por produto:** o campo `yearly_revenue` é calculado no código como `count(item) * price_per_unit`. A expressão não utiliza `quantity` nem soma `total_spent`; portanto, o nome atual não representa necessariamente o faturamento real por produto.
- **Indicador geral:** a renomeação da coluna de contagem utiliza o texto fixo `3089`. Se a quantidade de registros mudar, essa renomeação poderá não produzir a coluna `total_sales` esperada.
- **Observabilidade:** os notebooks não incluem uma estratégia estruturada de logging, métricas de execução ou relatório de qualidade dos dados.
- **Configuração do Job:** o arquivo de definição da orquestração não está incluído no repositório.

Esses pontos estão documentados para deixar claro o escopo atual do projeto e indicar oportunidades concretas de evolução.

## 🗂️ Estrutura do repositório

```text
Market-Line/
├── imgs/
│   ├── job_databricks.png
│   ├── bronze_to_silver.png
│   └── bucket_architecture.png
├── notebooks/
│   ├── 00_ingest_raw_to_bronze.ipynb
│   ├── 01_clean_bronze_to_silver.ipynb
│   └── 02_analyze_silver_to_gold.ipynb
└── README.md
```

## 🌱 Próximos passos

- Definir um schema explícito para o CSV de origem e validar os dados antes da ingestão.
- Implementar regras de qualidade, tratamento de nulos por coluna e identificação de duplicidades.
- Revisar os indicadores por produto para calcular receita utilizando os campos de quantidade e valor efetivamente transacionado.
- Substituir o processamento integral por uma estratégia incremental, caso o conjunto de dados passe a receber novos lotes.
- Adicionar logging, métricas de execução e alertas de qualidade.
- Versionar a configuração do Databricks Job para tornar a orquestração reproduzível.
- Disponibilizar as tabelas Gold para consumo por uma ferramenta de BI.

## 📄 Licença

O repositório não contém atualmente um arquivo `LICENSE`. Portanto, não há uma licença explícita registrada para reutilização ou redistribuição do código.

---

<div align="center">

**Market-Line** · Transformando transações em dados prontos para análise.

Desenvolvido para estudo e prática em Engenharia de Dados.

</div>
