# 1. Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento de uma solução para o gerenciamento do controle de chaves.
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da entrega e posse das chaves dos setores em escola.

A direção busca uma solução em software para substituir a forma manual de identificação da entrega e posse das chaves em seus servidores e alunos.

O software, a ser implementado, deve permitir identificar o servidor e/ou aluno da posse de chave, assim como quando(data e hora) esta foi entregue e devolvida. A solução não implementa a reserva de espaços da escola.
## 1.3 Visão Geral
Este documento descreve os detalhes sobre as características do software do gerenciamento de chaves a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.
# 2. Posição
## 2.1 Oportunidade de negócios

## 2.2 Instrução do problema
| O problema seria | dificuldade de controlar/monitorar entrega das chaves dos setores |
| ---------- | ---------- |
| que afeta | professores, alunos, servidores |
| cujo impacto é | atrasar aula, não ter limpeza dos ambientes, não saber com quem está, troca de fechadura |
| e uma boa solução seria | uma aplicação web/mobile para cadastro das chaves e dos responsáveis |


## 2.3 Introdução de posição do produto
| Para | Vigilantes, funcionarios da limpeza, monitores e professores |
| ---------- | ---------- |
| que | Necessitam de uma ferramenta para o controle das chaves dos laboratórios. |
| ou(a) | Os vigilantes do Instituto Federal do Piauí Campus Angical. |
| que | Faz o controle das chaves e informatiza a localização de cada uma e também com qual pessoa ela está, mantendo os vigilantes cientes de tudo. |
| diferente do | Método tradicional feito manualmente pelos vigilantes por meio de um fixa. |
| nosso produto | É uma alternativa gratuita e funcional para solucionar o problema existente. |

# 3. Descrições da parte interessada e do usuário
## 3.1 Resumo da parte interessada
| Nome | Descrição | Responsabilidade |
| ---------- | ---------- | ---------- |
| Equipe de desenvolvimento | Aluno do Instituto Federal do Piauí Campus Angical (INFO2B) | Desenvolver e Implementar o software. |
| Equipe de Gestão de Projeto | Aluno do Instituto Federal do Piauí Campus Angical (INFO2B) | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções. |
| Clientes | Servidores e alunos do Instituto Federal do Piauí Campus Angical | Disponibilizar informações de como funciona o sistema atual das chaves dos laboratórios. |

## 3.2 Principais necessidades da parte interessada
|  Necessidade  | Prioridade | Interesses | Solução atual | Solução proposta |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| Gerenciar as chaves dos laboratórios de informática | Alta | Manter o controle diário de entrada e saída das chaves na guarita | Os vigilantes possuem um ficha com o horário, data e nome do responsável pelo controle das chaves. | Controlar as chaves dos laboratórios, saber com quem elas estão e lembrar o responsável de devolver ela á guarita com o auxílio de um software bem mais eficiente que uma fixa manual, como era o sistema anterior. |
| Notificar os vigilantes o paradeiro das chaves | Alta | Não perder nenhuma chave | Precisa de autorização de um professor do curso de informática por escrito ou verbal, mas é aberto uma exceção para o aluno que foi lá na guarita a mando de algum professor do curso. | 

# 4.Visão geral do produto
## 4.1 Perspectiva do produto
O sistema oferecerá uma maneira informatizada e eficiente de controlar a entrada e saída das chaves.