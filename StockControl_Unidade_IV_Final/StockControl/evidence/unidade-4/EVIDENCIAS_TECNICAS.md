# Evidências técnicas — StockControl

Trechos extraídos da versão final da Unidade III, sem alteração do código. A seleção privilegia regras de negócio e os principais scripts DDL e DML.

## DDL — estrutura inicial

Arquivo: `database/base_inicial.sql` — linhas 1–6.

Cria o banco e as tabelas de categorias, fornecedores e usuários.

```sql
-- Usar SOMENTE em banco vazio. Não executar novamente se as tabelas já existem.
CREATE DATABASE IF NOT EXISTS stockcontrol CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE stockcontrol;
CREATE TABLE categorias (id INT AUTO_INCREMENT PRIMARY KEY,nome VARCHAR(100) NOT NULL UNIQUE,descricao VARCHAR(255));
CREATE TABLE fornecedores (id INT AUTO_INCREMENT PRIMARY KEY,nome VARCHAR(150) NOT NULL,cnpj VARCHAR(14) UNIQUE,telefone VARCHAR(20),email VARCHAR(150),endereco VARCHAR(255),ativo BOOLEAN NOT NULL DEFAULT TRUE,criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
CREATE TABLE usuarios (id INT AUTO_INCREMENT PRIMARY KEY,nome VARCHAR(150) NOT NULL,email VARCHAR(150) NOT NULL UNIQUE,senha VARCHAR(255) NOT NULL,ativo BOOLEAN NOT NULL DEFAULT TRUE,criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
```

## DDL — produtos

Arquivo: `database/schema.sql` — linhas 7–24.

Define SKU único, relacionamentos e restrições de saldo, mínimo e preço.

```sql
CREATE TABLE IF NOT EXISTS produtos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    descricao VARCHAR(255),
    sku VARCHAR(50) NOT NULL UNIQUE,
    categoria_id INT NOT NULL,
    fornecedor_id INT NOT NULL,
    quantidade INT NOT NULL DEFAULT 0,
    estoque_minimo INT NOT NULL DEFAULT 5,
    preco_custo DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_produto_categoria FOREIGN KEY (categoria_id) REFERENCES categorias(id),
    CONSTRAINT fk_produto_fornecedor FOREIGN KEY (fornecedor_id) REFERENCES fornecedores(id),
    CONSTRAINT chk_produto_quantidade CHECK (quantidade >= 0),
    CONSTRAINT chk_produto_minimo CHECK (estoque_minimo >= 0),
    CONSTRAINT chk_produto_preco CHECK (preco_custo >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## DDL — movimentações

Arquivo: `database/schema.sql` — linhas 25–38.

Relaciona cada movimentação a um produto e usuário; exige quantidade positiva.

```sql

CREATE TABLE IF NOT EXISTS movimentacoes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    produto_id INT NOT NULL,
    usuario_id INT NOT NULL,
    tipo ENUM('ENTRADA','SAIDA') NOT NULL,
    quantidade INT NOT NULL,
    observacao VARCHAR(255),
    criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_mov_produto FOREIGN KEY (produto_id) REFERENCES produtos(id),
    CONSTRAINT fk_mov_usuario FOREIGN KEY (usuario_id) REFERENCES usuarios(id),
    CONSTRAINT chk_mov_quantidade CHECK (quantidade > 0),
    INDEX idx_mov_produto_data (produto_id, criado_em)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## DML — dados de demonstração

Arquivo: `database/seed.sql` — linhas 3–12.

Insere categorias e fornecedores fictícios.

```sql
INSERT INTO categorias (nome, descricao) VALUES
('Eletrônicos', 'Acessórios e equipamentos eletrônicos'),
('Escritório', 'Materiais de escritório'),
('Limpeza', 'Produtos de limpeza')
ON DUPLICATE KEY UPDATE descricao = VALUES(descricao);

INSERT INTO fornecedores (nome, cnpj, telefone, email, endereco) VALUES
('Distribuidora Exemplo Ltda', '11222333000181', '49999990001', 'contato@exemplo.test', 'Rua Exemplo, 100'),
('Suprimentos Modelo Ltda', '22333444000192', '49999990002', 'vendas@modelo.test', 'Av. Modelo, 200')
ON DUPLICATE KEY UPDATE nome = VALUES(nome);
```

## Consulta — estoque mínimo

Arquivo: `database/queries.sql` — linhas 10–12.

Seleciona produtos ativos com saldo menor ou igual ao mínimo.

```sql
-- Produtos no estoque mínimo ou abaixo dele
SELECT id, nome, quantidade, estoque_minimo FROM produtos
WHERE ativo = TRUE AND quantidade <= estoque_minimo ORDER BY quantidade;
```

## Autenticação

Arquivo: `backend/api/index.php` — linhas 26–31.

Consulta parametrizada, verificação de hash, renovação de sessão e geração de token CSRF.

```php
    if ($action==='login' && $method==='POST') {
        $a=payload(); $s=db()->prepare('SELECT id,nome,senha FROM usuarios WHERE email=? AND ativo=1'); $s->execute([trim((string)($a['email']??''))]); $u=$s->fetch();
        if (!$u || !password_verify((string)($a['senha']??''),$u['senha'])) out(['erro'=>'Credenciais inválidas'],401);
        session_regenerate_id(true); $_SESSION['user_id']=$u['id']; $_SESSION['nome']=$u['nome']; $_SESSION['csrf']=bin2hex(random_bytes(24));
        out(['nome'=>$u['nome'],'csrf'=>$_SESSION['csrf']]);
    }
```

## Inativação e reativação

Arquivo: `backend/api/index.php` — linhas 67–78.

Altera o status sem excluir o registro.

```php
    if ($action==='produto-inativar' && $method==='POST') {
        csrf(); $a=payload(); $id=positiveInt($a['id']??null,'id');
        $stmt=db()->prepare('UPDATE produtos SET ativo=0 WHERE id=? AND ativo=1'); $stmt->execute([$id]);
        if (!$stmt->rowCount()) out(['erro'=>'Produto inexistente ou já inativo'],404);
        out(['mensagem'=>'Produto inativado']);
    }
    if ($action==='produto-reativar' && $method==='POST') {
        csrf(); $a=payload(); $id=positiveInt($a['id']??null,'id');
        $s=db()->prepare('UPDATE produtos SET ativo=1 WHERE id=? AND ativo=0'); $s->execute([$id]);
        if (!$s->rowCount()) out(['erro'=>'Produto inexistente ou já ativo'],404);
        out(['mensagem'=>'Produto reativado']);
    }
```

## Movimentação transacional

Arquivo: `backend/api/index.php` — linhas 129–142.

Bloqueia o registro do produto, valida saldo e atualiza estoque e histórico na mesma transação; rejeita saída superior ao saldo.

```php
    if ($action==='movimentacoes' && $method==='POST') {
        csrf(); $a=payload(); $pid=positiveInt($a['produto_id']??null,'produto_id'); $q=positiveInt($a['quantidade']??null,'quantidade');
        $tipo=$a['tipo']??''; if (!in_array($tipo,['ENTRADA','SAIDA'],true)) out(['erro'=>'Tipo inválido'],422);
        $pdo=db(); $pdo->beginTransaction();
        $s=$pdo->prepare('SELECT quantidade,ativo FROM produtos WHERE id=? FOR UPDATE'); $s->execute([$pid]); $p=$s->fetch();
        if (!$p || !(int)$p['ativo']) { $pdo->rollBack(); out(['erro'=>'Produto inexistente ou inativo'],404); }
        if ($tipo==='SAIDA' && (int)$p['quantidade']<$q) { $pdo->rollBack(); out(['erro'=>'Estoque insuficiente'],422); }
        $new=(int)$p['quantidade']+($tipo==='ENTRADA'?$q:-$q);
        if ($new>2147483647) { $pdo->rollBack(); out(['erro'=>'Quantidade excede limite'],422); }
        $s=$pdo->prepare('UPDATE produtos SET quantidade=? WHERE id=?'); $s->execute([$new,$pid]);
        $s=$pdo->prepare('INSERT INTO movimentacoes(produto_id,usuario_id,tipo,quantidade,observacao) VALUES(?,?,?,?,?)');
        $s->execute([$pid,$uid,$tipo,$q,mb_substr(trim((string)($a['observacao']??'')),0,255)]);
        $pdo->commit(); out(['mensagem'=>'Movimentação registrada','saldo'=>$new],201);
    }
```

## Histórico

Arquivo: `backend/api/index.php` — linhas 125–128.

Relaciona produto e usuário e limita a consulta às 100 movimentações mais recentes por ID.

```php
    if ($action==='movimentacoes' && $method==='GET') {
        $sql='SELECT m.id,m.tipo,m.quantidade,m.observacao,m.criado_em,p.nome produto,u.nome usuario FROM movimentacoes m JOIN produtos p ON p.id=m.produto_id JOIN usuarios u ON u.id=m.usuario_id ORDER BY m.id DESC LIMIT 100';
        out(['movimentacoes'=>db()->query($sql)->fetchAll()]);
    }
```