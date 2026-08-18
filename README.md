# PizzaStore API

API REST minimalista para cadastro e gerenciamento de pizzas, desenvolvida com ASP.NET Core Minimal APIs e .NET 9. O projeto é pequeno e didático: os dados são mantidos em memória durante a execução da aplicação.

## Visão geral

A API disponibiliza operações para:

- listar todas as pizzas;
- consultar uma pizza pelo identificador;
- criar uma pizza;
- atualizar uma pizza existente;
- remover uma pizza;
- explorar e testar os endpoints pela interface Swagger em ambiente de desenvolvimento.

> **Importante:** não existe banco de dados neste projeto. A classe `PizzaDB` usa uma lista estática em memória. Todas as alterações são perdidas quando a aplicação é encerrada ou reiniciada.

## Tecnologias

- [.NET 9](https://dotnet.microsoft.com/pt-br/download/dotnet/9.0)
- ASP.NET Core Minimal APIs
- C# com tipos anuláveis habilitados
- Swagger/OpenAPI via `Swashbuckle.AspNetCore`

## Pré-requisitos

Instale o SDK do .NET 9 e confirme a instalação:

```bash
dotnet --version
```

A versão exibida deve ser compatível com o `TargetFramework` `net9.0` definido em `PizzaStore.csproj`.

## Como executar

1. Abra um terminal na pasta raiz do projeto, onde está o arquivo `PizzaStore.csproj`.
2. Restaure as dependências e compile o projeto:

```bash
dotnet restore
dotnet build
```

3. Inicie a API:

```bash
dotnet run
```

A aplicação será iniciada usando um dos perfis configurados em `Properties/launchSettings.json`.

### URLs locais

| Perfil | URL |
|---|---|
| HTTP | `http://localhost:5265` |
| HTTPS | `https://localhost:7246` |

Ao usar o perfil HTTPS pela primeira vez, o .NET pode solicitar confiança no certificado de desenvolvimento. Para executar explicitamente um perfil:

```bash
dotnet run --launch-profile http
dotnet run --launch-profile https
```

A variável `ASPNETCORE_ENVIRONMENT` dos perfis locais é definida como `Development`. Isso habilita o Swagger.

## Swagger e OpenAPI

Com a aplicação em execução no ambiente de desenvolvimento, acesse:

- Swagger UI: `http://localhost:5265/swagger`
- Documento OpenAPI: `http://localhost:5265/swagger/v1/swagger.json`

Também é possível usar as URLs HTTPS equivalentes:

- `https://localhost:7246/swagger`
- `https://localhost:7246/swagger/v1/swagger.json`

A interface Swagger permite visualizar o contrato e executar requisições diretamente no navegador.

## Modelo de dados

O recurso principal é `Pizza`:

```json
{
  "id": 4,
  "name": "Margherita"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | `integer` | Sim para criação e atualização | Identificador da pizza |
| `name` | `string` | Não no modelo atual | Nome ou descrição da pizza |

A API inicia com três registros:

```json
[
  {
    "id": 1,
    "name": "Montemagno, Pizza shaped like a great mountain"
  },
  {
    "id": 2,
    "name": "The Galloway, Pizza shaped like a submarine, silent but deadly"
  },
  {
    "id": 3,
    "name": "The Noring, Pizza shaped like a Viking helmet, where's the mead"
  }
]
```

## Endpoints

A URL base usada nos exemplos abaixo é `http://localhost:5265`. Substitua-a pela URL HTTPS quando necessário.

### `GET /`

Verifica se a aplicação está respondendo.

```bash
curl http://localhost:5265/
```

Resposta:

```text
Hello World!
```

### `GET /pizzas`

Retorna todas as pizzas cadastradas.

```bash
curl http://localhost:5265/pizzas
```

Resposta de exemplo:

```json
[
  {
    "id": 1,
    "name": "Montemagno, Pizza shaped like a great mountain"
  },
  {
    "id": 2,
    "name": "The Galloway, Pizza shaped like a submarine, silent but deadly"
  }
]
```

### `GET /pizzas/{id}`

Retorna uma pizza pelo `id` informado.

```bash
curl http://localhost:5265/pizzas/1
```

Quando o identificador não é encontrado, o método atual retorna `null` no corpo da resposta.

### `POST /pizzas`

Adiciona uma nova pizza. O `id` deve ser enviado pelo cliente; o código atual não gera identificadores automaticamente nem valida duplicidade.

```bash
curl -X POST http://localhost:5265/pizzas \
  -H "Content-Type: application/json" \
  -d '{"id":4,"name":"Margherita"}'
```

Resposta de exemplo:

```json
{
  "id": 4,
  "name": "Margherita"
}
```

### `PUT /pizzas`

Atualiza a pizza cujo `id` está no corpo da requisição. O endpoint não usa um parâmetro de rota.

```bash
curl -X PUT http://localhost:5265/pizzas \
  -H "Content-Type: application/json" \
  -d '{"id":4,"name":"Margherita com manjericão"}'
```

O método atual devolve o objeto enviado, mesmo que nenhum registro com esse `id` exista. Portanto, a ausência de uma pizza não é sinalizada explicitamente como `404` pela implementação atual.

### `DELETE /pizzas/{id}`

Remove todas as pizzas com o `id` informado.

```bash
curl -X DELETE http://localhost:5265/pizzas/4
```

O método não retorna um objeto no corpo da resposta.

## Fluxo rápido de teste

Com a API rodando, execute:

```bash
curl http://localhost:5265/pizzas

curl -X POST http://localhost:5265/pizzas \
  -H "Content-Type: application/json" \
  -d '{"id":4,"name":"Calabresa"}'

curl http://localhost:5265/pizzas/4

curl -X PUT http://localhost:5265/pizzas \
  -H "Content-Type: application/json" \
  -d '{"id":4,"name":"Calabresa com cebola"}'

curl -X DELETE http://localhost:5265/pizzas/4

curl http://localhost:5265/pizzas/4
```

## Estrutura do projeto

```text
.
├── appsettings.Development.json  # Configurações de desenvolvimento
├── appsettings.json              # Configurações gerais e logging
├── Db.cs                         # Modelo Pizza e armazenamento em memória
├── PizzaStore.csproj             # Framework e dependências do projeto
├── PizzaStore.sln                # Solução .NET
├── Program.cs                    # Configuração da aplicação e endpoints
└── Properties/
    └── launchSettings.json       # Perfis, portas e ambiente local
```

## Como os dados são armazenados

A classe `PizzaDB` mantém uma lista estática com registros iniciais. As operações CRUD atuam diretamente nessa lista:

- `GetPizzas()` retorna a lista completa;
- `GetPizza(id)` procura um registro pelo identificador;
- `CreatePizza(pizza)` adiciona o objeto recebido;
- `UpdatePizza(pizza)` altera o nome quando encontra o mesmo `id`;
- `RemovePizza(id)` remove registros com o identificador informado.

Esse armazenamento é adequado para demonstrações e estudos de Minimal APIs, mas não para produção. Para um cenário real, seria necessário adicionar persistência, validação, tratamento de erros, controle de concorrência e autenticação/autorização.

## Configuração

As configurações atuais ficam em `appsettings.json` e `appsettings.Development.json`. No momento, elas controlam principalmente os níveis de logging. Não há string de conexão, segredo ou configuração de banco de dados.

As portas e o ambiente de execução local são definidos em `Properties/launchSettings.json`.

## Publicação

Para gerar uma versão de publicação:

```bash
dotnet publish -c Release -o ./publish
```

O conteúdo da pasta `publish` pode ser executado em um ambiente que tenha o runtime compatível do .NET instalado:

```bash
dotnet ./publish/PizzaStore.dll
```

Em produção, configure o ambiente adequadamente. O Swagger é registrado somente quando `app.Environment.IsDevelopment()` é verdadeiro.

## Limitações conhecidas

- os dados não são persistidos;
- não há autenticação ou autorização;
- não há validação de campos ou regras de negócio;
- o `POST` não gera `id` automaticamente;
- não há verificação de `id` duplicado;
- o `PUT` não informa `404` quando o registro não existe;
- não há testes automatizados no projeto atual;
- o armazenamento estático não é apropriado para múltiplas instâncias da aplicação.

## Licença

Este repositório não contém um arquivo de licença. Consulte o responsável pelo projeto antes de redistribuir ou utilizar o código em outro contexto.
