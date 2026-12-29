# Catálogo de produtos · ASP.NET Core MVC

**Exemplo didático** · .NET 8 · Razor · Identity · EF Core · SQL Server

Aplicação de ensino para cadastrar produtos, preços e estoque em formulários renderizados no servidor. O projeto combina ASP.NET Core MVC, Identity, EF Core e SQL Server.

## Fluxo de uma requisição

```mermaid
flowchart LR
    Root["/"] --> H[HomeController.LoginRedirect]
    H -->|Anônimo| I[Login do Identity]
    H -->|Autenticado| P[ProdutosController]
    P --> D[ApplicationDbContext] --> S[(SQL Server)]
    P --> V[Views Razor]
```

O diagrama descreve a navegação iniciada pela página inicial. Um redirecionamento escolhe a página de destino; não aplica sozinho políticas de acesso às ações de produtos.

`Program.cs` configura Identity, rotas e banco. `Controllers/` trata as requisições, `Models/` contém validações, `Views/Produtos/` renderiza o catálogo e `Data/` e `Migrations/` definem persistência. O CRUD permanece no controller para deixar o fluxo MVC visível durante a aula.

## Pré-requisitos

- SDK do .NET 8.
- SQL Server LocalDB ou outra instância SQL Server local.
- CLI do EF Core 8.0.11, conforme o exemplo abaixo.

## Executar localmente

Os comandos usam Windows LocalDB com autenticação integrada e uma base de desenvolvimento dedicada. Execute-os na raiz:

```powershell
dotnet restore
dotnet build --no-restore
dotnet tool install --tool-path ./.tools dotnet-ef --version 8.0.11
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=FlexaCatalogDemo;Integrated Security=True'
$env:ASPNETCORE_ENVIRONMENT = 'Development'
.\.tools\dotnet-ef database update
dotnet run --no-launch-profile --urls http://localhost:5080
```

A variável substitui `ConnectionStrings:DefaultConnection` de `appsettings.json`. Confira a instância antes de aplicar migrations e use somente dados descartáveis. Não armazene credenciais no repositório.

## Verificação manual

1. Abra `http://localhost:5080/` em uma sessão do navegador. A página inicial redireciona para o login do Identity.
2. Com uma conta local descartável, abra a lista de produtos e crie um registro.
3. Consulte detalhes, edite o estoque, recarregue e confira a persistência.
4. Envie um preço abaixo do limite para observar a validação.
5. Exclua o registro de teste e confira a lista.

As ações MVC incluem Create, Details, Edit e Delete em `/Produtos`. Não há API JSON separada nem suíte automatizada.

## Limitações conhecidas

O modelo exige nome e preço entre 0,1 e 99999; o estoque não tem mínimo explícito. Antes de implantar, verifique autorização e antifalsificação nas operações de escrita, teste fluxos anônimos e autenticados e trate registros removidos durante uma requisição.

Um redirecionamento da página inicial confirma apenas navegação; ele não comprova autorização dos endpoints. [Versão em inglês](README.en.md).
