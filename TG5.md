# TG5 — Diagrama de componentes

## Visão de alto nível
O TennisBook foi concebido como uma aplicação web com interface, API e banco de dados. O desenho abaixo apresenta os principais módulos e as dependências entre eles.

<img width="1011" height="159" alt="image" src="https://github.com/user-attachments/assets/0d587e9f-eb25-497e-8375-58e58cbda247" />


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
