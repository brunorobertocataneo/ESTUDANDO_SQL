# Estudos de SQL

Repositório de exercícios de modelagem e SQL para banco de dados relacional. Os estudos incluem criação de tabelas, chaves, operações de consulta e alteração de dados, filtros e junções.

## Exemplo · Ficha médica

- [Script SQL](FICHA_MEDICA/FICHA_MEDICA.sql) — criação do banco de estudo e das tabelas.
- [Modelo do MySQL Workbench](FICHA_MEDICA/FICHA_MEDICA.mwb) — arquivo editável de modelagem.
- [Diagrama em PDF](FICHA_MEDICA/FICHA_MEDICA_DIAGRAMA.pdf) — visualização do modelo.

Para explorar o exemplo, abra o script no MySQL Workbench e execute-o em uma instância local de estudo.

### Consultas de exemplo

Após criar o banco, use `USE HOSPITAL;` na sessão do MySQL. O script cria somente a estrutura: sem registros de estudo, as consultas abaixo retornam zero linhas. Utilize apenas dados fictícios.

Listar consultas com os respectivos pacientes e médicos:

```sql
SELECT c.NRO_CONSULTA, c.DATA_CONSULTA, p.NOME_PACIENTE, m.NOME_MEDICO
FROM CONSULTA AS c
JOIN PACIENTE AS p ON p.ID_PACIENTE = c.ID_PACIENTE
JOIN MEDICO AS m ON m.NRO_MEDICO = c.NRO_MEDICO
ORDER BY c.DATA_CONSULTA, c.NRO_CONSULTA;
```

Contar exames por consulta, incluindo consultas sem exames:

```sql
SELECT c.NRO_CONSULTA, COUNT(ce.ID_EXAME) AS TOTAL_EXAMES
FROM CONSULTA AS c
LEFT JOIN CONSULTA_EXAME AS ce ON ce.NRO_CONSULTA = c.NRO_CONSULTA
GROUP BY c.NRO_CONSULTA
ORDER BY c.NRO_CONSULTA;
```

O `LEFT JOIN` preserva consultas sem exames; `COUNT(ce.ID_EXAME)` retorna zero nesses casos, ao contrário de `COUNT(*)`.

**Atenção:** o script de criação não é idempotente. Executá-lo novamente em um banco já criado pode gerar erros de objetos existentes. Não apague um banco com dados para repetir o exercício.
