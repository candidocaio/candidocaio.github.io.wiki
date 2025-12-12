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

Transações em Banco de Dados

Introdução
Em um ambiente de banco de dados, uma transação é uma unidade de trabalho executada dentro de um sistema de gerenciamento de banco de dados contra um banco de dados. Em outras palavras, ela representa uma mudança dentro do banco de dados. O gerenciamento de transações é motivado por duas preocupações principais: o acesso simultâneo ao banco de dados por vários clientes e a resiliência a falhas do sistema. Nesta lição, você aprenderá mais sobre dados transacionais e os princípios com os quais eles devem estar em conformidade.

Você fará isso abordando os seguintes tópicos:

Dados Transacionais

Operações CRUD

Conformidade ACID

Normalização de Dados

Dados Transacionais
Os dados transacionais suportam as operações do dia a dia de um negócio. Enquanto os bancos de dados analíticos focam amplamente na agregação, os bancos de dados transacionais focam no registro de uma entidade por vez. Por exemplo, um banco de dados transacional pode registrar dados de usuários, dados de pedidos ou dados de pacientes. Em cada caso, o sistema atuará como um registro de entidades. Quando um novo usuário é adicionado, isso será incorporado ao banco de dados. Quando um novo pedido é criado, ele será adicionado. Quando um novo paciente é registrado ou seus detalhes mudam, isso será ajustado individualmente, registro por registro.

A seguir estão exemplos comuns de dados transacionais, embora esta lista possa ser facilmente estendida:

Compras - itens comprados por um cliente.

Créditos/Débitos - dinheiro adicionado ou subtraído de uma conta.

Empréstimo de Livro - uma biblioteca empresta livros a um usuário.

Assinaturas - um cliente assina um serviço.

Operações CRUD
É importante notar que as operações realizadas nas entidades em um banco de dados transacional seguem certas especificações. Independentemente de um sistema conter dados de usuário, de pedidos ou de pacientes, toda operação realizada irá CRIAR, LER (do inglês Read), ATUALIZAR (do inglês Update) ou EXCLUIR (do inglês Delete) um registro. Esse conjunto de operações é frequentemente referido pelo acrônimo CRUD. Por exemplo, um novo usuário pode ser criado quando é adicionado ao sistema. Quando um usuário do banco de dados acessa informações sobre esse usuário, os dados são lidos. Quando o usuário atualiza seu endereço ou número de telefone, os dados são atualizados, e quando esse usuário decide que gostaria de ser removido do sistema, o usuário é excluído.

Além disso, os bancos de dados transacionais geralmente têm a capacidade de reverter (rollback) ou desfazer uma transação se ela não foi concluída adequadamente. Esta é uma extensão adicional das operações CRUD, aplicando medidas de segurança e controles em torno das funções CRUD.

Conformidade ACID
Como os dados transacionais suportam as operações comerciais diárias, eles devem ser precisos e consistentes em todos os momentos. O esforço para garantir essa precisão e consistência é conhecido como integridade dos dados, e é um conceito-chave ao discutir bancos de dados transacionais. Para manter a integridade dos dados, os bancos de dados transacionais devem estar em conformidade com especificações conhecidas. Um padrão comum de conformidade é a conformidade ACID.

ACID é um acrônimo composto por quatro propriedades - Atômica, Consistente, Isolada e Durável. Juntas, elas formam um conjunto de princípios que garantem que as transações do banco de dados sejam processadas com confiabilidade. Vamos examinar cada uma delas com mais detalhes.

Atômica - Assim como os objetos físicos podem ser divididos em átomos, as transações podem ser divididas em partes menores. Quando um banco de dados é atômico, significa que se uma parte de uma transação falhar, toda a transação falha como resultado. Considere uma transferência de dinheiro de uma conta bancária para outra. Isso consiste em duas ações: retirar dinheiro da primeira conta e depositá-lo na segunda conta. Tratar essas transações como um evento singular garante que o dinheiro não será perdido nem criado se uma delas falhar.

Consistente - Os bancos de dados empregam regras de validação de dados para garantir que operem conforme o planejado. A consistência exige que apenas os dados que aderem às regras sejam gravados no banco de dados. Você provavelmente já experimentou regras de validação de dados ao preencher um formulário online com campos obrigatórios. Você não consegue enviar o formulário até preencher todos os campos obrigatórios.

Isolada - Os bancos de dados são grandes. A qualquer momento, é provável que estejam processando muitas transações simultaneamente. O princípio do isolamento refere-se à capacidade do banco de dados de processar cada uma das transações individualmente, sem a ameaça de uma interferir na outra. Um bom exemplo disso são as compras online. Suponha que você e outro cliente estivessem tentando obter o último par de sapatos de uma loja de comércio eletrônico específica. O isolamento garante que a pessoa que clicar primeiro no botão de compra será aquela que consegue os sapatos.

Durável - Os bancos de dados são projetados com a expectativa de que a tecnologia falhe de vez em quando. Planejar com antecedência ajuda a garantir que a falha seja gerenciada de maneira controlada e não termine em catástrofe. O princípio da durabilidade faz exatamente isso. Um banco de dados durável garante que as transações sejam salvas com precisão, independentemente de falhas no sistema. O exemplo anterior de comércio eletrônico também funciona aqui. Suponha que os sapatos que você estava comprando fossem de uma edição limitada e esgotando rapidamente. Imagine que você conclui sua compra, mas imediatamente depois houve uma falha no sistema. Isso seria uma má notícia para seus sapatos! Se não houvesse como garantir a durabilidade, a transação simplesmente seria perdida. Felizmente, na maioria dos bancos de dados modernos, as transações são registradas mesmo no caso de falha do sistema. Isso significa que os dados são salvos antes da conclusão da transação.

Embora alguns casos de uso analítico possam exigir conformidade ACID, geralmente isso não é tão importante quanto para os casos de uso transacionais. Isso ocorre porque a maior parte dos dados que entram em um banco de dados analítico vem de um sistema transacional, onde o ACID já foi aplicado, ou de outro tipo de sistema de registro (system of record), onde os dados são conhecidos por estarem corretos. Aplicar a conformidade ACID é muito intensivo em recursos; portanto, fazê-lo no nível do banco de dados analítico reduziria drasticamente o desempenho.

Normalização de Dados
Os bancos de dados transacionais funcionam melhor quando os dados que contêm são organizados de acordo com princípios de normalização. Um banco de dados normalizado garante precisão, evitando redundâncias e duplicação de dados. Ele faz isso separando dados relacionados que não são totalmente dependentes em tabelas separadas que são conectadas por chaves. Isso significa que alterar os dados em uma tabela não afetará os dados em outras tabelas. Isso deve soar familiar para você a partir da lição anterior sobre bancos de dados relacionais.

Os bancos de dados podem ser normalizados em diferentes graus. A terceira forma normal (3NF) é um esquema comumente usado em bancos de dados transacionais. Em um esquema 3NF, cada tabela tem uma chave primária que pode ser usada para vincular dados nessa tabela a outras tabelas. Além disso, as colunas que não são chaves (non-key columns) nessa tabela contêm valores que são determinados somente pela chave primária dessa tabela. Isso é chamado de dependência. As colunas que não são chaves em uma tabela de dados não são dependentes umas das outras ou de qualquer outra tabela no banco de dados. Portanto, alterar os dados em uma tabela não afetará os dados em outras tabelas. Essencialmente, isso significa que não há redundância nos dados — cada registro é independente, portanto, atualizar um valor não-chave no banco de dados não tem impacto em nenhum outro valor no banco de dados.

Bancos de Dados Não Relacionais

Introdução
Os dados gerados de diferentes fontes normalmente têm estruturas diferentes. Você pode imaginar que os dados coletados de transações financeiras diferirão significativamente dos dados de mídias sociais. Da mesma forma, os dados de sistemas científicos terão uma estrutura diferente dos sistemas de marketing. Na verdade, a estrutura de um conjunto de dados varia quase tanto quanto os dados dentro dele. Isso significa que os métodos usados para armazenar e acessar dados também devem variar de acordo com os requisitos do banco de dados em questão. Embora os bancos de dados relacionais existam há bastante tempo, eles não são a única opção disponível, nem sempre são a melhor opção.

Esta lição descreve três tipos de bancos de dados não relacionais. Você abordará os seguintes tópicos:

Bancos de Dados de Par Chave-Valor

Bancos de Dados Orientados a Documentos

Bancos de Dados de Grafos

Bancos de Dados de Par Chave-Valor
Os pares chave-valor são um modelo de dados poderoso usado em vários cenários diferentes. Eles armazenam dados como um conjunto de pares, cada um envolvendo uma chave e um valor. Aqui, os dois elementos trabalham em conjunto para armazenar informações. A chave serve como um identificador único ou caminho para o valor. As chaves podem ser qualquer coisa, dependendo das restrições impostas pelo software do banco de dados. Os valores em um par chave-valor podem ser qualquer coisa, desde uma simples string até um objeto complexo, como um vídeo ou documento. Em um banco de dados chave-valor, os pares chave-valor são coletados para produzir dicionários ou coleções não ordenadas. Eles usam estruturas de índice compactas e eficientes para localizar rapidamente e com confiabilidade um valor por sua chave. Isso é semelhante à maneira como você localiza uma palavra que gostaria de definir em um dicionário físico. Mais hierarquia pode ser introduzida definindo um conjunto de pares chave-valor dentro de outro, criando uma relação pai-filho. Isso é chamado de aninhamento (nesting) e permite mais flexibilidade e maior poder.

A imagem interativa abaixo mostra alguns exemplos de pares chave-valor. Clique nos sinais de mais para saber mais.
*(Imagem interativa: exemplos de pares chave-valor como 'Cidade'='Nova York', 'População'=8419600)*

Os bancos de dados chave-valor são mais adequados para aplicações que exigem muitas leituras e gravações pequenas e contínuas e para aplicações que não requerem atualizações frequentes ou precisam suportar consultas complexas. Um exemplo disso é o armazenamento de informações de sessão da web. Cada sessão da web é única e, portanto, recebe um ID de sessão, que pode servir como a chave para as informações da sessão. O valor pode então ser composto por todas as informações da sessão em um objeto. Esses dados são armazenados durante a sessão da web e não precisam ser atualizados posteriormente.

Outro caso de uso é para armazenar dados de sensores. Isso é comum em indústrias como petróleo e gás, onde há múltiplos sensores enviando dados para vários propósitos, resultando em leituras e gravações contínuas. O fluxo constante de dados desses sensores torna o armazenamento simples e eficiente oferecido por um banco de dados chave-valor ideal.

Exemplos de bancos de dados chave-valor incluem Redis, Riak, Hazelcast, DynamoDB.

Vantagens

Simplicidade: O formato simples dos dados permite operações aceleradas de leitura e gravação.

Eficiência e Escalabilidade: Como os armazenamentos chave-valor sempre usam acesso por chave primária, eles geralmente têm ótimo desempenho e podem ser facilmente dimensionados quando a leitura de valores de chave individuais é desejada.

Desvantagens

Desempenho Analítico: Pares chave-valor carecem das otimizações de objeto inerentes a sistemas não chave-valor. Por exemplo, estruturas predefinidas, índices e estatísticas não podem ser facilmente manipulados com este tipo de dado.

Falta de Suporte ACID: Muitos bancos de dados chave-valor não suportam conformidade ACID, o que não é ideal para transações.

Esquema Confuso: Embora a falta de esquema possa aumentar a velocidade de desenvolvimento, também pode potencialmente causar confusão e atrasos a longo prazo.

Bancos de Dados Orientados a Documentos
Uma maneira de organizar bancos de dados se afasta da estrutura tradicional de linhas e colunas. Em vez disso, os dados são armazenados como uma série de documentos. Neste contexto, um documento é um objeto que encapsula e codifica dados em algum formato padrão. Formatos típicos incluem XML, YAML e JSON. Cada documento é uma entrada de dados auto-suficiente que inclui todas as informações necessárias para entendê-lo.

Vamos explorar este conceito usando um exemplo. Suponha que você tivesse um banco de dados de veículos e quisesse armazenar informações sobre o carro ilustrado abaixo.
(Imagem de um carro)

Se você estivesse usando um banco de dados relacional, primeiro teria que decompor o carro em seus componentes para criar tabelas separadas para a carroceria, o tipo de pintura, o motor, etc.
(Diagrama de decomposição do carro em partes)

Antes de ler os dados, você teria que recompor tudo, o que é altamente ineficiente. É aqui que uma abordagem orientada a documentos se torna útil. No modelo orientado a documentos, as informações são armazenadas em arquivos, e não há necessidade de decompor ou recompor nada, economizando tempo e espaço em disco.

Abaixo está um exemplo de como o registro do carro poderia ser em formato JSON. Observe que todas as informações estão contidas em um documento. Os dados no documento JSON assumem o formato de campo:valor. O nome do campo permite que você veja que tipo de dado está sendo armazenado apenas passando os olhos pelo documento. Observe que valores aninhados, objetos contidos dentro de outro objeto, também são permitidos. Por exemplo, o campo "opções" contém cinco pares campo:valor aninhados.

json
{
  "marca": "Ford",
  "modelo": "Mustang",
  "ano": 2022,
  "cor": "vermelho",
  "opções": {
    "transmissao": "automática",
    "tracao": "traseira",
    "ar_condicionado": true,
    "audio_premium": true,
    "tapetes_esportivos": true
  }
}
Os bancos de dados orientados a documentos usam um constructo de esquema na leitura (schema-on-read), que permite flexibilidade na formatação. Suponha que você quisesse armazenar dados para dois tipos de veículos totalmente diferentes - os dados para uma moto de neve, juntamente com os dados para o carro. Isso criaria um conflito estrutural potencial porque algumas das opções disponíveis para o carro, como áudio e tapetes, não estão disponíveis para uma moto de neve. Como você está usando um banco de dados orientado a documentos, isso não é um problema. Você pode simplesmente colocar os dados que tem em um documento. O formato é adaptável o suficiente para permitir essa diferença.

Um dos desafios ao usar um banco de dados orientado a documentos é sua falta de suporte a SQL. É frequentemente chamado de "NoSQL" por esse motivo. Muitas das ferramentas que suportam bancos de dados orientados a documentos adicionaram maneiras de consultar dados deles usando SQL ou uma linguagem semelhante a SQL. Mas isso exige a imposição de regras de esquema nos documentos para fazê-los se conformarem a linhas e colunas, o que elimina suas maiores vantagens.

Exemplos de bancos de dados de documentos incluem MongoDB, CouchDB, GemStone, CosmosDB e DocumentDB.

Vantagens

Flexibilidade: Bancos de dados orientados a documentos espelham dinamicamente suas contrapartes de aplicação, o que significa que não precisam ser desconstruídos em objetos relacionais. Também significa que o tempo de design é significativamente reduzido em relação aos bancos de dados relacionais/colunares.

Desempenho: As operações podem ser executadas com pouca ou nenhuma manipulação de dados, equivalendo a menor I/O e desempenho vastamente superior em relação aos seus primos relacionais e colunares.

Escalabilidade: Eles podem escalar horizontalmente (scale-out) e verticalmente (scale-up).

Desvantagens

Padrões de Uso Específicos: Há muitas opções de fornecedores para escolher, e pode ser difícil encontrar documentação para uso fora da documentação do próprio fornecedor.

Falta de Estrutura: Isso só é uma desvantagem se você exigir dados estruturados e em rede.

Falta de Suporte SQL: A falta de estrutura nesses bancos de dados os torna mais difíceis de consultar.

Bancos de Dados de Grafos
Os bancos de dados de grafos armazenam dados de uma maneira completamente diferente. Eles usam geometria vetorial para representar dados como uma série de nós, arestas e propriedades. Vamos explorar esses conceitos mais diretamente.

Nós: Aqui, um nó representa uma entidade ou instância. Dependendo do caso de uso do banco de dados em questão, isso pode incluir dados relativos a pessoas, empresas, contas ou outros itens sendo rastreados. Nesse sentido, os nós são aproximadamente equivalentes a um registro, relação ou linha em um banco de dados relacional, ou um documento em um banco de dados orientado a documentos.

Arestas: As informações sobre a relação entre os nós são armazenadas como arestas (também chamadas de grafos ou relacionamentos). Você pode pensar em arestas como uma linha entre dois pontos em um mapa. Nessa analogia, cada um desses pontos será representado por um nó diferente.

Propriedades: Em bancos de dados de grafos, as propriedades registram atributos associados aos nós. Por exemplo, imagine que você tem um banco de dados de grafos que contém dados relativos a pedidos. Cada pedido será representado como um nó separado. Cada nó será vinculado às propriedades desse pedido, incluindo nome do cliente, localização, nome do fornecedor e nome do produto. Neste exemplo, as arestas descreveriam a relação tanto entre os próprios nós quanto as propriedades anexadas a eles. Notavelmente, as arestas também descrevem a relação entre uma propriedade e outra. Dessa forma, padrões significativos emergem ao examinar as conexões e interconexões de nós, propriedades e arestas.

O diagrama abaixo ilustra o principal benefício dos bancos de dados de grafos em ação. Aqui, você pode ver a capacidade de lidar com dados complexos, interconectados ou em rede de uma maneira que gera insights. Muitas tecnologias comuns fazem uso dessa abordagem. Por exemplo, o LinkedIn usa bancos de dados de grafos para armazenar facilmente informações sobre uma rede incrivelmente complexa de usuários. Neste exemplo, os nós são os usuários do LinkedIn, as propriedades são as informações no perfil de um usuário e as arestas são as conexões entre os usuários.
(Diagrama de um grafo mostrando nós (pessoas, empresas) conectados por arestas com rótulos como 'TRABALHA_EM', 'CONHECE')

Exemplos de bancos de dados de grafos incluem Neo4J, OrientDB, ArangoDB, TitanDB.

Vantagens

Mapeamento de Relacionamentos: Bancos de dados de grafos representam as relações entre elementos como uma característica inerente de seu design. Eles não requerem atividade de processamento adicional, como as operações de junção (join) exigidas em bancos de dados relacionais.

Velocidade: Bancos de dados de grafos permitem a identificação rápida de relacionamentos.

Desvantagens

Não Apropriado para Transações: Como a maioria de seus parentes não relacionais, bancos de dados de grafos não são uma boa escolha para sistemas transacionais.

Menor Adoção: A base de usuários para bancos de dados de grafos é relativamente pequena, o que pode causar problemas com suporte de código aberto.