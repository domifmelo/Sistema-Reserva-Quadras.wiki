# TG6 — Diagrama de pacotes

## Arquitetura escolhida
Foi escolhida uma **arquitetura em camadas** para separar interface, aplicação, domínio e infraestrutura. Essa organização é simples e adequada ao tamanho do TennisBook.

### Diagrama UML de pacotes
```mermaid
flowchart TB
  subgraph AP[Pacote apresentacao]
    T[Telas e componentes visuais]
  end
  subgraph APP[Pacote aplicacao]
    C[Controladores e casos de uso]
  end
  subgraph DOM[Pacote dominio]
    E[Entidades e regras de negocio]
  end
  subgraph INF[Pacote infraestrutura]
    R[Repositorios e acesso a dados]
  end
  T --> C
  C --> E
  C --> R
  R --> E
  R --> BD[(Banco de Dados)]
```

## Organização sugerida
```text
tennisbook/
  apresentacao/
    Login
    Disponibilidade
    MinhasReservas
    PainelAdministrador
  aplicacao/
    AuthController
    ReservaController
    QuadraController
    ReservaService
  dominio/
    Usuario
    Quadra
    HorarioFuncionamento
    Reserva
    Bloqueio
  infraestrutura/
    UsuarioRepository
    QuadraRepository
    ReservaRepository
    BloqueioRepository
```

## Justificativa da arquitetura
- **Apresentação:** reúne as telas e interações com os usuários.
- **Aplicação:** coordena casos de uso e o fluxo de requisições.
- **Domínio:** contém os conceitos e regras centrais do negócio.
- **Infraestrutura:** realiza a persistência e a comunicação com o banco.

As dependências entre pacotes foram organizadas para evitar que telas manipulem diretamente o banco de dados. A arquitetura facilita alterações na interface ou na tecnologia de persistência sem reescrever as regras principais de reserva.

**Observação:** esta é uma proposta de arquitetura para a modelagem acadêmica; não exige implementação integral do sistema.
