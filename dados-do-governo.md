Pelo [leantamento preliminar realizado](https://docs.google.com/spreadsheets/d/1qnamn8Tq_F0DNN19Xw0hNLq2Mh_mYP9WsynbCt2ECSE/edit#gid=2082442555) temos os seguintes campos comuns a todas as tabelas: `cd_anoexecucao`, `cd_despesa`, `cd_exercicio`, `cd_orgao`, `cd_unidade`. Um campo *string* livre (mantindo em NULL) pode ser adicionado para eventuais desambiguações para casos não previstos, `cd_auxiliar`.

```SQL
CREATE TABLE 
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
```
