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

**SPRINT 01** 
> - Período 23/setembro a 07/outubro
> - Scrum Master: Andrelise
***
🕛 Reunião 01/outubro/2020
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
🕛 Reunião 02/outubro/2020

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
🕛 Reunião 07/outubro/2020
* Criação do diagrama de casos de uso

* Criação da tela de execução da Máquina de Turing
![Tela de execução da MT](https://github.com/andrelisen/layoutLFStudio/blob/main/tela3.png)
***
***

**SPRINT 02** 
> - Período 08/outubro a 21/outubro
> - Scrum Master: Mateus
***
🕛 Reunião 15/outubro/2020
* Divisão de tarefas
> - Desenvolver as telas: _Andrelise, Marco_
> - Validar as entradas: _Mateus e Thiago_

- Encontramos dificuldades com a IDE do Netbeans o que resultou em um atraso no cronograma.

***

**SPRINT 03** 
> - Período 21/outubro a 04/novembro
> - Scrum Master: Thiago
***
🕛 Reunião 23/outubro/2020
* Divisão de tarefas

***

**SPRINT 03** 
> - Período 21/outubro a 04/novembro
> - Scrum Master: Thiago
***
🕛 Reunião 23/outubro/2020
* Divisão de tarefas

***

**SPRINT 03** 
> - Período 21/outubro a 04/novembro
> - Scrum Master: Thiago
***
🕛 Reunião 23/outubro/2020
* Divisão de tarefas

***

**SPRINT 03** 
> - Período 21/outubro a 04/novembro
> - Scrum Master: Thiago
***
🕛 Reunião 23/outubro/2020
* Divisão de tarefas

***

**SPRINT 07** 
> - Período 21/outubro a 04/novembro
> - Scrum Master: Mateus
***
🕛 Reunião 04/outubro/2020
* Divisão de tarefas

***

Referências:
* Máquina de Turing. https://www.ufrgs.br/alanturingbrasil2012/Maquina_de_Turing.pdf
* LEWIS, Harry R., PAPADIMITRIOU, Christos H. Elements of the Theory of Computation. 2nd. Ed.
Prentice Hall, 1999.