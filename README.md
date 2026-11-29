# StockControl — Projeto Integrador

Projeto acadêmico desenvolvido para o curso de Análise e Desenvolvimento de Sistemas da UCEFF — 2026/2.

## Sobre o projeto

O StockControl é um sistema web de gerenciamento de estoque desenvolvido com o objetivo de auxiliar pequenos negócios na organização e no controle de produtos, fornecedores, categorias e movimentações de estoque.

A aplicação centraliza essas informações, permitindo acompanhar os saldos disponíveis, registrar operações e identificar produtos que necessitam de reposição.

O projeto foi desenvolvido progressivamente durante as quatro unidades do Projeto Integrador.

## Funcionalidades

- Autenticação de usuários.
- Cadastro, consulta, edição, inativação e reativação de produtos.
- Cadastro, consulta, edição, inativação e reativação de fornecedores.
- Cadastro e consulta de categorias.
- Registro de entradas e saídas de estoque.
- Atualização automática do saldo dos produtos.
- Validação de estoque insuficiente.
- Identificação de produtos com estoque igual ou inferior ao mínimo.
- Dashboard com indicadores de estoque.
- Histórico de movimentações e identificação do usuário responsável.

## Versão final do projeto

A Unidade IV reúne a versão consolidada do StockControl, incluindo código-fonte, banco de dados, documentação acadêmica, diagramas, protótipos e evidências de funcionamento.

[Acessar a versão final do StockControl](StockControl_Unidade_IV_Final/StockControl/)

### Documentação e evidências

- [Relatório acadêmico final](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/StockControl_Relatorio_Unidade_IV_Conferido.docx)
- [Apresentação do projeto](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/StockControl_Apresentacao_Redesign.pptx)
- [Diagramas UML e ER](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/diagramas/)
- [Protótipos das interfaces](StockControl_Unidade_IV_Final/StockControl/docs/unidade-2/prototipos/)
- [Evidências técnicas](StockControl_Unidade_IV_Final/StockControl/evidence/unidade-4/EVIDENCIAS_TECNICAS.md)
- [Evidências visuais](StockControl_Unidade_IV_Final/StockControl/evidence/unidade-4/EVIDENCIAS_VISUAIS.md)
- [Capturas de tela do sistema](StockControl_Unidade_IV_Final/StockControl/evidence/unidade-4/capturas/)
- [Scripts do banco de dados](StockControl_Unidade_IV_Final/StockControl/database/)
- [Instruções e documentação técnica](StockControl_Unidade_IV_Final/StockControl/README.md)

## Etapas do Projeto Integrador

### Unidade I — Planejamento inicial

Definição do problema, justificativa, objetivos, requisitos, delimitação do escopo e cronograma de desenvolvimento.

[Consultar planejamento inicial](StockControl_Planejamento_Inicial%201.pdf)

### Unidade II — Desenvolvimento inicial

Desenvolvimento da estrutura do banco de dados, elaboração dos protótipos das interfaces e implementação das funcionalidades básicas do sistema.

[Consultar arquivos da Unidade II](StockControl_Unidade_II_Revisado/StockControl/)

### Unidade III — Funcionalidades complementares

Implementação e integração das funcionalidades complementares, aprimoramento dos cadastros, realização de testes funcionais e atualização da documentação técnica.

- [Consultar arquivos da Unidade III](StockControl_Unidade_III_Final/StockControl/)
- [Relatório da Unidade III](StockControl_Unidade_III_Final/StockControl/docs/unidade-3/RELATORIO.md)
- [Registro de testes](StockControl_Unidade_III_Final/StockControl/docs/unidade-3/TESTES.md)
- [Registro de progresso](StockControl_Unidade_III_Final/StockControl/docs/unidade-3/PROGRESSO.md)

### Unidade IV — Consolidação e entrega final

Consolidação do sistema desenvolvido nas unidades anteriores, organização da documentação acadêmica, atualização dos diagramas, preparação das evidências técnicas e visuais e elaboração dos materiais de apresentação.

[Consultar arquivos da Unidade IV](StockControl_Unidade_IV_Final/StockControl/)

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura das interfaces |
| CSS3 | Estilização e organização visual |
| JavaScript | Interatividade e comunicação com o backend |
| PHP 8 | Processamento das requisições e regras de negócio |
| MariaDB | Armazenamento e gerenciamento dos dados |
| SQL | Criação, manipulação e consulta dos dados |
| XAMPP | Ambiente local de desenvolvimento e execução |
| GitHub | Organização e versionamento dos arquivos do projeto |

## Estrutura da versão final

    StockControl/
    ├── backend/
    │   ├── api/
    │   └── config/
    ├── database/
    ├── frontend/
    │   ├── css/
    │   └── js/
    ├── docs/
    │   ├── unidade-2/
    │   ├── unidade-3/
    │   └── unidade-4/
    ├── evidence/
    │   └── unidade-4/
    └── README.md

## Banco de dados

O banco de dados é composto por cinco tabelas principais:

- Usuários.
- Produtos.
- Fornecedores.
- Categorias.
- Movimentações.

Os relacionamentos entre as tabelas permitem organizar os cadastros e manter o registro das operações realizadas no estoque.

As movimentações utilizam transações no banco de dados, associando a atualização do saldo ao registro da operação.

## Testes e resultados

Durante o desenvolvimento, foram realizados testes funcionais manuais em ambiente local, contemplando autenticação, gerenciamento de cadastros, entradas e saídas de estoque, validação de saldo insuficiente e consulta ao histórico de movimentações.

Os testes demonstraram o funcionamento das principais funcionalidades previstas no escopo acadêmico do projeto.

## Limitações e trabalhos futuros

O StockControl foi desenvolvido com finalidade acadêmica e não foi validado para utilização em ambiente de produção.

Como possibilidades de evolução, destacam-se:

- Implementação de relatórios gerenciais.
- Ampliação dos filtros de pesquisa.
- Controle de permissões por perfil de usuário.
- Ampliação dos testes automatizados.
- Aprimoramento da segurança para implantação em produção.

## Situação atual

| Unidade | Situação |
|---|---|
| Unidade I — Planejamento | Concluída |
| Unidade II — Desenvolvimento inicial | Concluída |
| Unidade III — Funcionalidades complementares | Concluída |
| Unidade IV — Consolidação do projeto | Concluída |

O sistema encontra-se funcional em ambiente local, com código-fonte, documentação e evidências organizados neste repositório.

---

## Entregáveis finais — Unidade IV

- [Apresentação em PDF](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/StockControl_Apresentacao_Redesign.pdf)
- [Relatório acadêmico em PDF](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/StockControl_Relatorio_Unidade_IV_Conferido.pdf)
- [Produção científica](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/StockControl_Producao_Cientifica.pdf)
- [Diagrama de sequência UML](StockControl_Unidade_IV_Final/StockControl/docs/unidade-4/diagramas/05_sequencia_movimentacao.png)

**StockControl — Projeto Integrador**

Análise e Desenvolvimento de Sistemas — UCEFF

2026/2
