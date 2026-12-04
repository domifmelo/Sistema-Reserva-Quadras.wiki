# TG2 — Modelagem de negócio e prototipação

## 1. Modelo de domínio
A modelagem foi construída a partir dos substantivos e responsabilidades encontrados nos casos de uso do TG1: Jogador, Administrador, Quadra, Horário, Reserva e Bloqueio. Usamos a técnica de identificação de classes conceituais pelo domínio e refinamos atributos e relacionamentos com base nos fluxos dos casos de uso. A classe **Reserva** relaciona Jogador e Quadra, incluindo data, horários e situação. **Bloqueio** representa indisponibilidade administrativa, distinta de reserva. **HorarioFuncionamento** permite configurar períodos reserváveis por quadra e dia da semana.

### Classes e responsabilidades
| Classe | Principais atributos | Responsabilidade |
|---|---|---|
| Usuario | id, nome, email, senhaHash, perfil | Identificação e autenticação |
| Quadra | id, nome, tipoPiso, ativa | Representar quadra reservável |
| HorarioFuncionamento | id, diaSemana, inicio, fim | Determinar horários permitidos |
| Reserva | id, inicio, fim, status, criadaEm | Registrar agendamento de jogador |
| Bloqueio | id, inicio, fim, motivo | Registrar período de manutenção |

**Relacionamentos:** um usuário pode ter várias reservas; cada reserva pertence a um usuário e a uma quadra; cada quadra pode ter várias reservas, horários de funcionamento e bloqueios. O perfil do usuário distingue jogador e administrador.

### Diagrama de classes de domínio
```mermaid
classDiagram
class Usuario {
  +id: int
  +nome: String
  +email: String
  +senhaHash: String
  +perfil: Perfil
}
class Quadra {
  +id: int
  +nome: String
  +tipoPiso: String
  +ativa: boolean
}
class HorarioFuncionamento {
  +id: int
  +diaSemana: int
  +inicio: Time
  +fim: Time
}
class Reserva {
  +id: int
  +inicio: DateTime
  +fim: DateTime
  +status: StatusReserva
  +criadaEm: DateTime
}
class Bloqueio {
  +id: int
  +inicio: DateTime
  +fim: DateTime
  +motivo: String
}
Usuario "1" --> "0..*" Reserva : realiza
Quadra "1" --> "0..*" Reserva : recebe
Quadra "1" --> "0..*" HorarioFuncionamento : possui
Quadra "1" --> "0..*" Bloqueio : possui
```

### Decisões e refinamentos
- Não criamos uma classe separada de pagamento, pois esta versão não realiza cobranças.
- Mantivemos Jogador e Administrador como perfis de **Usuario**, evitando repetição de dados comuns.
- Separamos **Bloqueio** de **Reserva** porque a indisponibilidade por manutenção não pertence a um jogador.
- Datas e horários de início/fim são usados para verificar conflitos de períodos, e não apenas igualdade de horas.
- O modelo foi derivado dos casos de uso de reserva, cancelamento e gerenciamento de quadras.

## 2. Prototipação

| Tela | Elementos principais | Objetivo |
|---|---|---|
| 1. Login | E-mail, senha e botão Entrar | Autenticar o usuário |
| 2. Cadastro | Nome, e-mail e senha | Criar conta de jogador |
| 3. Quadras | Lista de quadras e botão de consulta | Visualizar quadras |
| 4. Datas e horários | Data, horários e seleção de quadra | Encontrar horário disponível |
| 5. Confirmação de reserva | Dados da reserva e botão Confirmar | Confirmar o agendamento |
| 6. Minhas reservas | Lista de reservas e cancelamento | Gerenciar reservas realizadas |
| 7. Painel administrativo | Quadras, horários e reservas | Gerenciar o sistema |
| 8. Bloqueio de horários | Quadra, data, horário e motivo | Registrar períodos de manutenção |

### Fluxos de navegação
**Jogador:** Login → Disponibilidade → Confirmar reserva → Minhas reservas → Cancelar (opcional).

**Administrador:** Login → Painel administrativo → Gerenciar quadras / Configurar horários / Bloquear horário / Consultar reservas.

### Protótipos desenvolvidos no Figma

Os protótipos do TennisBook foram desenvolvidos no Figma com o objetivo de representar as principais funcionalidades do sistema e facilitar a compreensão da interface.

#### Tela 1 — Login
<img width="1120" height="800" alt="01 · Login" src="https://github.com/user-attachments/assets/1cc779a9-5e93-4d11-abbe-87b3d276ccf6" />

#### Tela 2 — Cadastro de jogador
<img width="1120" height="800" alt="02 · Cadastro de jogador" src="https://github.com/user-attachments/assets/0540a06f-ad49-49f3-b61e-5e5d43e3b00b" />

#### Tela 3 — Consulta de quadras
<img width="1120" height="800" alt="03 · Quadras" src="https://github.com/user-attachments/assets/6ff7340e-c87a-4286-a7ac-7a61af75ddc2" />

#### Tela 4 — Datas e horários disponíveis
<img width="1120" height="800" alt="04 · Datas e horários" src="https://github.com/user-attachments/assets/80ba9c32-3ecf-49a8-a397-e6e73bc744db" />

#### Tela 5 — Confirmação de reserva
<img width="1120" height="800" alt="05 · Confirmação de reserva" src="https://github.com/user-attachments/assets/dfab2194-8161-4c86-9dc7-b75ca554d983" />

#### Tela 6 — Minhas reservas
<img width="1120" height="800" alt="06 · Minhas reservas" src="https://github.com/user-attachments/assets/c8f4adaf-e827-4eee-a318-9eccfb69aa66" />

#### Tela 7 — Painel administrativo
<img width="1120" height="800" alt="07 · Painel administrativo" src="https://github.com/user-attachments/assets/0a2590bb-6003-46f4-bedc-be3334a13fcc" />

#### Tela 8 — Bloqueio de horários para manutenção
<img width="1120" height="800" alt="08 · Bloqueio para manutenção" src="https://github.com/user-attachments/assets/a6c09e77-d017-438d-9b6b-61639ea13034" />

### Link do protótipo interativo

[Acessar protótipo TennisBook no Figma](https://www.figma.com/design/ApUKkX8PKFXUUxgtStkGEg/Sem-t%C3%ADtulo?node-id=0-1&t=xwWF0N7NTFMBmskI-1)