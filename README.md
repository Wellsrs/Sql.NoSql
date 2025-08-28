#Bancos de Dados: SQL vs NoSQL – Guia de Conceitos e Insights para Engenheiros de Dados

Este repositório tem como objetivo apresentar conceitos, definições e insights sobre Bancos de Dados Relacionais (SQL) e Não Relacionais (NoSQL), focando no papel que desempenham na rotina de um Engenheiro de Dados.

O conteúdo aqui documentado serve como referência para estudos, portfólio e consultas rápidas sobre arquitetura e uso de diferentes tipos de bancos de dados.

- Índice

Introdução

Bancos de Dados Relacionais (SQL)

Definição

Principais Características

Exemplos Populares

Casos de Uso

Bancos de Dados Não Relacionais (NoSQL)

Definição

Principais Características

Tipos de NoSQL

Exemplos Populares

Casos de Uso

SQL vs NoSQL

Considerações para Engenheiros de Dados

Referências

Introdução

Um Engenheiro de Dados lida diariamente com a coleta, armazenamento, transformação e disponibilização de dados. Para isso, é essencial compreender as diferenças e aplicabilidades de bancos SQL e NoSQL, escolhendo a tecnologia adequada conforme o cenário de negócio, volume de dados e requisitos de performance.

Bancos de Dados Relacionais (SQL)
Definição

Bancos de dados relacionais armazenam dados em tabelas (linhas e colunas), utilizando chaves primárias e estrangeiras para relacionar informações. A linguagem padrão de consulta é o SQL (Structured Query Language).

Principais Características

Estrutura rígida e bem definida (schema fixo).

Suporte a transações ACID (Atomicidade, Consistência, Isolamento e Durabilidade).

Ideal para dados altamente estruturados.

Suporte a joins e consultas complexas.

Exemplos Populares

MySQL

PostgreSQL

Microsoft SQL Server

Oracle Database

Casos de Uso

Sistemas financeiros e bancários.

ERPs e CRMs.

Aplicações com dados consistentes e transações críticas.

Bancos de Dados Não Relacionais (NoSQL)
Definição

Bancos de dados NoSQL oferecem flexibilidade no armazenamento, permitindo estruturas de dados não tabulares (documentos, chave-valor, grafos, colunas) e escalabilidade horizontal.

Principais Características

Schema flexível ou inexistente.

Alta escalabilidade horizontal.

Projetado para grandes volumes de dados e alta velocidade de leitura/escrita.

Nem sempre garante ACID, mas pode oferecer eventual consistency.

Tipos de NoSQL

Documentos – MongoDB, CouchDB

Chave-Valor – Redis, DynamoDB

Colunar – Cassandra, HBase

Grafos – Neo4j, ArangoDB

Exemplos Populares

MongoDB

Cassandra

Redis

Neo4j

Casos de Uso

Aplicações web de alta performance e escalabilidade.

Armazenamento de logs e eventos em tempo real.

Sistemas de recomendação e redes sociais.

Big Data e análise de dados em tempo real.

SQL vs NoSQL
Característica	SQL (Relacional)	NoSQL (Não Relacional)
Estrutura	Tabelas com schema fixo	Documentos, chave-valor, grafos, colunar
Linguagem	SQL	Variada (query própria ou API)
Consistência	Forte (ACID)	Eventual ou configurável
Escalabilidade	Vertical (mais memória/processador)	Horizontal (mais servidores)
Flexibilidade	Baixa (alterações de schema)	Alta (schema livre)
Melhor uso	Dados estruturados, transações críticas	Dados semi-estruturados ou não estruturados, Big Data
Considerações para Engenheiros de Dados

Escolher SQL quando consistência e integridade são prioridade.

Escolher NoSQL quando escalabilidade, flexibilidade e alta performance são necessárias.

Dominar ambos é fundamental para projetar pipelines robustos de dados.

Compreender trade-offs entre consistência, disponibilidade e tolerância a partições (CAP Theorem).

Referências

Documentação MySQL

Documentação PostgreSQL

MongoDB Manual

Cassandra Documentation

CAP Theorem – Wikipedia
