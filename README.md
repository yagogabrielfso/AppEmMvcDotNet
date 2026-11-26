# AppLivrosDesafio

![.NET 6](https://img.shields.io/badge/.NET-6-512BD4?logo=dotnet)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core-MVC-512BD4)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

Aplicação web em ASP.NET Core MVC para cadastrar e organizar uma biblioteca pessoal de livros, com login de usuários.

## Funcionalidades
- Cadastro e login com ASP.NET Core Identity
- Cadastro, edição, visualização e exclusão de livros
- Listagem dos livros de cada usuário, com ordenação de A a Z e de Z a A

## Tecnologias
ASP.NET Core MVC · Entity Framework Core · MySQL (Pomelo) · ASP.NET Core Identity · Razor Views · Bootstrap

## Estrutura

```
AppLivrosDesafio/
├── Controllers/   Book, User e Home
├── ViewModels/    modelos usados pelas views
├── Views/         páginas Razor
├── Areas/         páginas do Identity
├── Data/          contexto do EF Core
└── Migrations/
```

## Como rodar

Pré-requisitos: [.NET SDK 6](https://dotnet.microsoft.com/download/dotnet/6.0) e MySQL.

```bash
git clone https://github.com/yagogabrielfso/AppEmMvcDotNet.git
cd AppEmMvcDotNet/AppLivrosDesafio

dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;User=root;Password=<sua senha>;Database=dbLivrosDesafio"

dotnet ef database update
dotnet run
```
