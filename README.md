# tabela-de-livros-post-greesql
-- Tabela de autores
CREATE TABLE autores (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

-- Tabela de livros
CREATE TABLE livros (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    id_autor INTEGER REFERENCES autores(id),
    preco NUMERIC(8,2) NOT NULL,
    estoque INTEGER DEFAULT 0
);

-- Tabela de vendas
CREATE TABLE vendas (
    id SERIAL PRIMARY KEY,
    id_livro INTEGER REFERENCES livros(id),
    quantidade INTEGER NOT NULL,
    data_venda DATE DEFAULT CURRENT_DATE
);
