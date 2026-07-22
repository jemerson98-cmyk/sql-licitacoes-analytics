# 📊 Projeto: Análise de Eficiência Financeira em Licitações Públicas

## 📌 Descrição Geral
Este projeto consiste no desenvolvimento e implementação de um banco de dados relacional em **PostgreSQL** focado no setor de compras públicas e licitações (B2G). 

O objetivo principal é avaliar a eficiência dos processos licitatórios, mensurando a economia gerada para os cofres públicos por meio da comparação entre o **valor estimado no edital** e o **valor final homologado no contrato**. Além disso, o projeto analisa a representatividade de micro e pequenas empresas (MEI/ME/EPP) nos processos de contratação.

---

## 🛠️ Tecnologias Utilizadas
* **SGBD:** PostgreSQL 18
* **Interface de Gestão:** pgAdmin 4
* **Linguagem:** SQL (DDL e DML)

---

## 🗂️ Estrutura do Banco de Dados (Modelagem)
O sistema é composto por 3 tabelas interligadas por Chaves Estrangeiras (`FOREIGN KEY`):

1. **`Fornecedores`**: Armazena os dados das empresas cadastradas, incluindo CNPJ e porte da empresa (MEI, ME, EPP, Demais).
2. **`Licitacoes`**: Registra as licitações promovidas pelo órgão público, identificando a modalidade (Pregão Eletrônico, Concorrência, Dispensa) e o orçamento estimado.
3. **`Contratos`**: Consolida os contratos assinados pós-licitação, associando o fornecedor vencedor à respectiva licitação e registrando o valor final homologado.

---

## 📈 Perguntas de Negócio Respondidas (Análises)
* **Economia Gerada por Processo:** Qual foi o desconto absoluto (R$) e relativo (%) obtido pelo órgão público em cada contrato?
* **Análise por Modalidade:** Quais modalidades de licitação geram maior competitividade e economia percentual?
* **Perfil dos Fornecedores:** Qual o volume de participação e faturamento de MEIs e PMEs em contratos públicos?

---

## 💡 Principais Insights Obtidos
* A modalidade **Pregão Eletrônico** apresentou as maiores margens de economia (atingindo **14,67%** de desconto sobre o valor estimado).
* A análise demonstrou a viabilidade e força competitiva de **MEIs e pequenas empresas (ME)** na conquista de contratos públicos regionais.
