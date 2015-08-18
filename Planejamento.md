# Planejamento

Tópicos para discussão durante a revisão final do planejamento e construção do Cuidando2:

* Decisões de interface e design:
   * [texto alinhando com mapa](Texto-alinhando-com-mapa).
* Modelagem de dados:
  * [tabelas de dados-fonte](dados do governo). 

-----
## Tarefas organizadas por módulos
Módulos, tarefas e responsáveis.

* [microservices do Gastos Abertos](https://github.com/okfn-brasil/gastos_abertos) ([endpoint em uso](http://demo.gastosabertos.org)): Documentação | Implementação | Testes.

* [módulo Vira-Lata no Gastos Abertos](https://github.com/okfn-brasil/viralata) ([endpoint em uso](http://cuidando.org.br:5002)): Documentação | Implementação | Testes.

* [módulo Viralata no Cuidando](https://github.com/okfn-brasil/viralata#protocol): Documentação | Implementação | Testes.

* [microservice Tagarela](https://github.com/okfn-brasil/tagarela) ([endpoint](http://cuidando.org.br:5002)): Documentação | Implementação | Testes.

* [microservice EsicLivre](https://github.com/okfn-brasil/esiclivre) ([endpoint](http://cuidando.org.br:5004)): Documentação | Implementação | Testes.

* GERAL (site): restante do Cuidando2. Documentação | Implementação | Testes.

Para "organização das tarefas no tempo", ver [*milestones*](https://github.com/okfn-brasil/cuidando2/milestones). 

##Tarefas implementadas por novo RH
Blocos de tarefas realizadas por RH complementar, em ordem mais provável de execução:

1. Documentação: ajudar e escrever a documentação do projeto e das APIs.

2. Lapidar a interface do site: precisaria saber de JavaScript e CSS. [issues candidatas](https://github.com/okfn-brasil/cuidando2/labels/cuidando2).

3. Auditar a parte de segurança: avaliação da  segurança nos processos Python e JavaScript, para auditar toda a parte de login. [ver também Encerramento](https://github.com/okfn-brasil/cuidando2/milestones/Encerramento).

4. Manutenção do módulo eSIC: precisaria entender de Python e Selenium.

5. Teste: testar tudo (o que não requer muito conhecimento) e fazer casos de teste automáticos (aí precisa entender um pouco de Python ou JavaScript). [ver também Encerramento](https://github.com/okfn-brasil/cuidando2/milestones/Encerramento).