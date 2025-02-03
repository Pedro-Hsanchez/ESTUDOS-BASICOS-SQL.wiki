/* Criando o banco de dados */
CREATE DATABASE projeto;

/* Conectando-se ao banco */
USE projeto;

/* Criando a tabela de clientes */
CREATE TABLE cliente (
      nome VARCHAR(30),
      sexo CHAR(1),
      email VARCHAR(30),
      cpf INT(11),
      telefone VARCHAR(30),
      endereco VARCHAR(100)
);

/* Verificando as tabelas do banco */
SHOW TABLES;

/* Descobrindo como é a estrutura de uma tabela */
DESC cliente;

/* Tipagem de tabelas de banco de dados */
-- Para caracteres literais: VARCHAR e CHAR
-- Para números: FLOAT e INT
-- Para textos longos: TEXT
-- Para fotos e arquivos: BLOB

/* Diferença entre CHAR e VARCHAR */
-- Os caracteres do CHAR não variam. Mesmo que o espaço descrito não seja utilizado, ele ainda ocupa aquele espaço, consumindo mais bytes no banco de dados.
-- O VARCHAR varia, utilizando apenas os espaços preenchidos e eliminando os espaços em branco, não ocupando bytes extras.
-- Momentos para usar CHAR: quando sabemos que o valor não irá mudar, pois é mais performático. Exemplos: sexo, estado.

/* Diferença entre FLOAT e INT */
-- FLOAT: números reais (ex: 1345.899, 133466.89)
-- INT: números inteiros (ex: 10, 500, 8000). O maior número de dígitos no tipo INT é 11.
-- Números que não necessitam de cálculos podem ser tipados como VARCHAR (permite cadastrar mais caracteres).

/* Sintaxe básica de inserção - INSERT INTO TABELA... */
-- OBS: Quando insiro um número na tabela sem '', ele é tratado como número e pode realizar operações matemáticas. Quando uso '', ele é tratado como literal e não pode realizar operações.

/* FORMA 01 - OMITINDO AS COLUNAS (forma mais arriscada de inserir coluna) */
INSERT INTO CLIENTE VALUES('JOAO','M','JOAO@GMAIL.COM',988638273,'22923110','MAIA LACERDA - ESTACIO - RIO DE JANEIRO - RJ');

/* FORMA 02 - COLOCANDO AS COLUNAS (melhor forma de inserir colunas) */
INSERT INTO CLIENTE(NOME,SEXO,ENDERECO,TELEFONE,CPF) VALUES('LILIAN','F','SENADOR SOARES - TIJUCA - RIO DE JANEIRO - RJ','947785696',887774856);

/* O comando SELECT */
SELECT NOW() AS DATA_HORA, 'pedro' AS ANALISTA;
SELECT 'felipe mafra';
SELECT 'banco de dados';

/* Alias de colunas */
SELECT nome, sexo, email, endereco FROM cliente;
SELECT * FROM cliente; -- Puxa todas as informações do banco de dados da tabela selecionada
SELECT nome, sexo, email, endereco, NOW() AS data_hora FROM cliente;

/* Filtrando dados com WHERE e LIKE */
SELECT nome, sexo FROM cliente WHERE sexo = 'm';
SELECT nome, endereco FROM cliente WHERE sexo = 'f';
-- empty set = vazio

/* Utilizando o LIKE */
SELECT nome, sexo FROM cliente WHERE endereco LIKE 'rj'; -- Errado, resultará em empty set
SELECT nome, sexo FROM cliente WHERE endereco LIKE '%rj'; -- Correto, usa o coringa %

-- O coringa % é usado no começo quando a palavra que buscamos está no final (ex: '%rj').
-- Quando buscamos algo no começo, usamos 'avenida%'.
-- Quando buscamos no meio, usamos '%costa%'.
