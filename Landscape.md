## Aula 30/08/2017

a) 297  
b) 32  
c) 
* RabbitMQ: É o maior intermediário de mensagens com código livre do mundo, utilizando para comunicação entre aplicações ou até mesmo de micro serviços dentro de sistemas, muito importante para essa crescente neste formato de arquitetura.  
* Kafka: Utilizado para pipelines entre sistemas, além de streaming de dados. Como o Rabbit, bastante usado para comunicação entre aplicações e/ou módulos de uma aplicação, tendo um potencial grande de crescimento na crescente de micro serviços.  
* Jaeger: Utilizado para monitoramento de sistemas, com foco em arquitetura baseada em micro serviços. Funciona como um BI voltado ao monitoramento. Com cálculos tanto estimados quanto coletados, informa através de uma interface, como anda o desempenho de um sistema específico.  
* Graylog: Utilizado para o gerenciamento de logs de sistema, tem seu foco voltado originalmente para o DevOps e controle mais aprofundado de uso do software. Além de capturar todas as exceções, com o controle apurado de logs ele consegue entender todo o uso por parte do usuário e evidenciar problemas.  
* Kong:  Funcionando sobre o nginx, é como uma plataforma de extensão para as capacidades do nginx, que funciona através de um conjunto de módulos extras feitos sobre o nginx. Programado em lua, é possível através de um plugin chamado lua-nginx-module. Essas capacidades aumentadas transformar um simples servidor nginx em uma plataforma de empoderamento de micro serviços, com o gerenciamento dos módulos, e uma abstração do banco de dados para controle facilitado.  
* TeamCity: Ferramenta gratuita de integração contínua, que roda os testes unitários previamente construídos, além de controlar a organização de branchs do projeto em que estiver inserida. Além disso, possui arquitetura escalável, integração contínua e entrega contínua de código previamente programada. Apesar disso tudo, possui configuração simplificada e rápida para que o uso seja imediato.  
* Scaleway: Serviço de cloud em SSD com pagamento baseado em uso. Conforme mais processamento for requisitado, ou controle de dados seja necessário, novos planos são oferecidos. Concorrente de serviços como AWS e Google Cloud Plataform. Além disso, possui pagamentos calculados por hora.  
* VMWare: Plataforma com diversos serviços, onde o foco é a virtualização para desktop. Possui serviços de automação, BI, integração entre aplicações, infraestrutura para controle de software e IOT, dentre outras. Cada uma delas oferece serviços baseados em cloud. Além disso, possui virtualização de BigData, recursos de recuperação em caso de desastres, segurança, data center, dentre outros.  
* DigitalReBar: Focalizado em provisionar controle de bancos de dados de forma simples, rápida e aberta ao uso de qualquer instituição ou pessoa. Oferece infraestrutura voltada a APIs, configuração de sistemas operacionais, controle de estrutura física e de software, dentre outros serviços. Em sua segunda versão, apresenta forma hibrida com a utilização de containers. Possui recursos voltados a diminuição da necessidade de hardware na infraestrutura física da empresa.  
* Netflix OSS Eureka: Controle de balanceamento de carga para serviços na camada intermediária onde o ELB da AWS não atende, já que ele trata apenas da camada de exposição de tráfego final. Ele oferece gerenciamento do tráfego destas camadas, com relatórios completos de desempenho.  
d)  
* App Definition & Development  
  * Database & Data WareHouse - PostgreSQL  
  * Streaming - Amazon Kinesis  
  * SCM - BitBucket  
  * Registry Services - Google Registry  
  * Application Definition - Bitnami  
* Orchestration & Management  
  * Scheduling & Orchestration - Docker Swarm  
  * Coordination & Service Discovery - Hyperbahn  
  * Service Managment - Kong  
* Runtime 
  * Cloud-Native Storage - NetApp  
  * Container Runtime - ContainerD  
  * Cloud-Native Network  - VMWare NSX  
* Provisioning  
  * Bare Metal - ScaleWay  
  * Infr. Automation - Infrakit   
  * Host Management/Tooling - RunDeck  
  * CI/CD - Bamboo  
  * CI/CD Security - Notary  
* Public Cloud - AWS  
* Plataforms  
  * PaSS/Container - Docker  
  * Severless/Event-Based - AWS Lambda  
* Observability & Analysis  
  * Monitoring - AWS CloudWatch  
  * Logging - GrayLog  
  * Tracing - Jaeger  
  
## Atividade Supervisionada 30/08/2017

O conhecimento de diversas ferramentas é obrigatório para a criação de um software de qualidade, já que a escolha delas faz parte do conhecimento de um engenheiro de software, e muitas são as variáveis dessa escolhe. Além de funcionamento, complexidade, tempo de aprendizagem, dentre outros, temos também o plano de negócio de cada uma delas, já que algumas são de companhias privadas. Outro ponto a se levar em consideração nesse momento é como elas funcionam em conjunto e se a equipe do projeto vai se adaptar bem a cada uma.  
Com isso, sabemos que vários pequenos pontos são pensados durante a identificação das ferramentas usadas durante o projeto. Então, um dos nossos pontos de interesse deve ser em conhecer mais ferramentas, e as crescentes presentes no mercado, para que a utilização seja sempre otimizada em relação à equipe, que é o foco de cada tecnologia, já que o convívio vai ser maior por parte deles do que por parte da gerência. Nisso, é obrigatório acompanhar o andamento da tecnologia.  
Entretanto, não podemos nos esquecer que cada uma das tecnologias aqui são outras interpretações de tecnologias já existentes, e todo cuidado é pouco na hora da migração de uma ferramenta para outra, pensando tanto na produtividade quanto nos riscos envolvidos. Pensando nisso, voltamos o ponto da seleção de cada um dos serviços, já que o risco da mudança é constante durante o projeto.  
Ficou claro que um bom engenheiro deve conhecer, além do funcionamento por trás da tecnologia, as opções que o mercado oferece para atender a necessidade do projeto, para que todo o grupo se adeque da melhor forma ao projeto, e ofereça um software de qualidade ao fim do projeto. Estar atento às novas tecnologias é um trabalho constante do profissional de TI, e o mercado acompanha esse fluxo, portanto é imprescindível manter-se atualizado em tudo o que é possível com cada ferramenta disponível.