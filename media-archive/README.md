# Media Archive — catálogo e ingestão

Aplicação web ASP.NET Core/.NET 10 com Razor Pages e persistência EF Core/SQLite. Oferece catálogo pesquisável, administração e ingestão versionada de metadados e miniaturas.

## Interface

![Busca e filtros](assets/screenshots/busca.png)

![Detalhe com quadro de demonstração](assets/screenshots/detalhe.png)

![Painel administrativo](assets/screenshots/administracao.png)

![Gerenciamento do registro ingerido](assets/screenshots/gerenciamento.png)

O catálogo de teste contém um registro sintético. O player apresenta um quadro de demonstração, sem reproduzir vídeo. A administração foi acessada com uma conta local descartável.

## Engenharia

- Renderização no servidor com Razor Pages, HTML, CSS e JavaScript.
- EF Core e SQLite com migrations; FTS5 com pesquisa textual e fallback relacional.
- API v1 com validação do manifesto, identidade estável e hash para reenvios idempotentes.
- Persistência de metadados e miniaturas; upload do binário de vídeo é responsabilidade de etapa separada.
- ASP.NET Core Identity, autorização por papel, administração, filtros e paginação.
- Favoritos, histórico, recomendações e internacionalização identificados no código; relevância de recomendações não medida.

## Validação e estado

Build Release sem erros ou avisos. 132 testes aprovados (90 de serviços e 42 HTTP). Cinco migrations em SQLite novo. A ingestão local confirmou criação, reenvio idempotente, consulta, persistência e busca. Reprodução e integração externa permanecem fora da homologação.

[Validação detalhada](../docs/VALIDACAO.md) · [Voltar](../README.md)
