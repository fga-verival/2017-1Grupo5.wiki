### Sumário
### Introdução
 
### Teste de Desempenho
A partir da ferramenta interna do Ruby on Rails para teste de performance possui oito métricas[1]. As métricas escolhidas para o teste de performance foram quatro, listadas abaixo:

* Wall Time
Faz a medição real do tempo decorrido durante o teste de performance. Wall Time é afetado por qualquer outro processo que esteja rodando concorrentemente.

Justificativa: Essa métrica é sempre importante para verificar se outros processos que rodam simultaneamente interferem de maneira significativa. Por vezes um servidor comporta não apenas o deploy da aplicação, mas também outros processos que podem ou não fazer parte da aplicação e/ou podem ser separados do mesmo servidor.

* Process Time
Mede o tempo usado pelo processo. Diferentemente do Wall Time, essa métrica não é afetada por processos concorrentes. Então, é provável que o tempo gasto pelo processo seja constante independente da carga da máquina.

Justificativa: Aqui é importante ter uma medida para comparar com a medição em Wall Time e verificar se a diferença é muito significante.

* Memory
Mede a quantidade de memória usada para o teste de performance.

Justificativa: A quantidade de uso de memória é importante para a tomada de diversas decisões para uma aplicação, principalmente quando ela é escalável. 

* Objects
Faz a medição do número de objetos criados no tempo de execução do teste de performance.

Justificativa: A quantidade de objetos pode indicar alguma anomalia que auxilia num provável consumo excessivo de memória e, por isso, é importante sua análise.

### Processo
### Conclusão
