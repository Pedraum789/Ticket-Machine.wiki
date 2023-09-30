TICKET MACHINE - INSPEÇÃO PROF. CALEBE DE PAULA BIANCHINI

# **1. Engenharia de Requisitos**
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um  bilhete  quando  um  cliente  insere  a  quantia  correta  para  pagar  a  passagem.  As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.


***1.1 Catálogo dos Atores***


|**Ator**|**Descrição**|
| -- | -- |
|Cliente | Usuário da máquina de vender bilhetes.|


***1.2 Diagrama dos Casos de Uso***

![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 001](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/ba5a1b84-64c6-4175-ba3e-a6666363f65c)

## ***1.3 Especificação dos Casos de Uso***

***1.3.1 CSU01 – Inserir dinheiro***


|**Identificador**|CSU01|
| -- | -- |
|**Nome**|Inserir dinheiro|
|**Atores**|Cliente|
|**Sumário**|<p>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única</p><p>nota de papel-moeda.</p>|
|**Complexidade**|Médio|
|**Regras de Negócio**|N/D|
|**Pré-condições**|N/D|
|**Pós-condição**|O valor inserido é adicionado ao saldo total disponível.|
|**Pontos de Inclusão**|N/D|
|**Pontos de Extensão**|N/D|

|**Fluxo Principal**||
| -- | -- |
|**Ações do Ator**|**Ações do Sistema**|
|<p>1. O Cliente insere uma nota de papel-</p><p>moeda.</p>||
||<p>2\. O Sistema mostra uma mensagem</p><p>informando	para o Cliente aguardar alguns instantes.</p>|
||<p>3\. O Sistema valida a nota de papel-moeda</p><p>inserida.</p>|
||<p>4\. O Sistema adiciona o valor ao saldo</p><p>disponível.</p>|
||<p>5\. O Sistema informa que a nota de papel-</p><p>moeda foi aceita.</p>|
||<p>6\. O sistema informa o saldo atual. Caso</p><p>de Uso é encerrado.</p>|


|**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.**||
| -- | -- |
|**Ações do Ator**|**Ações do Sistema**|
||<p>1. O Sistema devolve a nota de papel-</p><p>moeda.</p>|
||<p>2. Enquanto o Cliente não retirar a nota de</p><p>papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</p>|
|3. O Cliente retira a nota de papel-moeda.||
||4. Volta ao passo 6 do Fluxo Principal.|

***1.3.2 CSU02 – Solicitar bilhete***

|**Identificador**|CSU02|
| - | - |
|**Nome**|Solicitar bilhete|
|**Atores**|Cliente|
|**Sumário**|Um único bilhete de transporte é impresso.|
|**Complexidade**|Fácil|
|**Regras de Negócio**|N/D|
|**Pré-condições**|Deve ter saldo para poder obter o bilhete, Ter valor disponível para ser retirado|
|**Pós-condição**|Um bilhete é impresso e seu valor é debitado do saldo|
||disponível.|
|**Pontos de Inclusão**|N/D|
|**Pontos de Extensão**|N/D|


|**Fluxo Principal**||
| - | - |
|**Ações do Ator**|**Ações do Sistema**|
|<p>1. O Cliente solicita impressão do bilhete</p><p>de transporte.</p>||
||<p>2. O Sistema verifica o saldo e emite o</p><p>bilhete.</p>|
||<p>3. O sistema informa o saldo atual. Caso</p><p>de Uso é encerrado.</p>|

|**Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.**||
| - | - |
|**Ações do Ator**|**Ações do Sistema**|
||<p>1. O Sistema informa que o saldo é</p><p>insuficiente.</p>|
||2. Volta ao passo 3 do Fluxo Principal.|

**1.3.2 CSU03 – Solicitar troco**

|**Identificador**|CSU03|
| - | - |
|**Nome**|Solicitar troco|
|**Atores**|Cliente|
|**Sumário**|<p>O troco é devolvido. Vale ressaltar que o troco também é em</p><p>nota de papel-moeda.</p>|
|**Complexidade**|Fácil|
|**Regras de Negócio**|N/D|
|**Pré-condições**|N/D|
|**Pós-condição**|<p>O valor em nota de papel-moeda é devolvido e o saldo</p><p>disponível é zerado.</p>|
|**Pontos de Inclusão**|N/D|
|**Pontos de Extensão**|N/D|

|**Fluxo Principal**||
| - | - |
|**Ações do Ator**|**Ações do Sistema**|
|<p>1. O Cliente solicita devolução do saldo</p><p>restante como troco.</p>||
||<p>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-</p><p>moeda.</p>|
||3. O Sistema zera o valor do saldo.|
||<p>3. O sistema informa o saldo atual. Caso</p><p>de Uso é encerrado.</p>|


## 1.4 Protótipos

### 1.4.1 Tela principal
***#3 Erro documento***

![image](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/18826492-2d01-4eac-b71f-06929c44e0a9)

## 2 Projeto Orientado a Objetos

### 2.1 Diagrama de Classes Principal
![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 024](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/9f13d735-c1da-4188-bdf0-a03d09caab65)

### 2.2 Diagrama de Classes de interação
![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 027](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/f5773b51-5b06-4927-97bf-71ad7e3c8e25)

### 2.3 Diagrama de Seqüência – Inserir dinheiro
![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 031](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/9884e32c-89f3-4fb8-ac70-75f9258eef68)

### 2.4 Diagrama de Seqüência – Solicitar bilhete
![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 033](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/1c587e9d-0fd9-4e1a-a3b4-de3fc65bfb93)

### 2.5 Diagrama de Seqüência – Solicitar troco
![Aspose Words a981a48e-c21f-4a5d-a0dc-9aae1533e1ef 034](https://github.com/Pedraum789/Ticket-Machine/assets/35739467/e48d42bb-f37a-4ce8-8631-9caf63394c3d)

# **3 Inspeção**

Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente  onde  foram  encontrados.  Classifique  os  defeitos  por  categoria  (veja  tabela abaixo) e quanto à severidade (baixa/média/alta).

Tabela 1. Defeitos de requisitos [Shull 1998].
|**Tipos de Defeito**|**Descrição**|
| - | - |
|Omissão|<p>Deve-se à omissão ou negligência de alguma informação necessária ao</p><p>desenvolvimento do software.</p>|
|Ambiguidade|<p>Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas</p><p>interpretações.</p>|
|Fato incorreto|<p>Informações dos artefatos do sistema que são contraditórias com o</p><p>conhecimento que se tem do domínio da aplicação.</p>|
|Inconsistência|Ocorre quando duas ou mais informações são contraditórias entre si.|
|Informação estranha|<p>Informação desnecessária incluída nos requisitos do software que esta</p><p>sendo desenvolvido</p>|

Tabela 2. Defeitos de código [Jones 2009].
|**Tipos de Defeito**|**Descrição**|
| - | - |
|Comissão|<p>Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja implementação é diferente do que foi</p><p>especificado.</p>|
|Inicialização|Ocorre quando se tenta acessar uma variável que não foi inicializada.|
|Computação|Similar ao defeito de comissão; ocorre quando um valor é definido erroneamente para uma variável.|
|Desempenho|Algumas rotinas executam comandos ou laços (*loops*) desnecessários.|
|Controle|<p>Ocorre quando um comando de desvio condicional é usado de forma</p><p>incorreta.</p>|
|Excesso|Existem trechos de código irrelevantes e desnecessários.|
|Dados|<p>Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um</p><p>vetor/matriz).</p>|


# **4 Referências**

Pötter,  H.;  Schots,  M.  ,  2011.  InspectorX:  *Um  Jogo  para  o  Aprendizado  em  Inspeção  de Software*. Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.
Jones, C., 2009. *Software Engineering Best Practices*, McGraw-Hill Inc., New York, USA.
Shull, F., 1998. *Developing Techniques for Using Software Documents: A Series of Empirical Studies*, Ph.D. Thesis, University of Maryland, College Park.
