## Visual VM - Atividade Supervisionada 18/10/2017


Foi utilizado o software Astah Community na análise dinâmica do VisualVM, e todos os dados retirados e funcionalidades identificadas, foram através dessa análise. Além disso, os screenshots foram retirados da análise deste produto também.
Funcionalidades Encontradas:  

* Informações do sistema em um overview, contendo PID, host, classe Main, argumentos, home do Java local, versão do java local, jvm local e flags.  
* Definição de argumentos que o JVM está utilizando enquanto o sistema está operando.  
* Propriedade do sistema, como país do usuário, arquitetura do sistema, e diversas outras definições que o software utiliza em sua configuração.  
* Possui uma aba chamada Monitor, que apresenta 4 gráficos de monitoramento de recurso. São eles: CPU, memória, classes e threads. Cada um deles é formado por alocação de recursos em um de seus eixos, nas devidas unidades de medida de cada recursos, e tempo local do sistema no outro eixo. O gráfico de memória em especial, pode ser alterado para visualização de recursos alocados em heap ou metaspace.  
* Possui uma aba chamada threads, onde cada thread utilizada pelo sistema é definida, além de informações extras de cada uma delas, como: Nome, tempo rodando sem parar, tempo total rodado, e estado atual (rodando, dormindo, esperando, estacionado, monitorando).  
* Possui uma aba chamada Sampler, que define outras opções a serem acessadas. São elas: CPU, memória e stop. CPU  define quais são os usos de CPU no momento. Memória, define quais classes estão utilizando memória no momento, além de informações de porcentagem total de memória, bytes usados e instancias. Além disso, possui informações a respeito de threads alocadas em classes, com número de bytes alocados total, em porcentagem do total e por segundo.  
* Possui uma aba chamada Profiler, para que definições da execução do software sejam feitas.

### Screenshots de funcionamento

![](https://raw.githubusercontent.com/RodrigoAguiar0/ls2017/master/VisualVM/Visualvm1.jpg)
![](https://raw.githubusercontent.com/RodrigoAguiar0/ls2017/master/VisualVM/Visualvm2.jpg)
![](https://raw.githubusercontent.com/RodrigoAguiar0/ls2017/master/VisualVM/Visualvm3.jpg)
![](https://raw.githubusercontent.com/RodrigoAguiar0/ls2017/master/VisualVM/Visualvm4.jpg)
![](https://raw.githubusercontent.com/RodrigoAguiar0/ls2017/master/VisualVM/Visualvm5.jpg)
