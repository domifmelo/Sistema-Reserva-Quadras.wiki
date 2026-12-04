# TG4 — Diagrama de sequência e padrões GRASP

## Caso de uso escolhido: UC04 — Reservar quadra
O jogador solicita a reserva de uma quadra. O controlador coordena a operação, enquanto os objetos do domínio verificam regras e a persistência confirma o registro sem conflitos.

### Diagrama UML de sequência
```mermaid
sequenceDiagram
actor Jogador
participant Tela as TelaReserva
participant Ctrl as ReservaController
participant Serv as ReservaService
participant Repo as ReservaRepository
participant DB as BancoDeDados
Jogador->>Tela: Escolhe quadra, data e horário
Tela->>Ctrl: solicitarReserva(quadra, inicio)
Ctrl->>Serv: criarReserva(jogador, quadra, inicio)
Serv->>Repo: verificarEInserirAtomicamente(dados)
Repo->>DB: Iniciar transação e bloquear conflitos
DB-->>Repo: Reservas e bloqueios existentes
Note over Repo,DB: Validar horário, limite e sobreposição na transação
alt Horário e regras válidos
Repo->>DB: Inserir reserva confirmada
DB-->>Repo: Reserva criada
Repo-->>Serv: Reserva confirmada
Serv-->>Ctrl: Resultado de sucesso
Ctrl-->>Tela: Confirmação e identificador
Tela-->>Jogador: Exibe reserva confirmada
else Conflito ou regra violada
Repo-->>Serv: Erro de validação
Serv-->>Ctrl: Resultado de falha
Ctrl-->>Tela: Mensagem de erro
Tela-->>Jogador: Solicita outro horário
end
```

## Aplicação dos padrões GRASP

### Controlador (Controller)
**ReservaController** recebe a operação da interface e coordena a chamada ao serviço. A interface não executa diretamente as regras de negócio.

### Especialista na Informação (Information Expert)
### Especialista na Informação (Information Expert)

**ReservaService** coordena a aplicação das regras de negócio.
**ReservaRepository** realiza a verificação final de disponibilidade
e conflitos dentro de uma transação. **Reserva** conhece seus
próprios dados e status.

### Criador (Creator)
**ReservaService** organiza a criação de uma **Reserva** após validar as condições, pois é responsável pelo processo de registro. A persistência efetiva fica no repositório.

### Baixo Acoplamento (Low Coupling)
A tela comunica-se apenas com o controlador. O serviço depende de uma abstração de repositório, não de comandos SQL espalhados pela interface.

### Alta Coesão (High Cohesion)
Cada elemento concentra uma responsabilidade: tela apresenta informações, controlador recebe requisições, serviço aplica regras e repositório persiste dados.

### Justificativa
Essa divisão facilita manutenção e testes. A checagem final de conflitos deve ocorrer de modo atômico no banco, para evitar duas reservas simultâneas do mesmo horário.
