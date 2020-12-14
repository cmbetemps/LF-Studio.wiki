## Grupo 02 - Máquinas de Turing

| 👥 INTEGRANTES  |
|----------------|
| Andrelise N. L. Pinheiro |
| Marco A. J. Ticona |
| Mateus O. Soares |
| Thiago F. Leal |

Primeiramente, precisamos entender:
*  O que é uma Máquina de Turing?
*  Como ela é representada?
*  Para qual finalidade ela serve?

Portanto, inicialmente iremos responder aos questionamentos anteriores que serviram como base para o desenvolvimento da aplicação.

Historicamente as Máquinas de Turing são dispositivos imaginários que foram criados com base na Teoria de Alan Mathison Turing. As Máquinas de Turing foram utilizadas como base para fundamentar a ciência da computação moderna e a computabilidade. A Teoria de Turing foi publicada primeiramente em 1936 no artigo intitulado: _"On Computable Numbers, with an Application on the Entscheidungsproblem"_, este artigo foi criado e publicado como resposta para o Problema da Decisão de Hilbert.

Turing não implementou fisicamente a Máquina de Turing, mas demonstrou e provou matematicamente o processo computacional. Ele criou um dispositivo lógico chamado por ele de _automatic machine_ capaz de *ler, escrever e apagar símbolos binários* em uma fita de comprimento ilimitado e dividida por quadrados de mesmo tamanho. Composta também por uma cabeça de leitura/escrita capaz de se movimentar em qualquer direção da fita, um quadrado por vez; e uma unidade de controle que interpreta uma lista de instruções simples, movendo‐se para
a direita ou esquerda. A regra executada determina o que se convencionou chamar de estado da máquina. 

![Representação de uma Máquina de Turing](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/representacaoMT.png)

   Há uma infinidade de possíveis Máquinas de Turing cada uma podendo ter um método, ou algoritmo específico. Turing ainda apontou que cada algoritmo formalizado como um *conjunto finito de instruções* bem definidas poderia ser interpretado e executado por um processo mecânico. 
   Formalmente uma Máquina de Turing pode ser definida como sendo uma tupla _M=(K, Σ, δ, s, H, U)_, onde:
* _K_ é um conjunto finito de estados,
* _Σ_ é um alfabeto,
* _s ∈ K_ é o estado inicial,
* _H ⊂ K_ é o conjunto de estados de parada,
* _δ_: _(K-H) x Σ ➙ K x Σ x {←, ↓ ,→}_ é a função de transição de estados,
* _U ∈ Σ_: é o símbolo branco.

A sua representação formalmente é dada através de uma Máquina de Estados como mostra a seguir:

![Representação formalmente utilizando Máquina de Estados](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/RepresentacaoMaqEstados.png)

***

***


#### Como foi a organização de codificação e comunicação do grupo?

- Repositório utilizado para o versionamento das codificações do grupo: https://github.com/andrelisen/LFStudio-MT
    - Decidimos utilizar um repositório extra para a codificação para termos um melhor controle do versionamento do nosso código. Ao final, integramos o nosso repositório ao repositório oficial do Projeto.
- A comunicação do grupo se deu por intermédio de reuniões semanalmente e também em momentos necessários realizamos reuniões extras. As plataformas utilizadas para esta finalidade foram:
    - Discord;
    - Google Meet;
    - WhatsApp.

**Sprint 01** 

🕛 Período 23/setembro a 07/outubro

🏆 Scrum Master: Andrelise

***
💬 Reunião 01/outubro/2020
* Divisão de tarefas
> - Casos de uso: _Mateus, Marco e Jonny_
> - Prototipação das telas: _Andrelise e Thiago_
* Descrição dos requisitos da primeira Sprint
> - Descrever os casos de uso
> - Criar o diagrama de casos de uso
> - Decidir a forma como seria solicitada a Máquina de Turing
> - Definição da paleta de cores
> - Criação da tela inicial da MT, inserção de uma nova configuração de MT e a tela de execução de uma palavra na MT 
***
💬 Reunião 02/outubro/2020

***
* Criação dos casos de uso:

> **CASOS DE USO**

> **[UC 01] – Criar uma nova Máquina de turing**

> **Descrição:**

> Esse caso de uso serve para o usuário iniciar uma nova máquina de turing.

> **Atores envolvidos:**
> 	
> Usuário.

> **Pré-condição:**
> 	
> O usuário deve ter escolhido a opção máquinas de Turing no menu inicial do software LF-Studio.

> **Pós-condição:**
> 	
> Depois do usuário ter escolhido a opção, ele é direcionado para a próxima tela do sistema.

>**Fluxo de tarefas:**

> _Nova máquina de Turing:_
> 	
> 1. No menu inicial do software LF-Studio o usuário irá escolher a opção máquina de Turing.
> 2. Na próxima tela o usuário clica no botão “Nova Máquina”.
> 3. O usuário é redirecionado para a página de inserção de dados.
> 4. O caso de uso está finalizado.

> **[UC 02] – Carregar uma nova Máquina de turing**

> **Descrição:**

> Esse caso de uso serve para o usuário carregar uma nova máquina de turing.

> **Atores envolvidos:**
> 	
> Usuário.

> **Pré-condição:**
> 	
> O usuário deve ter escolhido a opção máquinas de Turing no menu inicial do software LF-Studio.

> **Pós-condição:**
> 	
> Depois do usuário ter escolhido a opção, ele é direcionado para a tela 2.

> **Fluxo de tarefas:**

> _Carregar máquina de Turing:_

> 1. No menu inicial do software LF-Studio o usuário irá escolher a opção máquina de Turing.
> 2. Na próxima tela, o usuário clica no botão “Importar Máquina”.
> 3. Será aberta uma tela do sistema operacional onde o usuário deve escolher o arquivo da máquina de Turing em formato JSON;
> 4. O usuário será redirecionado onde seus dados estão carregados e os campos estão preenchidos.
> 5. O caso de uso está finalizado.

> **[UC 03] – Configuração da Máquina de Turing sem um arquivo carregado**

> **Descrição:** 

> Na tela dois o usuário deve configurar a Máquina de Turing.

> **Atores envolvidos:**

> Usuário.

>** Pré-condição:**
> 	
> O usuário deve configurar os conjuntos finitos do conjunto, alfabeto e o estado inicial.

> **Pós-condição:**
> 	
> Com a finalização do sistema, devem ser mostradas funções de transições da Máquina de Turing, e podendo salvar, gerando assim, um arquivo formato JSON.

> **Fluxo de tarefas:**

> _Configuração de uma Máquina de Turing nova:_

> 1. O usuário deve preencher os dados conjuntos finitos do conjunto, alfabeto e o estado inicial.
> 2. Após inserir os dados o usuário pode salvar em um arquivo texto se desejar.
> 3. O usuário clica em realizar transições .
> 4. O caso de uso está finalizado.

>**[UC 04] – Configuração da Máquina de Turing através de um arquivo.**

>**Descrição:**

> O usuário irá carregar um arquivo no formato JSON, contendo as configurações de uma Máquina de Turing salva.

>**Atores envolvidos:**

> Usuário.

>**Pré-condição:**
> 	
> O usuário deve ter um arquivo contendo as configurações de uma Máquina de Turing.

> **Pós-condição:**
> 	
> 	Após o usuário carregar o arquivo será capaz de editar os dados carregados caso deseje, por fim, avançar para a próxima tela do sistema onde será exibido ás resultados.

> **Fluxo de tarefas:**
> 	
> _Carregando uma Máquina de Turing a partir de um arquivo_

> 1. Após o arquivo ter sido carregado no menu anterior (UC 01) os campos devem estar preenchidos com os dados da Máquina de Turing.
> 2. O usuário pode editar esses campos e realizar uma nova transição.
> 3. O usuário pode salvar novamente a máquina caso deseje.
> 4. O caso de uso está finalizado.

> **[UC 05] – Execução da Máquina de Turing**

>**Descrição:** 

> O usuário será capaz de realizar a Máquina de Turing fornecendo a palavra. 

> **Atores envolvidos:**

>> Usuário.

> **Pré-condição:**
> 	
> O usuário precisa ter inserido uma Máquina de Turing válida ou importado uma previamente existente.

> **Pós-condição:**
> 	
> A representação na fila de entrada deve apresentar apenas o símbolo branco se a palavra pertencer a Máquina de Turing. E, também, as transições precisam ter sido validadas com as entradas, ou seja, a máquina precisa estar em um estado de parada válido. Caso contrário, a fila de entrada conterá valores inválidos.

> **Fluxo de tarefas:**

> _Execução passo a passo:_

> 1. Após o usuário clica no botão carregar entrada, que captura a palavra de entrada e insere na fila de entrada para iniciar a execução da Máquina de Turing.
> 2. O usuário deve clicar no botão execução passo a passo para iniciar a validação da Máquina de Turing.
> 3. A execução ocorrerá linha a linha após o clique no botão pelo usuário, ou seja, um clique é referente a uma linha da tabela de transições.
> 4. Após a validação de cada linha, será emitido um sinal ao lado, se verde está em execução, se vermelho a execução parou no referido estado atual.
> 5. O caso de uso está finalizado quando a fila ser totalmente preenchida por símbolos vazios ou quando parar em um estado de parada válido.

Diagrama de casos de uso:
![Casos de uso 01](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/DiagramaCasosUso1.png)

***

* Criação do protótipo da tela inicial da Máquina de Turing, configuração da Máquina de Turing

![Tela inicial da MT](https://github.com/andrelisen/layoutLFStudio/blob/main/tela1.png)

![Tela de configuração da MT](https://github.com/andrelisen/layoutLFStudio/blob/main/tela2.png)

***
💬 Reunião 07/outubro/2020
* Criação do diagrama de casos de uso

* Criação da tela de execução da Máquina de Turing

![Tela de execução da MT](https://github.com/andrelisen/layoutLFStudio/blob/main/tela3.png)
***


**Sprint 02** 

🕛 Período 08/outubro a 21/outubro

🏆 Scrum Master: Mateus

***
💬 Reunião principal da Sprint = 15/outubro/2020

Tarefas a serem desenvolvidas:

- Configuração do ambiente de desenvolvimento
- Forma de organização dos _packages_ do projeto
- Início da codificação das telas
- Divisão das tarefas em duplas
- Planejamento de como seria a maneira de dispor os elementos na tela e quais tipos seriam utilizados

Feedback da Sprint:

❌ Problema com a IDE do Netbeans

❌ Incompatibilidade de versões do OpenJDK entre os membros do grupo

✅ Organização dos _packages_

✅ Início da codificação das telas

✅ Divisão em duplas: Andrelise e Marco, Mateus e Thiago

***

**Sprint 03** 

🕛 Período 21/outubro a 04/novembro

🏆 Scrum Master: Thiago

***
💬 Reunião principal da Sprint = 23/outubro/2020

Tarefas a serem desenvolvidas:

- Pensar em como manter o versionamento e as telas não se auto-modificarem ao serem codificadas em telas diferentes
- Conclusão da tela de configuração e execução inserindo ícones aos botões e símbolos de representação formal da Máquina de Turing na tela de configuração
- Teste de coleta dos dados das entradas inseridas através da tela de configuração da Máquina de Turing
- Modificação dos JTextField das funções de transições por um elemento do tipo JTable
- Início da integração do Backend feito em Linguagens Formais(ainda não concluído) com o Frontend
- Troca entre as páginas configuração e execução sem validação

Feedback da Sprint:

❌ Problema com o dimensionamento da tela seguiu causando problemas, ao abrir em máquinas diferentes a tela ficava da seguinte maneira 


![Problema de dimensionamento](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/problema1.jpeg)


❌ Utilizar JTextField resultaria em mais retralho na inserção das funções de transições

   ✅ Portanto, trocamos por uma tabela a representação das funções

✅ Criação de uma nova pasta dentro do Projeto que contém o backend da MT

✅ Testes concluídos de inserção de configurações

✅ Troca entre as páginas configuração e execução sem validação

***

**Sprint 04** 

🕛 Período 04/novembro a 18/11

🏆 Scrum Master: Mateus

***
💬 Reunião principal da Sprint = 06/novembro/2020

Tarefas a serem desenvolvidas:

- Telas funcionando sem problemas de redimensionamento errôneo entre máquinas diferentes
- Testes de integração do backend com o frontend
- Validação da tela de configuração para que não ocorra a transição da página sem que tenha dados válidos 
- Decisão de salvar a configuração da Máquina de Turing mesmo que seja apenas para execução

Feedback da Sprint:

❌ Problema interno de comunicação que já foi resolvido

✅ Telas básicas concluídas

✅ Testes de integração funcionando

✅ Validação de entradas da tela de configuração

✅ Salvar a configuração da MT

***

**Sprint 05** 

🕛 Período 18/novembro a 02/dezembro

🏆 Scrum Master: Marco

***
💬 Reunião principal da Sprint = 20/novembro/2020

Tarefas a serem desenvolvidas:

- Teste de funcionamento da execução da Máquina de Turing
- Importar a Máquina de Turing 
- Retorno da execução da Máquina de Turing
- Coleta das funções de transição do arquivo e inserção na Tabela que se encontra na tela de execução
- Execução completa da Máquina de Turing
- Conclusão da validação de entrada de teste para a MT e entradas de configuração
- Exclusão da maneira de representação da entrada

Feedback da Sprint:

✅ Teste de execução da MT 

✅ Codificação para importação da MT

✅ Inserção das funções de transições do arquivo na tabela da tela de execução

✅ Execução completa 

✅ Validação de entradas

✅ Exclusão dos inputs que conteriam a palavra como representação da fita

***

**Sprint 06** 

🕛 Período 02/dezembro a 14/dezembro

🏆 Scrum Master: Mateus

***
💬 Reunião principal da Sprint = 03/dezembro/2020

Tarefas a serem desenvolvidas:

- Migração do layout para o que possui o menu 
- Emissão de mensagens para o usuário de dados faltantes na configuração da MT, palavra reconhecida e palavra não reconhecida
- Execução passo a passo
- Teste de usabilidade com o novo layout
- Descarte de ícones na configuração da MT 
- Nova funcionalidade de poder importar a máquina e realizar uma configuração se caso desejar
- Opção de limpeza 
- Organização da wiki

Feedback da Sprint:

✅ Migração do layout

   ❌ Como a nossa tela anteriormente era maior, tivemos que deletar os ícones da tela de configuração


![Tela 1](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/AtualizacaoLayout2.jpeg)

![Tela 2](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/atualizacaoLayout1.jpeg)


✅ Funcionalidade de execução passo a passo

✅ Teste de execução passo a passo

✅ Teste de usabilidade

✅ Funcionalidade de importar e reconfigurar a MT

✅ Opção de limpeza

✅ Mensagens aos usuários 

* Alerta de valores inválidos na configuração da MT

![Mensagem de erro](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/mensagemErro.jpeg)

* Alerta de palavra não reconhecida

![Mensagem de palavra não reconhecida](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/mensagemPalavraNReconhecida.jpeg)

* Alerta de palavra reconhecida

![Mensagem de palavra reconhecida ](https://github.com/cmbetemps/LF-Studio/blob/Grupo-02/Imagens/mensagemPalavraReconhecida.jpeg)

✅ Organização da wiki


***
***

Referências:
* Máquina de Turing. https://www.ufrgs.br/alanturingbrasil2012/Maquina_de_Turing.pdf
* LEWIS, Harry R., PAPADIMITRIOU, Christos H. Elements of the Theory of Computation. 2nd. Ed.
Prentice Hall, 1999.