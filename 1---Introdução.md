**O que é Engenharia de Dados**

* Responsável pela estrutura de dados da empresa: Manter, Desenvolver, Consolidar(Extrair/Ingerir) e Garantir Disponibilidade
* Desenvolver cargas de dados em Data WareHouse; DataLakes; Processos de ETL, ELT, Batch e Straming



**Big Data**

Dados produzidos de acordo com os 5 Vs: 
1. Velocidade
2. Volume
3. Variedade
4. Veracidade
5. Valor

**Dados Estruturados x Não Estruturados x SemiEstruturados**
* Dados Estruturados -> São dados armazenados em uma mesma estrutura. Ex: Planilhas Eletrônicas, Tabela SGBD
* Dados SemiEstruturados -> Estrutura Heterogênea. Possui uma estrutura com possibilidade evolutiva. Ex: XML, Json
* Dados Não estruturados -> Dados sem definição de estrutura. Não há metadados dos dados. É a maioria dos dados. Ex:Vídeos, imagens, E-mails.

**Cluster**
* Computação Distribuída -> Divide o processamento em vários computadores(nós).
  * Master -> Coordena, distribui, agenda
  * Slave -> Armazena, Processa

**Data WareHouse x Data Lake**
* Data Lake -> Suporta todo tipo de informação. Geralmente é construído em um sistema de arquivos distribuído (HDFS/Hadoop). Ex: Amazon RedShift, Google Query
* Data WareHouse -> Armazenar dados para fins analíticos para tomada de decisão. Suporta dados estruturais no modelo dimensional.

**Batch x Streaming x Interativo**
* Batch -> Dados são coletados e processados. 
* Streaming -> Dados processados em tempo real, a medida que são produzidos. 
     1. Evento : Dados ->
     2. Producer: Gerador -> Geração dos dados. Formulário de input
     3. Subscriber: Consome -> Um cientista de Dados, por exemplo.
  * Native -> Dados processados assim que chegam, sem esperar os demais dados.
  * Micro-Baching -> Dados são agrupados e processados em grupo(delay)
* Interativo -> Interface onde o processamento é requirido e o resultado é analisado.

**Teorema de CAP**
*Em um sistema de dados distribúido só pode garantir 2/3 propriedades.
1. Consistência -> Todos os nós na rede retornam a mesma versão dos dados.
2. Disponibilidade -> Todos os nós respondemm a leituras e escritas em um tempo razoável.
3. Partição tolerante a falhas -> Sistema continua a funcionar mesmo sem as informações (perdeu os dados).