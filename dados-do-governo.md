Pelo [levantamento preliminar realizado](https://docs.google.com/spreadsheets/d/1qnamn8Tq_F0DNN19Xw0hNLq2Mh_mYP9WsynbCt2ECSE/edit#gid=2082442555) temos os seguintes campos comuns a todas as tabelas: `cd_anoexecucao`, `cd_despesa`, `cd_exercicio`, `cd_orgao`, `cd_unidade`. Um campo *string* livre (mantindo em NULL) pode ser adicionado para eventuais desambiguações para casos não previstos, `cd_auxiliar`.

```SQL
CREATE TABLE gastos_pmsp (
  id serial PRIMARY KEY,  -- chave de uso interno (joins e permalinks)
  -- campos utilizados em joins, buscas e micro-services:
  cd_anoexecucao integer NOT NULL, 
  cd_despesa integer NOT NULL, 
  cd_exercicio integer NOT NULL, 
  cd_orgao integer NOT NULL, 
  cd_unidade integer NOT NULL, 
  cd_auxiliar varchar(255),
  info   JSON, -- demais campos, variam de ano para ano 
  UNIQUE (cd_anoexecucao, cd_despesa, cd_exercicio, cd_orgao, cd_unidade, cd_auxiliar)
);

CREATE VIEW gastos_pmsp_formated AS  -- apenas exemplo! 
  WITH t AS (
    SELECT *, DATE info->>'datainicial' AS datainicial , DATE info->>'datafinal' AS datafinal
    FROM   gastos_pmsp
  ) SELECT *, to_char(datainicial, 'DD/MM/YYYY') AS datainicial_fmt,
              to_char(datafinal, 'DD/MM/YYYY') AS datafinal_fmt
    FROM t;
```

Essa proposta ainda precisa ser confirmada depois de uma avaliação com carga completa dos dados. 
É importante preservar os tipos de dados no JSON (ex. *string* ou *number*) e também criar uma *VIEW SQL* para "helper" de formatação de dados, como exemplificado com datas.

-----

Um levantamente similar e mais completo foi realizado em [okfn-brasil/gastos_abertos_dados](http://nbviewer.ipython.org/github/okfn-brasil/gastos_abertos_dados/blob/master/notebooks/Comparando%20dados%20de%20planejamento.ipynb)