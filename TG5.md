# TG5 — Diagrama de componentes

## Visão de alto nível
O TennisBook foi concebido como uma aplicação web com interface, API e banco de dados. O desenho abaixo apresenta os principais módulos e as dependências entre eles.

```mermaid
flowchart LR
  J[Jogador ou Administrador] --> UI[Interface Web]
  UI --> API[API / Controladores]
  API --> AUTH[Autenticação e Acesso]
  API --> RES[Gestão de Reservas]
  API --> QUA[Gestão de Quadras e Horários]
  RES --> QUA
  RES --> PERSIST[Camada de Persistência]
  QUA --> PERSIST
  AUTH --> PERSIST
  PERSIST --> DB[(Banco de Dados)]
```

## Responsabilidades dos componentes
| Componente | Função |
|---|---|
| Interface Web | Apresenta formulários, horários e mensagens ao usuário. |
| API / Controladores | Recebe requisições, valida formato de entrada e encaminha operações. |
| Autenticação e Acesso | Verifica identidade e permissões por perfil. |
| Gestão de Reservas | Aplica regras para criar, listar e cancelar reservas. |
| Gestão de Quadras e Horários | Mantém quadras, funcionamento e bloqueios. |
| Camada de Persistência | Executa consultas e gravações no banco. |
| Banco de Dados | Armazena usuários, quadras, reservas e bloqueios. |

## Por que os componentes estão conectados?
- **Interface → API:** a interface solicita operações e recebe respostas.
- **API → Autenticação:** operações protegidas exigem validação de acesso.
- **API → Reservas / Quadras:** a API encaminha cada pedido ao módulo responsável.
- **Reservas → Quadras e Horários:** uma reserva depende da disponibilidade e da situação da quadra.
- **Módulos de negócio → Persistência:** precisam consultar e armazenar informações sem lidar diretamente com SQL.
- **Persistência → Banco:** concentra o acesso aos dados.

**Observação:** o diagrama é uma proposta arquitetural do projeto, não uma afirmação de que os módulos já foram implementados.
