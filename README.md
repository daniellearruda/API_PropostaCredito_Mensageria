# Backend Challenge — Mensageria com RabbitMQ e .NET 8

## Visão Geral
Sistema distribuído que simula um fluxo de aprovação de proposta de cartão:
1. **ClientService** — recebe cadastro de cliente.
2. **ProposalService** — analisa proposta e gera pontuação (score).
3. **CardService** — emite cartão de crédito com base na proposta aprovada.

Mensageria feita com **MassTransit + RabbitMQ** e persistência com **Entity Framework Core + SQL Server LocalDB**.

---

## Tecnologias
- .NET 8
- MassTransit
- RabbitMQ (via Docker)
- Entity Framework Core
- SQL Server LocalDB
- Swagger UI
- Serilog (opcional)

---

## Subindo o RabbitMQ
Antes de rodar o sistema, execute o RabbitMQ via Docker:

```bash
docker compose up -d
```

Acesse:
- [http://localhost:15672](http://localhost:15672)  
  **Usuário:** `user`  
  **Senha:** `password`

---

## Executando o sistema
No Visual Studio:
1. Configure **vários projetos de inicialização** (`ClientService`, `ProposalService`, `CardService`).
2. Pressione **F5** para rodar todos.

Ou via terminal:
```bash
dotnet run --project ./ClientService
dotnet run --project ./ProposalService
dotnet run --project ./CardService
```

---

## Teste do fluxo

1. Abra o **Swagger** do ClientService (`https://localhost:5001/swagger` ou `http://localhost:5000/swagger`).
2. Envie o POST `/clients`:

```json
{
  "name": "Maria Souza",
  "cpf": "98765432100"
}
```

3. Observe:
   - O `ProposalService` grava a proposta e publica o evento.
   - O `CardService` consome o evento e cria o cartão.
   - Ambos os bancos (`ProposalServiceDb`, `CardServiceDb`) são atualizados.

---

## Banco de Dados
- **ProposalServiceDb** — tabela `Proposals`
- **CardServiceDb** — tabela `Cards`
- Ambos criados automaticamente via `dotnet ef database update`.

---

## Docker Compose (RabbitMQ)
```yaml
version: '3.8'
services:
  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: user
      RABBITMQ_DEFAULT_PASS: password
```

---

## Autor
Desenvolvido por **Danielle Torres** — desafio técnico de backend (.NET 8 + mensageria + EF Core).
