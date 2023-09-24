_Crie um relatório com o resultado da inspeção. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria e quanto à severidade._

## Tabela 1. Defeitos de requisitos
| REQUISITO     | SEÇÃO                     | DESCRIÇÃO                                                                                                                             | TIPO DO DEFEITO | SEVERIDADE | ISSUES |
|---------------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------|-----------------|------------|--------|
| CSU01         | Inserir dinheiro (Sumário)| Deve aceitar mais de uma nota papel-moeda. Fazendo com que a ação seja repetida quantas vezes o cliente necessitar para atingir o valor da passagem. | Fato incorreto  | Alta       |        |
| CSU01         | Fluxo Principal (Ações do Sistema 4) | A ação 4 do sistema deveria ocorrer após a ação 5 do sistema.                                                                   | Ambiguidade     | Média      |        |
| CSU01         | Fluxo Principal (Ações do Sistema 5) | A ação 5 do sistema deveria ocorrer depois da ação 3 de validação de nota.                                                         | Ambiguidade     | Média      |        |
| CSU01         | Fluxo Principal (Ações do Sistema 6) | Não fica muito claro se o saldo total/disponível é o que o cliente inseriu para apenas uma passagem ou se é a soma de todo o valor coletado pela máquina. | Ambiguidade | Alta |        |
| CSU02         | Fluxo de Exceção (Ações do Sistema 2) | Volta para ação 1 do ator do fluxo principal do CSU01 - Inserir Dinheiro, já que deveria solicitar a quantidade de dinheiro suficiente para emissão da passagem. | Omissão | Alta | |
| Diagrama de Classe | Principal (TicketMachine) | Não especificado na classe algum método de comunicação com o cliente.                                                             | Omissão | Alta | |
| Diagrama de Classe | Principal (TicketMachine) | Não tem validação da veracidade da nota dentro da classe TicketMachine.                                                              | Omissão | Alta | |
| Diagrama de Sequência | Inserir Dinheiro | Não fica claro a diferença entre a inserção de valor total da passagem e o valor total coletado pela máquina.                               | Ambiguidade | Média | |
| Diagrama de Sequência | Solicitar Bilhete | Não fica claro a diferença do saldo do cliente e do valor coletado pela máquina.                                                       | Ambiguidade | Média | |

***
## Tabela 2. Defeitos de Código
| CLASSE           | LINHA | DESCRIÇÃO                                                                                                 | TIPO DO DEFEITO | CRITICIDADE | ISSUES |
|------------------|-------|-----------------------------------------------------------------------------------------------------------|-----------------|-------------|--------|
| TicketMachine    | 25    | O if apenas retorna como true a posição 1 de papelMoeda, verificando o valor 5 à quantia de forma repetitiva sem verificar os outros valores. | Controle        | Alta        |        |
| Troco            | 82    | O método remove() não está especificado no diagrama de classes.                                          | Excesso         | Baixa       |        |
| Troco            | 61    | A iteração do loop está incorreta já que o vetor possui 6 índices e o loop inicia sua varredura/soma a partir de 6, assim temos um erro de indexOutOfBounds. | Dados | Alta |        |
| Troco            | 72    | A iteração do loop está incorreta já que o vetor possui 6 índices e o loop inicia sua varredura/soma a partir de 6, assim temos um erro de indexOutOfBounds. | Dados | Alta |        |
| Troco            | 44    | Sobrescreve o vetor papeisMoeda da linha 39                                                            | Dados           | Alta        |        |
| Troco            | 16    | Loop while infinito                                                                                      | Controle        | Alta        |        |
| Troco            | 21    | Loop while infinito                                                                                      | Controle        | Alta        |        |
| Troco            | 26    | Loop while infinito                                                                                      | Controle        | Alta        |        |
| Troco            | 31    | Loop while infinito                                                                                      | Controle        | Alta        |        |
| Troco            | 36    | Loop while infinito                                                                                      | Controle        | Alta        |        |
| Troco            | 41    | Loop while infinito                                                                                      | Controle        | Alta        |        |
