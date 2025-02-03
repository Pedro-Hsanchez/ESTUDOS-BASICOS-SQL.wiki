SELECT COUNT(*) FROM FUNCIONARIOS;

-- Traga os funcionários que trabalhem no departamento de filmes ou no departamento de roupas
SELECT * FROM FUNCIONARIOS WHERE departamento = 'Roupas' OR departamento = 'Filmes';

-- Ordem para saber qual é o maior para buscar primeiro
SELECT COUNT(*), departamento FROM FUNCIONARIOS GROUP BY departamento ORDER BY 1;

-- Lista das funcionárias do departamento de filmes ou lar
SELECT * FROM FUNCIONARIOS WHERE (departamento = 'Lar' AND sexo = 'Feminino') OR (departamento = 'Filmes' AND sexo = 'Feminino');

-- Traga os funcionários do sexo masculino ou os funcionários que trabalhem no setor Jardim
SELECT * FROM FUNCIONARIOS WHERE sexo = 'Masculino' OR departamento = 'Jardim';
