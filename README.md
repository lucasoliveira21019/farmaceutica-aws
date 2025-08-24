# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 24/08/2025

**Empresa:** Abstergo Industries

**Responsável:** Lucas Oliveira

## 1. Introdução

Este relatório apresenta o processo de implementação de ferramentas AWS na empresa Abstergo Industries, conduzido por Lucas Oliveira. O objetivo principal do projeto foi selecionar e detalhar 3 serviços AWS com o potencial de gerar redução de custos imediata para a empresa.

## 2. Descrição do Projeto

O projeto de implementação foi estruturado em 3 etapas, cada uma focada em um serviço AWS específico. A seguir, detalhamos cada etapa, seus objetivos e a aplicação prática no contexto de uma farmácia:

### 2.1. Etapa 1: Amazon S3 (Simple Storage Service)

*   **Foco:** Armazenamento de Dados Escalável e Seguro

*   **Descrição:** Amazon S3 é um serviço de armazenamento de objetos na nuvem, ideal para armazenar e acessar grandes volumes de dados de forma segura e flexível. Ele permite armazenar backups, documentos, imagens, vídeos e outros tipos de arquivos, com alta disponibilidade e escalabilidade.

*   **Caso de Uso Prático em Farmácias:**

    *   **Arquivo Digital de Prescrições:** Armazenamento seguro e econômico de cópias digitais de receitas médicas, garantindo conformidade regulatória e acesso rápido quando necessário. As políticas de retenção do S3 auxiliam no cumprimento das exigências legais de armazenamento.
    *   **Backups do Sistema de Gestão:** Criação de backups periódicos do sistema de gerenciamento da farmácia (vendas, estoque, clientes) no S3, permitindo a restauração rápida em caso de falhas e minimizando o tempo de inatividade.
    *   **Banco de Imagens de Produtos:** Armazenamento de imagens de alta resolução dos produtos para o catálogo online ou sistema interno, sem preocupações com limites de espaço.

### 2.2. Etapa 2: Amazon EC2 (Elastic Compute Cloud)

*   **Foco:** Servidores Virtuais Flexíveis na Nuvem

*   **Descrição:** Amazon EC2 permite alugar servidores virtuais (instâncias) na nuvem para executar aplicações. Oferece flexibilidade na escolha do sistema operacional, memória, poder de processamento e armazenamento, permitindo dimensionar os recursos de acordo com a demanda.

*   **Caso de Uso Prático em Farmácias:**

    *   **Hospedagem do Sistema de Gestão:** Migração do sistema de gerenciamento da farmácia para uma instância EC2, eliminando a necessidade de servidores físicos e permitindo o dimensionamento dos recursos (memória, CPU) sob demanda, principalmente em horários de pico.
    *   **Servidor de Aplicações Específicas:** Execução de aplicações específicas, como análise de dados de vendas ou software de telemedicina, em instâncias EC2 separadas, pagando apenas pelo tempo de uso.
    *   **Ambiente de Testes:** Criação rápida de ambientes de teste para novas versões de software ou avaliação de novas aplicações, sem comprometer os sistemas de produção.

### 2.3. Etapa 3: Amazon RDS (Relational Database Service)

*   **Foco:** Banco de Dados Relacional Gerenciado

*   **Descrição:** Amazon RDS simplifica a configuração, operação e escalabilidade de bancos de dados relacionais na nuvem. Suporta diversos sistemas de gerenciamento de bancos de dados (SGBDs) populares, como MySQL, PostgreSQL e SQL Server, oferecendo alta disponibilidade e segurança.

*   **Caso de Uso Prático em Farmácias:**

    *   **Banco de Dados Centralizado de Clientes:** Armazenamento de informações detalhadas sobre os clientes (histórico de compras, alergias, preferências) em um banco de dados RDS, permitindo oferecer um atendimento personalizado e criar campanhas de marketing direcionadas.
    *   **Gestão Otimizada de Estoque:** Utilização de um banco de dados RDS para rastrear o estoque de medicamentos em tempo real, monitorar datas de validade e gerar alertas de reposição, evitando perdas por vencimento e garantindo a disponibilidade dos produtos.
    *   **Relatórios e Análises:** Integração do RDS com ferramentas de análise de dados para gerar relatórios sobre vendas, estoque, clientes e outras métricas relevantes, fornecendo insights para decisões de negócios mais assertivas.

## 3. Conclusão

A implementação das ferramentas AWS na empresa Abstergo Industries tem o potencial de gerar:

*   Maior eficiência operacional;
*   Redução significativa de custos;
*   Melhor segurança e confiabilidade dos dados;
*   Maior agilidade e capacidade de inovação;
*   Foco no core business da farmácia.

Espera-se que essa implementação impulsione a busca por novas tecnologias para aprimorar ainda mais os processos da empresa.

## 4. Anexos

Assinatura do Responsável pelo Projeto:

Lucas Oliveira
