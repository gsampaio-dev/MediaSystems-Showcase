# Validação técnica

Execuções novas em 27 de novembro de 2026, em Windows, com .NET SDK 10.0.401, configuração Release e cópias isoladas das versões auditadas. A versão desktop inclui alterações locais não publicadas.

| Verificação | Resultado |
| --- | --- |
| Build de VCR Pro e Media Archive | 2 soluções compiladas, ambas com 0 avisos e 0 erros. |
| Testes xUnit de VCR Pro | 918 aprovados, 0 falhas, 0 marcados como ignorados entre os casos selecionados. Dois cenários excluídos por filtro. |
| Testes xUnit de Media Archive | 90 de serviços e 42 do host HTTP, todos aprovados. |
| Arquivos sintéticos via FFmpeg e FFprobe | 12 s abaixo do mínimo, 1.201 s aprovados e arquivo inválido preservado para inspeção. |
| Interoperabilidade local cliente desktop e web | Seis verificações passaram. Ausência de chave, versão inválida, consulta de ID inexistente, criação, reenvio idempotente e consulta da publicação confirmada. |
| Persistência e busca web | Cinco migrations aplicadas. Após reenvio, um vídeo e um registro de ingestão para a captura. Quatro miniaturas confirmadas e um resultado FTS5 para a consulta de teste. |
| Verificação visual | Quatro telas WPF e seis páginas do Media Archive em Chromium. O teste web percorreu a interface do catálogo e a área autenticada de administração. |

Casos condicionais podem encerrar antecipadamente se uma dependência estiver indisponível. Os resultados são os reportados pelo agente responsável pela execução local, não foram reexecutados durante a preparação deste showcase.

A amostra de 12 s foi enviada diretamente pelo cliente HTTP com um manifesto de teste. Ela exercita a API web e, separadamente, a regra de rejeição do desktop. A amostra de 1.201 s foi usada para comprovar a aprovação no validador. As capturas e os pareceres são das execuções novas. Registros históricos serviram apenas como contexto da auditoria.
