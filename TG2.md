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
A ferramenta indicada para a entrega é **Figma**. As telas devem ser criadas e conectadas no Figma; os quadros abaixo definem os elementos e a navegação que deverão aparecer no protótipo. **Adicionar nesta página capturas reais do Figma e, opcionalmente, o link interativo após criá-lo.**

| Tela | Elementos principais | Objetivo |
|---|---|---|
| 1. Login | E-mail, senha, Entrar, Criar conta | Autenticar usuário |
| 2. Cadastro | Nome, e-mail, senha, Cadastrar | Criar conta de jogador |
| 3. Disponibilidade | Data, lista de quadras, horários, Reservar | Encontrar horário livre |
| 4. Confirmar reserva | Quadra, data, início/fim, Confirmar, Voltar | Revisar dados antes da reserva |
| 5. Minhas reservas | Lista de reservas, status, Cancelar | Consultar e cancelar agendamentos |
| 6. Painel administrativo | Quadras, horários, bloqueios, reservas | Acessar funções do administrador |
| 7. Gerenciar quadras | Nova quadra, editar, ativar/desativar | Manter cadastro de quadras |
| 8. Bloquear horário | Quadra, data, início/fim, motivo, Salvar | Registrar manutenção |

### Fluxos de navegação
**Jogador:** Login → Disponibilidade → Confirmar reserva → Minhas reservas → Cancelar (opcional).

**Administrador:** Login → Painel administrativo → Gerenciar quadras / Configurar horários / Bloquear horário / Consultar reservas.

### Wireframes de referência (baixa fidelidade)
```text
TELA 3 — DISPONIBILIDADE
+------------------------------------------+
| TennisBook          Minhas reservas | Sair|
| Data: [__/__/____]   [Pesquisar]          |
| Quadra 1 (Saibro)                        |
| [08:00] [09:00] [10:00] [11:00]           |
| Quadra 2 (Rápida)                        |
| [08:00] [09:00] [10:00] [11:00]           |
+------------------------------------------+

TELA 4 — CONFIRMAR RESERVA
+------------------------------------------+
| Confirmar reserva                         |
| Quadra: Quadra 1                          |
| Data: 25/11/2026                         |
| Horário: 09:00 às 10:00                   |
| [Voltar]              [Confirmar]         |
+------------------------------------------+
```

### Evidências do protótipo
- **Capturas das telas no Figma:** inserir imagens exportadas.
- **Link interativo:** inserir URL compartilhável do Figma.
- **Teste de navegação:** verificar que botões principais levam às telas previstas.
