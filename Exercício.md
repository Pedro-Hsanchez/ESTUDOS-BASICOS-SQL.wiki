CREATE DATABASE livraria;

/* Conectando-se ao banco */
USE livraria;

/* Criando a tabela de livros */
CREATE TABLE livros (
    nome_do_livro VARCHAR(30),
    nome_do_autor VARCHAR(30),
    sexo_do_autor CHAR(1),
    numero_de_paginas INT(5), -- Correção
    nome_da_editora VARCHAR(30),
    valor_do_livro FLOAT(10,2), -- Correção
    estado CHAR(2),
    ano_publicacao INT(4)
);

/* Verificando as tabelas do banco */
DESCRIBE livros;

/* Descobrindo como é a estrutura de uma tabela */
DESC cliente;

/* Inserindo as informações */
INSERT INTO livros (nome_do_livro, nome_do_autor, sexo_do_autor, numero_de_paginas, nome_da_editora, valor_do_livro, estado, ano_publicacao) 
VALUES('Cavaleiro Real', 'Ana Claudia', 'f', 465, 49.9, 'rj', 2009);

/* Consultas SQL */

-- 1 – Trazer todos os dados
SELECT * FROM livros;

-- 2 – Trazer o nome do livro e o nome da editora
SELECT nome_do_livro, nome_da_editora FROM livros;

-- 3 – Trazer o nome do livro e a UF dos livros publicados por autores do sexo masculino
SELECT nome_do_livro, estado FROM livros WHERE sexo_do_autor = 'M';

-- 4 - Trazer o nome do livro e o número de páginas dos livros publicados por autores do sexo feminino
SELECT nome_do_livro, numero_de_paginas FROM livros WHERE sexo_do_autor = 'F';

-- 5 – Trazer os valores dos livros das editoras de São Paulo
SELECT nome_do_livro, valor_do_livro FROM livros WHERE estado = 'SP';

-- 6 – Trazer os dados dos autores do sexo masculino que tiveram livros publicados por São Paulo ou Rio de Janeiro (Questão Desafio)
SELECT nome_do_autor, sexo_do_autor, estado FROM livros WHERE sexo_do_autor = 'M' AND (estado = 'SP' OR estado = 'RJ');

/* Tabela Verdade */
-- Para o AND ser verdadeiro, ambas as condições precisam ser verdadeiras.
-- Para o OR ser verdadeiro, apenas uma condição precisa ser verdadeira.
