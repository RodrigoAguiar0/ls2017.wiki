A ferramenta JArchitect realiza a análise estática do código a partir de um executável do projeto, ou a partir de um arquivo de configuração contido no repositório central.  

Algumas de suas funções são:
* Análise de complexidade ciclomática de cada unidade do software analisado, ou seja, cada classe contida no projeto;
* Análise de dependência entre unidades atômicas do projeto, como classes;
* Análise de imports realizados dentro do código com o fim de identificar imports desnecessários;
* Análise de acoplamento de código;
* Análise de code smelling, analisando quantidade de linhas por classe, tamanho de uma linha unitária e análise para identificar se ela segue os padrões definidos;
* Análise de boas práticas utilizadas no projeto, como nome de variáveis, uso correto de interfaces e herança;
* Análise de bugs e identificação deles no código;
* Visualização do local onde cada um dos problemas foi encontrado, dentro do projeto;
* Visualização de um gráfico de complexidade gerado, utilizando quadrados para representar cada classe;
* Visualização de histórico do código conforme as análises foram sendo feitas, com o intuito de servir como acompanhamento de mudanças e melhoria;
* Geração de relatório externo do código, com o resumo de tudo encontrado dentro do projeto;
* Cobertura de código por testes;
* Resultado de testes realizados no código;
* Porcentagem de uso de third-parties dentro do código;
* Também gera uma matriz de dependencia do projeto, referenciando quais foram as ferramentas utilizadas;
* É possível criar novas regras de análise, com o intuito de customizar sua experiência com o software;