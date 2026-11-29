# Diagramas — Unidade IV

Base: StockControl_Unidade_III_Final.zip, scripts database/base_inicial.sql e schema.sql e backend/api/index.php.

- Casos de uso: ações principais do operador; configuração inicial omitida por ser excepcional. Autenticação é pré-condição das operações de estoque.
- Atividades: fluxo principal de entrada e saída, incluindo transação, bloqueio e validações. Não detalha todas as exceções internas.
- Classes: modelo conceitual das entidades do domínio, não classes PHP implementadas. O backend utiliza funções e PDO.
- ER: cinco tabelas e quatro relações obrigatórias do lado dependente. PK = chave primária; FK = chave estrangeira; UQ = único. A figura não detalha defaults, nulabilidade ou índices; consultar SQL para essas restrições.

SVG para documentação, PNG para apresentação e DOT para edição com Graphviz. Nenhuma alteração no código executável.
