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

