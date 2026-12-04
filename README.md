# Laboratório AWS — Working with Amazon Redshift

Projeto de aprendizado prático sobre **data warehousing e analytics** na AWS. O laboratório demonstra como criar um cluster **Amazon Redshift**, carregar dados armazenados no **Amazon S3** com o comando `COPY`, executar consultas SQL analíticas e acompanhar o desempenho do cluster no console e nas tabelas de sistema.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ARN ou dado de conta real é publicado aqui.

## Objetivos

- Entender os conceitos principais de um data warehouse Amazon Redshift.
- Criar um cluster Redshift e configurar acesso à rede e credenciais.
- Criar uma IAM Role para permitir que o Redshift leia dados do Amazon S3.
- Criar tabelas e carregar dados de um bucket S3 usando `COPY`.
- Executar consultas SQL analíticas sobre os dados carregados.
- Monitorar o cluster com métricas do CloudWatch e tabelas de sistema.
- Aplicar boas práticas de segurança, custo e limpeza de recursos.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Data warehouse** | Armazenamento colunar otimizado para consultas analíticas |
| **Cluster Redshift** | Nó líder e nós de computação executando consultas |
| **Endpoint** | Ponto de conexão usado por clientes SQL e ferramentas de BI |
| **COPY** | Carga em massa de arquivos do S3 para tabelas Redshift |
| **IAM Role** | Autorização temporária para o Redshift acessar o S3 |
| **Query Editor v2** | Execução de SQL pelo console da AWS |
| **Monitoramento** | Métricas do CloudWatch e tabelas `STL`/`STV`/`SVL` |
| **Otimização de custo** | Pausa/exclusão do cluster após o laboratório |

## Cenário

Uma equipe de analytics precisa consolidar dados de vendas que hoje ficam em arquivos CSV no Amazon S3. A solução usa um cluster Redshift como data warehouse, uma IAM Role para leitura segura do bucket e o comando `COPY` para carregar os dados. Depois da carga, os analistas executam consultas de agregação e acompanham o desempenho das consultas e do cluster.

## Arquitetura

![Arquitetura do laboratório Amazon Redshift](images/arquitetura-redshift.svg)

Fluxo resumido:

- Os arquivos de vendas ficam em um bucket **Amazon S3**.
- Uma **IAM Role** concede ao Redshift permissão de leitura no bucket.
- O comando `COPY` carrega os arquivos para tabelas no cluster.
- O **Query Editor v2** ou um cliente SQL envia consultas ao nó líder.
- O nó líder coordena os nós de computação e devolve o resultado.
- Métricas e logs são enviados ao **Amazon CloudWatch**.

## Pré-requisitos

- Ambiente AWS com permissões para Redshift, S3, IAM e CloudWatch.
- Acesso ao Console de Gerenciamento da AWS.
- Um bucket S3 na mesma região do cluster para os arquivos de teste.
- Conhecimentos básicos de SQL e de modelagem relacional.
- No laboratório, usar a região indicada pelo instrutor e não alterar a VPC sem necessidade.

## Passo a passo (resumo da prática)

### 1) Preparar o bucket e os dados de teste

1. Criar um bucket S3 com nome único, por exemplo `redshift-lab-<iniciais>-<numero>`.
2. Criar localmente um arquivo CSV com dados fictícios de vendas, por exemplo `vendas.csv`:

```csv
order_id,order_date,customer_id,product,category,quantity,unit_price
1001,2026-01-05,C001,Teclado,Perifericos,2,150.00
1002,2026-01-06,C002,Mouse,Perifericos,1,80.00
1003,2026-01-07,C003,Monitor,Video,1,900.00
1004,2026-01-07,C001,Headset,Audio,3,220.00
1005,2026-01-08,C004,Notebook,Computadores,1,4500.00
```

3. Fazer upload do arquivo para uma pasta do bucket, por exemplo `entrada/vendas.csv`.

> Use dados fictícios. Não envie dados pessoais, financeiros ou confidenciais para um bucket de laboratório.

### 2) Criar a IAM Role de acesso ao S3

1. Abrir **IAM** → **Roles** → **Criar role**.
2. Selecionar entidade confiável **Serviço da AWS** e caso de uso **Redshift**.
3. Anexar uma política de leitura no S3, como `AmazonS3ReadOnlyAccess`, ou uma política customizada limitada ao bucket do laboratório.
4. Nomear a role, por exemplo `Role-Redshift-S3-<iniciais>`.
5. Copiar o ARN da role para usar no comando `COPY`.

> Em produção, restrinja a política ao bucket e ao prefixo necessários, em vez de liberar todos os buckets da conta.

### 3) Criar o cluster Redshift

1. Abrir **Amazon Redshift** → **Clusters** → **Criar cluster**.
2. Configurar:
   - **Identificador:** `redshift-lab-<iniciais>`
   - **Tipo:** cluster provisionado (para o laboratório)
   - **Nó:** `dc2.large` ou o tipo indicado pelo ambiente
   - **Quantidade:** 1 nó para reduzir custo
   - **Banco:** `dev`
   - **Usuário administrador:** valor definido no laboratório
   - **Senha:** senha forte definida no laboratório
3. Em rede e segurança:
   - selecionar a VPC do laboratório;
   - usar o security group com acesso ao endpoint na porta `5439`;
   - evitar exposição pública desnecessária.
4. Associar a IAM Role criada na etapa anterior.
5. Habilitar logs de auditoria/CloudWatch quando disponível no ambiente.
6. Criar o cluster e aguardar o status **Available**.

### 4) Conectar ao banco

1. Abrir o **Query Editor v2** no console do Redshift.
2. Conectar usando o cluster, banco `dev`, usuário e senha configurados.
3. Alternativamente, usar um cliente SQL com o endpoint do cluster na porta `5439`.
4. Confirmar a conexão executando:

```sql
SELECT current_database(), current_user, getdate();
```

### 5) Criar a tabela e carregar os dados

No editor SQL, criar a tabela:

```sql
CREATE TABLE public.vendas (
    order_id      INTEGER,
    order_date    DATE,
    customer_id   VARCHAR(20),
    product       VARCHAR(100),
    category      VARCHAR(50),
    quantity      INTEGER,
    unit_price    DECIMAL(10,2)
);
```

Carregar o CSV do S3 com `COPY`, substituindo os placeholders:

```sql
COPY public.vendas
FROM 's3://<BUCKET>/entrada/vendas.csv'
IAM_ROLE '<IAM_ROLE_ARN>'
CSV
IGNOREHEADER 1
REGION '<REGIAO>';
```

Validar a carga:

```sql
SELECT COUNT(*) AS total_linhas FROM public.vendas;
SELECT * FROM public.vendas ORDER BY order_id LIMIT 10;
```

> Se a carga falhar, consulte `STL_LOAD_ERRORS` para identificar arquivo, linha e motivo do erro.

### 6) Executar consultas analíticas

Exemplos de consultas para praticar agregações e análise:

```sql
-- Receita total por categoria
SELECT category,
       SUM(quantity * unit_price) AS receita
FROM public.vendas
GROUP BY category
ORDER BY receita DESC;
```

```sql
-- Produtos mais vendidos por quantidade
SELECT product,
       SUM(quantity) AS unidades
FROM public.vendas
GROUP BY product
ORDER BY unidades DESC
LIMIT 10;
```

```sql
-- Receita por dia
SELECT order_date,
       SUM(quantity * unit_price) AS receita
FROM public.vendas
GROUP BY order_date
ORDER BY order_date;
```

### 7) Monitorar o desempenho

No console do Redshift, acompanhar:

- **Cluster metrics:** CPU, armazenamento, conexões e saúde do cluster.
- **Query monitoring:** duração e status das consultas.
- **CloudWatch:** métricas e alarmes do cluster.

No editor SQL, usar tabelas de sistema para investigar consultas:

```sql
-- Consultas recentes
SELECT query, userid, starttime, endtime, aborted
FROM stl_query
ORDER BY starttime DESC
LIMIT 20;
```

```sql
-- Consultas em execução
SELECT * FROM stv_inflight;
```

```sql
-- Erros de carga
SELECT * FROM stl_load_errors
ORDER BY starttime DESC
LIMIT 10;
```

```sql
-- Alertas do cluster
SELECT * FROM stl_alert_event_log
ORDER BY event_time DESC
LIMIT 20;
```

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Cluster Redshift | Status `Available` e endpoint acessível |
| IAM Role | Role associada ao cluster com leitura no bucket |
| Carga `COPY` | Linhas do CSV disponíveis na tabela `vendas` |
| Consultas SQL | Agregações retornam receita, produtos e vendas por dia |
| Monitoramento | Métricas no console e consultas visíveis nas tabelas de sistema |
| Erros de carga | `STL_LOAD_ERRORS` sem erros após a carga correta |

## Boas práticas

- Usar IAM Role em vez de credenciais fixas para acesso ao S3.
- Restringir a política da role ao bucket e ao prefixo do laboratório.
- Não abrir o cluster para a internet sem necessidade; controlar o security group.
- Usar `COPY` para cargas em massa em vez de inserts linha a linha.
- Monitorar custo: pausar ou excluir o cluster quando não estiver em uso.
- Coletar estatísticas e revisar planos de execução em cargas reais.
- Não versionar dados sensíveis, senhas, ARNs ou dumps de banco.

## Limpeza / encerramento

Para evitar cobranças após o laboratório:

1. Excluir o cluster Redshift (ou pausá-lo, se o ambiente permitir).
2. Remover os objetos e o bucket S3 de teste.
3. Excluir a IAM Role criada para o laboratório, se não for mais necessária.
4. Revisar alarmes e recursos do CloudWatch associados.
5. Sair do console e finalizar o ambiente de laboratório.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-redshift.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do Amazon Redshift (AWS), disponível em https://docs.aws.amazon.com/redshift/.

---

**Data da atividade:** 13 de outubro de 2026.
