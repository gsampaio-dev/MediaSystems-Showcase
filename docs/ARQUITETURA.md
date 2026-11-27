# Arquitetura integrada

O desktop mantém o estado de processamento e publicação em filas persistentes, usa FFmpeg/FFprobe e registra os resultados de validação. O binário de vídeo segue por uma etapa separada de upload, dependente de adaptador compatível. O cliente HTTP encaminha um manifesto com identificador estável, metadados e miniaturas ao catálogo web.

O backend ASP.NET Core valida o contrato versionado e registra a ingestão em SQLite por meio de EF Core. A identidade da captura e o hash do manifesto permitem tratar reenvios. O servidor persiste metadados, mantém miniaturas em armazenamento próprio e atualiza o índice FTS5. As páginas Razor exibem catálogo e área administrativa.

```mermaid
flowchart TD
    D[VCR Pro] --> V[Validação e catálogo local]
    V --> Q[(Fila persistente)]
    Q -.-> U[Adaptador de upload externo]
    Q --> C[Cliente HTTP de publicação]
    C -->|Manifesto JSON e miniaturas| A[API v1]
    A --> B[(SQLite e EF Core)]
    A --> I[Armazenamento de miniaturas]
    B --> F[FTS5]
    B --> R[Razor Pages]
    F --> R
    I --> R
```

A API possui mecanismos de controle de acesso distintos da área administrativa. O cliente possui lógica para erros de transporte e consulta de confirmação. Controles encontrados no código não equivalem a uma auditoria de segurança.

**Comprovado:** comunicação HTTP direta entre o cliente desktop e o servidor local, com manifesto sintético, reenvio e consulta. **Não comprovado:** sequência automática desde fonte externa até upload e reprodução. O diagrama descreve a arquitetura, não uma execução ponta a ponta.
