**Objetivo**

Os bancos de dados não são uma tecnologia nova, e as necessidades que eles atendem são tão antigas quanto a própria computação. O primeiro banco de dados computadorizado foi criado no início da década de 1960. Desde então, a tecnologia progrediu rapidamente. Atualmente, com novos tipos de tecnologia e novas formas de registrar informações, os dados surgem em todos os formatos e tamanhos. Para lidar com isso, são necessários vários formatos para armazenar e acessar esses dados.

Neste módulo, você aprenderá o que é um banco de dados e quais formas ele pode assumir. Será dada atenção especial à finalidade dos diferentes tipos de bancos de dados, com ênfase em seus pontos fortes e fracos.

Tópicos do módulo
Este módulo está dividido em uma série de lições. Cada lição aborda um tópico diferente. À medida que você completa cada lição, os resultados de aprendizagem do módulo ficarão mais consolidados. No final deste módulo, haverá uma breve Verificação de Conhecimento.

**Introdução teórica**

O que é um banco de dados?

Sistemas de Gerenciamento de Banco de Dados (SGBD)

Bancos de dados relacionais

Transações de banco de dados

Bancos de dados não relacionais

Verificação de Conhecimento: Conceitos Básicos de Banco de Dados

Resultados de aprendizagem
Este módulo contém uma série de resultados de aprendizagem para ajudar a garantir que você seja capaz de atingir certos objetivos. Ao final desta lição, você será capaz de:

Explicar o que é um banco de dados, incluindo alguns de seus usos típicos e sua arquitetura.

Descrever a estrutura básica de um banco de dados relacional.

Definir uma transação de banco de dados e explicar como os bancos de dados transacionais mantêm a integridade dos dados.

Identificar e descrever alguns bancos de dados não relacionais, incluindo o papel que desempenham como tecnologia.

O que é um banco de dados?

Introdução
Você pode não perceber, mas é provável que interaja com bancos de dados diariamente. Na verdade, os bancos de dados são uma parte enorme do nosso mundo cada vez mais orientado por dados. Eles fornecem armazenamento, busca e recuperação eficientes de dados importantes em organizações de todos os tamanhos.

Nesta lição, você abordará os seguintes tópicos:

Definição de um banco de dados

Exemplos de bancos de dados

Arquitetura de banco de dados

Definição de um banco de dados
O que exatamente é um banco de dados? Por que os usamos e que problemas eles resolvem? Toda informação armazenada em um computador é considerada um banco de dados?

Banco de Dados
Uma coleção geralmente grande de dados organizados especialmente para busca e recuperação rápidas (como por um computador).
Fonte: Merriam-Webster

Vamos analisar um pouco mais essa definição. Os dados dentro dos bancos de dados são organizados para busca e recuperação rápidas. A forma como isso é realizado será abordada em lições posteriores, mas, por enquanto, você deve ter em mente que este é um conceito-chave ao discutir bancos de dados. Se uma organização não pode acessar seus dados de forma rápida e eficiente, os dados se tornam inúteis. Os computadores são usados para o gerenciamento de bancos de dados porque são projetados para processar dados muito mais eficientemente do que os humanos.

Exemplos de banco de dados
Agora que você sabe a definição de um banco de dados, aqui estão algumas formas como você pode estar usando bancos de dados. Ao ler os exemplos, considere a definição acima e como ela se relaciona.

Aplicativos de previsão do tempo
No passado, as pessoas tinham que assistir TV ou ler o jornal para saber a previsão do tempo. Hoje em dia, é fácil apenas abrir seu telefone ou computador e obter uma previsão detalhada para os próximos dez dias. As empresas de meteorologia usam modelos de previsão complexos que dependem de vários fatores, e os dados que alimentam esses modelos devem ser armazenados em bancos de dados. A demanda por previsões do tempo em tempo real significa que esses dados devem ser acessados com eficiência.
(uma imagem da previsão do tempo para a Antártida)

Serviços de streaming de vídeo
Os serviços de streaming de vídeo online usam bancos de dados para armazenar muitos tipos diferentes de dados. Os dados são gerados de várias maneiras. Por exemplo, seu histórico de visualização e preferências podem ser combinados com dados criados quando novos conteúdos são lançados na plataforma. Juntos, isso cria um poderoso rastro digital e é usado pelas empresas proprietárias da plataforma para fazer recomendações. Considerando todos esses fatores, é fácil imaginar a enorme escala dos dados gerenciados pelos serviços de streaming.
(uma imagem mostrando algumas das empresas de streaming de vídeo online mais populares)

Comércio eletrônico (eCommerce)
As compras online tornaram-se cada vez mais populares nos últimos anos. Os varejistas online usam bancos de dados para armazenar informações de produtos, incluindo o nome, preço, quantidade, disponibilidade e descrição de cada produto. Esses dados devem ser precisos e fáceis de recuperar rapidamente para que um site de eCommerce funcione sem problemas.
(uma imagem mostrando uma mão usando um celular com um cartão de crédito ao lado, indicando comércio eletrônico)

Componentes Arquitetônicos Básicos de um Banco de Dados
A arquitetura de um banco de dados consiste em vários componentes-chave que trabalham juntos para armazenar, organizar e gerenciar dados com eficiência.

Camada de Armazenamento:
É onde os dados reais residem — em disco ou na memória. Inclui arquivos que armazenam tabelas, índices e logs. O mecanismo de armazenamento gerencia como os dados são gravados e lidos a partir da mídia física.

Motor do Banco de Dados:
O componente central responsável pelas tarefas de processamento de dados, como execução de consultas, indexação, gerenciamento de transações e controle de concorrência. Ele garante a integridade dos dados e o desempenho eficiente das consultas.

Processador de Consultas:
Esta camada interpreta SQL ou outras linguagens de consulta. Inclui o analisador (que verifica a sintaxe da consulta), o otimizador (que determina o plano de execução mais eficiente) e o executor (que executa o plano).

Gerenciador de Transações:
Lida com transações para manter as propriedades ACID — Atomicidade, Consistência, Isolamento e Durabilidade. Ele coordena commits, rollbacks e recuperação em caso de falha.

Catálogo de Metadados (Catálogo do Sistema):
Armazena metadados sobre a estrutura do banco de dados, como definições de tabelas, tipos de colunas, índices, restrições e permissões de usuários. É essencialmente os "dados sobre os dados".

Gerenciador de Conexões:
Gerencia conexões de clientes, autenticação e comunicação entre usuários/aplicações e o servidor de banco de dados.

Database Management Systems (DBMS)
Introduction
A Database Management System (DBMS) is used to manage a database. A DBMS enables users to create, read, update, delete, and secure data within a database. It essentially serves as an interface between the database and the end-user or application.

In this lesson, you will explore the following topics regarding database management systems:

[What can a DBMS do?](https://orbit.starburst.io/path/starburst-certified-seller/database-basics/15327#what)
[Components of a DBMS](https://orbit.starburst.io/path/starburst-certified-seller/database-basics/15327#components)
What can a DBMS do?
A DBMS may support the following administrative tasks:

Configuring authentication and authorization
This includes configuring user accounts, defining access policies, and modifying restrictions. These operations allow administrators to limit access to underlying data, control user actions, and manage users in databases.

Providing data backup
A DBMS can simplify the database backup process by providing a simple interface to manage backups. 

Performance tuning
By using integrated tools, a DBMS can monitor the performance of databases and enable users to tune databases by creating optimized indexes. This reduces I/O to optimize SQL queries, enabling the best performance from the database.

Data recovery
A DBMS provides a recovery platform with the necessary tools to fully or partially restore databases to their previous state.

Centralized data viewing
A DBMS provides a centralized view of data that can be accessed by multiple users in a secure manner. 

Features of a DBMS
A Database Management System is a complex component of the data ecosystem and has many integrated pieces that allow it to function as intended. A typical enterprise-grade Database Management System has the following features:

Storage engine
The storage engine is the core component of a DBMS. It interacts with the file system at an OS level to store data. All queries go through the storage engine. 

Query language
The DBMS must also provide an application programming interface (API) to access and modify the data, typically in the form of a query language. SQL is an example of such a query language.

Optimization engine
An optimization engine is used to parse queries and determine the best execution plan.  

Query processor
The query processor acts as the intermediary between the queries written by the end-user and the database. It interprets queries and makes them into actionable commands that can be understood by the database to perform the appropriate functionality.

Support for indexing
Indexes are special lookup data structures that can be used to speed up data retrieval. An index in a database is similar to an index in the back of a book, or a card catalog at a library.

Metadata catalog
The metadata catalog can also be referred to as the system catalog or database dictionary. It is a repository for all of the database objects that have been created. This repository is updated dynamically whenever an object is created within the database. This catalog is used to verify user requests for data. 

Log manager
The log manager is essential in managing data integrity, backup, and recovery. It keeps a record of all changes made to data managed by the DBMS, and ensures that the records are made efficiently and accurately. 

Data utilities
A DBMS typically includes an additional set of utilities for managing activities such as reorganization, runstats, backup and copy, recovery, integrity check, load data, unload data, and repair database.

Bancos de Dados Relacionais

Introdução
Nas lições anteriores, você aprendeu que os dados dentro de um banco de dados são organizados para busca e recuperação rápidas. Mas o que isso realmente significa? Dependendo da finalidade de um banco de dados, existem certas formas de estruturá-lo que permitirão que um computador encontre e reúna dados relevantes com eficiência. Isso pode ser ilustrado com um exemplo simples. Imagine que você trabalha como recepcionista em um consultório médico que possui apenas cópias físicas em papel dos prontuários dos pacientes. Cada vez que um paciente chega para uma consulta, você precisa buscar seu prontuário para entregar à enfermeira. Naturalmente, se os prontuários estiverem organizados em ordem alfabética pelo nome do paciente, seu trabalho se tornará muito mais fácil e rápido. Da mesma forma, a maneira como você estrutura um banco de dados pode facilitar para o computador "fazer seu trabalho".

Uma dessas formas de estruturar um banco de dados, de maneira relacional, será o tópico desta lição. Você aprenderá sobre bancos de dados relacionais através dos seguintes tópicos:

Bancos de dados relacionais: Colunas e linhas

O que é um banco de dados relacional? - Vídeo

Bancos de Dados Relacionais: Colunas e Linhas
Um banco de dados relacional ou tabular é um sistema que organiza os dados em relações predefinidas. Ele representa os dados como uma ou mais tabelas compostas de linhas e colunas. Na terminologia de banco de dados, as linhas são frequentemente chamadas de registros, enquanto as colunas são frequentemente chamadas de campos. Cada linha representa um objeto e as informações sobre esse objeto. Cada coluna representa um tipo de informação sobre todos os objetos na tabela.

Observe a imagem abaixo para uma representação visual da terminologia apresentada. A tabela contém dados sobre estudantes de uma universidade. Cada linha representa um estudante, e cada coluna representa um tipo de informação sobre esse estudante, como nome, sobrenome e endereço de e-mail.

(Imagem de uma tabela de exemplo: "students" com colunas: student_id, first_name, last_name, email, e linhas de dados)

De onde vem a parte "relacional"? Os bancos de dados relacionais permitem que várias tabelas sejam vinculadas de maneiras que espelham relações existentes no mundo real. Um esquema (schema) define como os dados são organizados e conectados dentro de um banco de dados relacional. Considere novamente a tabela students. Na realidade, existem muito mais categorias de dados dos estudantes do que as listadas na tabela. Alguns exemplos são sua grade horária, notas e professores. Embora você pudesse simplesmente colocar todas essas informações na tabela students, você acabaria com informações redundantes, algo que é desencorajado em bancos de dados relacionais. Diferentes categorias de dados recebem suas próprias tabelas, e então essas tabelas são relacionadas entre si por meio de uma estrutura ou esquema predefinido. Os relacionamentos facilitam consultar os dados e unir informações. Por exemplo, se você quisesse listar a grade horária de um estudante específico, poderia encontrar facilmente essa informação, mesmo que ela precise ser coletada de duas tabelas diferentes.

O que é um banco de dados relacional? - Vídeo
Vamos continuar com o exemplo da tabela students e imaginar que você está tentando construir um banco de dados relacional para armazenar informações dos estudantes de uma universidade. O vídeo a seguir descreve o processo de projetar tabelas para armazenar essas informações e chaves para distinguir entre os registros nas tabelas. Este vídeo também define os relacionamentos entre as tabelas em um banco de dados.

(Link ou referência a um vídeo explicativo)

O vídeo acima fornece um exemplo muito simples da estrutura de um banco de dados relacional na prática. Ele fornece uma maneira de apresentar a você os principais princípios em jogo ao considerar como esse tipo de banco de dados é usado. Use o resumo abaixo para revisar as principais ideias aprendidas no vídeo.

Termos Importantes

Os dados em um banco de dados relacional são armazenados em tabelas, compostas de linhas e colunas.

Um esquema (schema) define como os dados são organizados e conectados dentro de um banco de dados.

Cada tabela deve ter uma coluna chave, que atribui um identificador único a cada registro em uma tabela.

Existem diferentes tipos de chaves, duas das quais são primária e estrangeira.

Uma chave primária é usada para garantir que cada linha em uma tabela seja única.

Uma chave estrangeira pode ser uma ou mais colunas e é usada para fornecer uma ligação entre duas tabelas.

Uma chave natural é um tipo de chave única formada por atributos que existem e são usados no mundo externo fora do banco de dados.