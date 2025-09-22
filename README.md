# Exercicios-Algebra-Relacional
Exercicios de Algebra
1.Retorne os empregados que trabalham no departamento 5


SELECT *
FROM Empregado
WHERE dnum = 5;

2. Retorne os empregados com salário maior que 3000,00

SELECT *
FROM Empregado
WHERE salario > 3000.00;

3.Retorne os empregados que trabalham no departamento 5 e tˆem sal´ario maior que 3000,00

SELECT *
FROM Empregado
WHERE dnum = 5 AND salario > 3000.00;

4.Retorne os empregados que trabalham no departamento 5 e tem salario maior que 3000,00 ou que trabalham no departamento 4 e tem salario maior que 2000,00

SELECT *
FROM Empregado
WHERE (dnum = 5 AND salario > 3000.00) OR (dnum = 4 AND salario > 2000.00);

5.Retorne o primeiro nome e o salario de cada empregado

SELECT pnome, salario
FROM Empregado;

6.Retorne o primeiro nome e o salario dos empregados que trabalham no departamento 5

SELECT pnome, salario
FROM Empregado
WHERE dnum = 5;

7.Retorne o RG de todos os empregados que trabalham no departamento 5 ou supervisionam diretamente um empregado que trabalha no departamento 5

SELECT RG
FROM Empregado
WHERE dnum = 5
UNION
SELECT supRG
FROM Empregado
WHERE dnum = 5;

8.Retorne os primeiros nomes de empregados que s˜ao iguais a nomes de dependentes

SELECT E.pnome
FROM Empregado AS E
JOIN Dependente AS D ON E.pnome = D.dep_nome;

9.Retorne todas as combinações de primeiro nome de empregados e nome de dependentes

SELECT E.pnome, D.dep_nome
FROM Empregado AS E, Dependente AS D;

10.Retorne os nomes dos empregados e de seus respectivos dependentes 

SELECT E.pnome, D.dep_nome
FROM Empregado AS E
JOIN Dependente AS D ON E.RG = D.empRG;

11.Retorne o nome do gerente de cada departamento

SELECT E.pnome, E.unome, D.dnome
FROM Empregado AS E
JOIN Departamento AS D ON E.RG = D.gerRG;

12.Retorne todas as localizações de cada departamento usando junção natural
SELECT *
FROM Departamento NATURAL JOIN Localizacao;

13.Retorne o nome do empregado e o nome de cada projeto que ele trabalha

SELECT E.pnome, P.pnome
FROM Empregado AS E
JOIN Trabalha_em AS T ON E.RG = T.RG
JOIN Projeto AS P ON T.pnum = P.pnum;

14.Retorne o nome dos empregados que trabalham em algum projeto controlado pelo departamento 5

SELECT E.pnome
FROM Empregado AS E
JOIN Trabalha_em AS T ON E.RG = T.RG
JOIN Projeto AS P ON T.pnum = P.pnum
WHERE P.dnum = 5;

15. Retorne o numero de empregados da empresa
    
SELECT COUNT(RG)
FROM Empregado;

16.Retorne o numero do departamento e o numero de empregados de CADA departamento da empresa 

SELECT dnum, COUNT(RG)
FROM Empregado
GROUP BY dnum;

17.Retorne o numero do departamento e a media do salario dos empregados de CADA departamento da empresa

SELECT dnum, AVG(salario)
FROM Empregado
GROUP BY dnum;

18.Retorne o nome e o endere¸co de todos os empregados que trabalham no departamento ‘Pesquisa’

SELECT E.pnome, E.unome, E.rua, E.cidade, E.estado
FROM Empregado AS E
JOIN Departamento AS D ON E.dnum = D.dnum
WHERE D.dnome = 'Pesquisa';

19.Para cada projeto localizado em ‘Londrina’, retorne o numero do projeto, o numero do departamento que o controla, e o nome e sexo do gerente do departamento

SELECT P.pnum, P.dnum, E.pnome, E.unome, E.sexo
FROM Projeto AS P
JOIN Departamento AS D ON P.dnum = D.dnum
JOIN Empregado AS E ON D.gerRG = E.RG
WHERE P.localizacao = 'Londrina';
