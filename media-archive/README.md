# Media Archive — catálogo e ingestão

Desenvolvi esta aplicação web com ASP.NET Core/.NET 10 com Razor Pages e persistência EF Core/SQLite. Oferece catálogo pesquisável, administração e ingestão versionada de metadados e miniaturas.

## Interface

Montei a demonstração visual com três registros sintéticos em um banco separado e usei uma conta administrativa local descartável. Na variante demonstrativa, ajustei temporariamente os menus, os filtros visíveis e os textos para apresentar um catálogo audiovisual genérico. O player exibe um quadro informativo. Ainda não validei a reprodução de vídeo.

![Busca com resultados e filtros do catálogo sintético](assets/screenshots/busca.png)

![Detalhe de um registro com quadro demonstrativo e metadados](assets/screenshots/detalhe.png)

![Painel administrativo do catálogo demonstrativo](assets/screenshots/administracao.png)

![Edição de metadados e listagem dos três registros fictícios](assets/screenshots/gerenciamento.png)

## Engenharia

- Renderização no servidor com Razor Pages, HTML, CSS e JavaScript.
- EF Core e SQLite com migrations; FTS5 com pesquisa textual e fallback relacional.
- API v1 com validação do manifesto, identidade estável e hash para reenvios idempotentes.
- Persistência de metadados e miniaturas; upload do binário de vídeo é responsabilidade de etapa separada.
- ASP.NET Core Identity, autorização por papel, administração, filtros e paginação.
- Favoritos, histórico, recomendações e internacionalização identificados no código; relevância de recomendações não medida.

## Validação e estado

Na validação local, obtive um build Release sem erros ou avisos e 132 testes aprovados (90 de serviços e 42 HTTP). Cinco migrations em SQLite novo. Na auditoria técnica, usei um único registro para confirmar criação, reenvio idempotente, consulta, persistência e busca. Ainda não homologuei a reprodução nem a integração externa.

[Validação detalhada](../docs/VALIDACAO.md) · [Voltar](../README.md)
