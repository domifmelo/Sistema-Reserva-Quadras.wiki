# TG3 — Levantamento e especificação de requisitos

## 1. Levantamento de requisitos
Os requisitos abaixo foram derivados dos casos de uso (TG1), do modelo de domínio e dos fluxos de telas (TG2). Para uma coleta colaborativa real, os integrantes devem revisar esta lista em reunião e registrar divergências e decisões; não estamos afirmando que essa reunião já ocorreu.

## 2. Especificação de requisitos
**Versão:** 1.0 — proposta inicial. **Sistema:** TennisBook.

### Introdução
Este documento reúne requisitos funcionais, não funcionais e regras de negócio do sistema de reserva de quadras de tênis, seguindo a estrutura do exemplo de especificação suplementar fornecido em aula.

### Requisitos funcionais
| ID | Requisito | Caso de uso |
|---|---|---|
| RF01 | Permitir cadastro de jogador com nome, e-mail e senha. | UC01 |
| RF02 | Autenticar usuários e identificar perfil. | UC02 |
| RF03 | Consultar quadras e horários disponíveis por data. | UC03 |
| RF04 | Registrar reserva de quadra e confirmar os dados. | UC04 |
| RF05 | Listar reservas do jogador autenticado. | UC05 |
| RF06 | Permitir cancelar uma reserva futura do próprio jogador. | UC06 |
| RF07 | Permitir ao administrador cadastrar, editar e desativar quadras. | UC07 |
| RF08 | Permitir configurar horários de funcionamento por quadra. | UC08 |
| RF09 | Permitir bloquear períodos para manutenção. | UC09 |
| RF10 | Permitir ao administrador consultar todas as reservas por data e quadra. | UC10 |

### Requisitos não funcionais
#### Segurança
- **RNF01:** armazenar senhas apenas em formato de hash seguro, nunca em texto puro.
- **RNF02:** exigir autenticação para reservar, cancelar ou acessar funções administrativas.
- **RNF03:** restringir cadastro de quadras, horários e bloqueios ao perfil administrador.
- **RNF04:** impedir que um jogador altere reservas de outro jogador.

#### Usabilidade
- **RNF05:** interface adaptável a celular e computador.
- **RNF06:** mensagens de erro claras, indicando a causa de uma reserva não concluída.
- **RNF07:** permitir concluir uma reserva em até quatro ações principais após o login (escolher data, horário, quadra e confirmar).

#### Confiabilidade
- **RNF08:** confirmar uma reserva somente após nova verificação de conflito em operação atômica no servidor.
- **RNF09:** registrar alterações de status de reserva com data e horário.

#### Desempenho
- **RNF10:** meta de apresentar a disponibilidade em até 3 segundos em 95% das consultas, em condições normais de uso definidas nos testes.

#### Manutenibilidade
- **RNF11:** separar apresentação, regras de negócio e persistência de dados.

### Regras de negócio
- **RN01:** uma quadra não pode ter duas reservas confirmadas com períodos sobrepostos.
- **RN02:** cada reserva dura 60 minutos nesta primeira versão.
- **RN03:** reservas só podem ser realizadas em datas e horários futuros e dentro do funcionamento da quadra.
- **RN04:** cada jogador pode ter no máximo duas reservas futuras confirmadas.
- **RN05:** cancelamentos pelo jogador são permitidos até duas horas antes do início.
- **RN06:** bloqueios de manutenção impedem novas reservas no período afetado.
- **RN07:** não é permitido criar bloqueio que se sobreponha a uma reserva confirmada; o administrador deve resolver o conflito antes.
- **RN08:** quadras desativadas não podem receber novas reservas.
- **RN09:** esta versão não processa pagamentos.

### Histórico de revisões
| Versão | Data | Descrição | Autor |
|---|---|---|---|
| 1.0 | 19/11/2026 | Primeira especificação proposta | Equipe TennisBook |
