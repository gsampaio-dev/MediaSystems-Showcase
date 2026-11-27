<p align="center"><img src="assets/banner.svg" alt="MediaSystems — VCR Pro e Media Archive" width="100%"></p>

# MediaSystems — processamento e catálogo de mídia

Desenvolvi dois projetos complementares para automatizar o processamento de mídia e organizar um acervo audiovisual. O VCR Pro coordena tarefas de mídia em um aplicativo desktop Windows; o Media Archive mantém um catálogo web pesquisável. A comunicação entre os dois utiliza uma API versionada para ingestão de metadados e miniaturas.

**Estado:** desenvolvimento e homologação local. Showcase técnico com dados sintéticos, não um serviço público de mídia.

## Evidências de engenharia

| VCR Pro | Media Archive | Integração |
| --- | --- | --- |
| 918 testes aprovados | 132 testes aprovados | 6 verificações HTTP em loopback |
| Build Release sem avisos ou erros | Build Release sem avisos ou erros | Reenvio idempotente e consulta de publicação |

Resultados da validação local de 27/11/2026. Dois cenários desktop foram excluídos por segurança; casos condicionais podem encerrar sem percorrer todos os caminhos. A versão desktop auditada contém alterações locais ainda não publicadas no repositório privado. As contagens não constituem comprovação de cobertura integral.

## VCR Pro — aplicação desktop

Orquestração de subprocessos, filas persistentes, critérios de duração e integridade, recuperação de falhas, organização de arquivos e extração de metadados.

<table><tr><td width="50%"><img src="vcr-pro/assets/screenshots/operacao.png" alt="Painel de operação em repouso" width="100%"></td><td width="50%"><img src="vcr-pro/assets/screenshots/fila.png" alt="Fila persistente com registros fictícios" width="100%"></td></tr></table>

Fiz as capturas da aplicação WPF em uma variante demonstrativa isolada, com ajustes temporários nos rótulos. Os estados da fila são fictícios.

**Stack:** C# · .NET 10 · WPF · SQLite · FFmpeg · FFprobe · xUnit

[Detalhes do VCR Pro](vcr-pro/README.md)

## Media Archive — aplicação web

Catálogo audiovisual com busca textual, filtros, taxonomia, administração por papel, persistência relacional e API de ingestão idempotente.

<table><tr><td width="50%"><img src="media-archive/assets/screenshots/busca.png" alt="Resultados da busca e filtros do catálogo sintético" width="100%"></td><td width="50%"><img src="media-archive/assets/screenshots/gerenciamento.png" alt="Formulário de edição de metadados e lista de vídeos" width="100%"></td></tr></table>

Para as capturas, montei um catálogo com três registros sintéticos em uma variante demonstrativa com ajustes temporários de apresentação. Na auditoria técnica anterior, validei a ingestão HTTP local com um único registro. O player da demonstração exibe um quadro informativo, e a reprodução de vídeo segue fora da validação.

**Stack:** C# · ASP.NET Core · Razor Pages · EF Core · SQLite/FTS5 · HTML · CSS · JavaScript · xUnit

[Detalhes do Media Archive](media-archive/README.md)

## Arquitetura

```mermaid
flowchart LR
    S[Fontes compatíveis] -.-> D[VCR Pro]
    D --> V[Processamento e validação]
    V --> Q[(Catálogo e filas SQLite)]
    Q -.-> U[Upload externo]
    Q --> C[Cliente HTTP]
    C -->|Manifesto e miniaturas| A[API de ingestão v1]
    A --> B[(SQLite web)]
    B --> F[Busca FTS5]
    F --> W[Catálogo Razor Pages]
    B --> W
```

O diagrama apresenta a arquitetura dos sistemas. Validei a comunicação acionando o cliente HTTP diretamente com um manifesto de teste; ainda não homologuei a sequência completa da origem à reprodução.

## Validação funcional

| Ensaio | Resultado observado |
| --- | --- |
| Arquivo sintético de 12 s | Rejeitado por duração no validador desktop |
| Arquivo sintético de 1.201 s | Aprovado pelo validador desktop |
| Arquivo inválido | Inconclusivo, preservado para revisão |
| Ingestão HTTP em loopback | Criação, reenvio idempotente e consulta confirmados |
| Persistência e pesquisa | Cinco migrations, um vídeo, um registro de ingestão, quatro miniaturas confirmadas e um resultado de busca |

O manifesto da API utilizou a amostra de 12 segundos em um ensaio separado, enviado diretamente pelo cliente HTTP. Não significa que um arquivo rejeitado pelo desktop tenha passado pela fila automática de publicação.

[Arquitetura detalhada](docs/ARQUITETURA.md) · [Validação](docs/VALIDACAO.md) · [Limitações](docs/LIMITACOES.md) · [Proveniência das evidências](docs/PROVENIENCIA.md)

## Escopo do repositório

Neste repositório compartilho documentação e capturas de um ambiente demonstrativo isolado. Mantenho código-fonte, histórico privado, bancos, configurações e mídias fora do showcase. Para utilizar outras fontes e destinos autorizados, preciso adaptar e homologar as integrações. Os projetos estão em desenvolvimento; ainda não os disponibilizo comercialmente nem realizei testes de escala ou uma auditoria abrangente de segurança.
