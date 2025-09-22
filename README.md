# Exercicios-Algebra-Relacional


1 Com base no esquema textual do banco, apresentado abaixo:
• Empregado (RG, sexo, dt nasc, pnome, unome, rua, cidade, estado, salario, dnum, supRG)
– supRG references Empregado(RG)
– dnum references departamento(dnum)
• Departamento (dnum, dnome, gerRG, dt inicio)
– gerRG references Empregado(rg)
• Projeto (pnum, pnome,localiza¸c˜ao,dnum)
– dnum references Departamento(dnum)
• Dependente (dep nome, dep sexo, dep dt nasc, empRG)
– empRG references Empregado(RG)
• Trabalha em (RG,pnum,horas)
– RG references Empregado(RG)
– pnum references Projeto(pnum)
• Localizacao (localizacao,dnum)
– dnum references Departamento(dnum)
Resolva as seguintes consultas em ´algebra relacional:
1. Retorne os empregados que trabalham no departamento 5
SELECT *
FROM Empregado
WHERE dnum = 5;
Para encontrar todos os empregados do departamento 5, a gente simplesmente filtra a tabela Empregado pela condição dnum = 5.
σ(dnum=5)(Empregado)
3. Retorne os empregados com sal´ario maior que 3000,00
4. Retorne os empregados que trabalham no departamento 5 e tˆem sal´ario maior que 3000,00
5. Retorne os empregados que trabalham no departamento 5 e tˆem sal´ario maior que 3000,00 ou que trabalham
no departamento 4 e tˆem sal´ario maior que 2000,00
6. Retorne o primeiro nome e o sal´ario de cada empregado
7. Retorne o primeiro nome e o sal´ario dos empregados que trabalham no departamento 5
8. Retorne o RG de todos os empregados que trabalham no departamento 5 ou supervisionam diretamente um
empregado que trabalha no departamento 5
9. Retorne os primeiros nomes de empregados que s˜ao iguais a nomes de dependentes
10. Retorne todas as combina¸c˜oes de primeiro nome de empregados e nome de dependentes
11. Retorne os nomes dos empregados e de seus respectivos dependentes
12. Retorne o nome do gerente de cada departamento
13. Retorne todas as localiza¸c˜oes de cada departamento usando jun¸c˜ao natural
14. Retorne o nome do empregado e o nome de cada projeto que ele trabalha
1
15. Retorne o nome dos empregados que trabalham em algum projeto controlado pelo departamento 5
16. Retorne o n´umero de empregados da empresa
17. Retorne o n´umero do departamento e o n´umero de empregados de CADA departamento da empresa
18. Retorne o n´umero do departamento e a m´edia do sal´ario dos empregados de CADA departamento da empresa
19. Retorne o nome e o endere¸co de todos os empregados que trabalham no departamento ‘Pesquisa’
20. Para cada projeto localizado em ‘Londrina’, retorne o n´umero do projeto, o n´umero do departamento que o
controla, e o nome e sexo do gerente do departamento
Fonte: Cunha, J. A.; Lista de Exerc´ıcios de ´Algebra Relacional
