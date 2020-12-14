## Grupo 02 - Máquinas de Turing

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
> - Validar as entradas: _Jonny e Thiago_
