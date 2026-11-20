# TG1 — Cenário de negócio, concepção e modelo de casos de uso

## 1. Cenário de negócio e concepção

### Problema ou oportunidade percebida
Em muitos clubes, as reservas de quadras de tênis são controladas por telefone, mensagens ou planilhas. Isso dificulta consultar horários livres, pode gerar agendamentos duplicados e exige atendimento manual.

### Razão e justificativa
Uma aplicação centralizada reduz conflitos de horário e permite que os jogadores reservem quadras sem depender do atendimento da recepção. Também facilita o trabalho administrativo.

### Descrição sucinta do produto
O **TennisBook** é um sistema web de reserva de quadras de tênis. O jogador cria uma conta, consulta horários, faz e cancela reservas e visualiza seus agendamentos. O administrador cadastra quadras, define horários de funcionamento, bloqueia períodos de manutenção e consulta as reservas. Não há pagamento online nesta versão.

### Clientes, usuários e demais envolvidos
- **Cliente contratante:** clube ou centro esportivo que administra quadras.
- **Jogador:** usuário que consulta disponibilidade e faz reservas.
- **Administrador:** funcionário responsável pelas quadras e horários.
- **Gestão do clube:** acompanha o uso das quadras e define as políticas de reserva.

### Principais critérios de qualidade
- **Usabilidade:** interface simples para reservar em poucos passos.
- **Confiabilidade:** impedir reservas simultâneas para a mesma quadra e período.
- **Segurança:** autenticação e controle de acesso por perfil.
- **Desempenho:** resposta rápida às consultas de disponibilidade.
- **Manutenibilidade:** organização do código por responsabilidades.
- **Disponibilidade:** sistema acessível nos horários de uso do clube.

## 2. Modelo de casos de uso

### Atores e metas
| Ator | Caso de uso | Meta |
|---|---|---|
| Jogador | UC01 — Cadastrar conta | Obter acesso ao sistema |
| Jogador | UC02 — Entrar no sistema | Autenticar-se |
| Jogador | UC03 — Consultar disponibilidade | Encontrar quadra e horário livres |
| Jogador | UC04 — Reservar quadra | Garantir um horário |
| Jogador | UC05 — Consultar minhas reservas | Acompanhar agendamentos |
| Jogador | UC06 — Cancelar reserva | Liberar um horário reservado |
| Administrador | UC07 — Gerenciar quadras | Cadastrar, editar e desativar quadras |
| Administrador | UC08 — Configurar horários | Definir períodos reserváveis |
| Administrador | UC09 — Bloquear quadra | Impedir reservas durante manutenção |
| Administrador | UC10 — Consultar reservas | Acompanhar agenda geral |

### Descrições resumidas
- **UC01:** jogador informa nome, e-mail e senha; o sistema valida e registra a conta.
- **UC02:** usuário informa credenciais; o sistema autentica e libera funções do seu perfil.
- **UC03:** jogador seleciona data; o sistema exibe quadras e horários disponíveis.
- **UC04:** jogador escolhe quadra, data e horário; o sistema valida e confirma a reserva.
- **UC05:** jogador visualiza reservas futuras e passadas.
- **UC06:** jogador seleciona uma reserva futura e solicita cancelamento; o sistema libera o horário.
- **UC07:** administrador cadastra ou altera dados e situação de uma quadra.
- **UC08:** administrador configura os períodos em que cada quadra pode ser reservada.
- **UC09:** administrador bloqueia um período para manutenção, desde que não exista reserva ativa conflitante.
- **UC10:** administrador visualiza reservas por quadra e data.

### Caso de uso crítico — UC04 Reservar quadra
**Objetivo:** reservar uma quadra de tênis em um horário disponível.

**Ator principal:** Jogador.

**Pré-condições:** jogador autenticado; quadra ativa; horário dentro do funcionamento do clube.

**Gatilho:** jogador clica em “Reservar” para um horário disponível.

**Fluxo principal:**
1. Jogador acessa a consulta de disponibilidade.
2. Seleciona uma data.
3. Sistema apresenta quadras e horários livres.
4. Jogador escolhe quadra e horário e solicita a reserva.
5. Sistema verifica novamente a disponibilidade e as regras de reserva.
6. Sistema registra a reserva como **Confirmada**.
7. Sistema mostra número de identificação e dados da reserva.

**Fluxos alternativos:**
- **A1 — Horário ocupado:** se outro usuário tiver reservado antes da confirmação, o sistema informa indisponibilidade e oferece nova consulta.
- **A2 — Limite de reservas:** se o jogador já possuir duas reservas futuras, o sistema recusa a solicitação e explica a regra.
- **A3 — Horário bloqueado:** se houver manutenção, o sistema impede a reserva.
- **A4 — Sessão expirada:** o sistema solicita novo login antes de continuar.

**Pós-condição de sucesso:** uma reserva confirmada pertence ao jogador e ocupa o período da quadra.

**Pós-condição de falha:** nenhuma nova reserva é registrada.

### Diagrama UML de casos de uso
O código abaixo usa PlantUML; exporte o diagrama como PNG e insira a imagem na Wiki.

```plantuml
@startuml
left to right direction
actor Jogador
actor Administrador
rectangle TennisBook {
  usecase "Cadastrar conta" as UC01
  usecase "Entrar no sistema" as UC02
  usecase "Consultar disponibilidade" as UC03
  usecase "Reservar quadra" as UC04
  usecase "Consultar minhas reservas" as UC05
  usecase "Cancelar reserva" as UC06
  usecase "Gerenciar quadras" as UC07
  usecase "Configurar horários" as UC08
  usecase "Bloquear quadra" as UC09
  usecase "Consultar reservas" as UC10
}
Jogador --> UC01
Jogador --> UC02
Jogador --> UC03
Jogador --> UC04
Jogador --> UC05
Jogador --> UC06
Administrador --> UC02
Administrador --> UC07
Administrador --> UC08
Administrador --> UC09
Administrador --> UC10
UC04 ..> UC03 : <<include>>
@enduml
```
