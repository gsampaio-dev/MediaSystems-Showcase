# VCR Pro — processamento e automação de mídia

Aplicativo desktop C#/.NET 10 com WPF. O motor coordena processos externos, valida arquivos, registra metadados e mantém estados persistentes para recuperação e novas tentativas.

## Interface

![Painel de operação em repouso](assets/screenshots/operacao.png)

![Fila de tarefas de demonstração](assets/screenshots/fila.png)

Capturas reais da interface em cópia temporária. Descoberta e transferência externa permaneceram inativas; nomes, contas e estados são fictícios.

## Engenharia

- Separação entre App (WPF e view models), Core (contratos e políticas) e Engine (orquestração, persistência e integração).
- FFmpeg para operações de mídia e miniaturas; FFprobe para inspeção de contêiner e trilhas.
- Regras de duração mínima e presença de áudio e vídeo; resolução registrada sem mínimo geral observado.
- Catálogo, filas persistentes, controle de concorrência, retentativas e recuperação de arquivos parciais.
- Cliente HTTP de publicação e reconciliação de resultados, com upload externo como etapa separada.

## Validação e estado

Build Release sem erros ou avisos. 918 testes selecionados aprovados, zero falhas; dois cenários excluídos antes da execução. A validação independente de três arquivos sintéticos comprovou rejeição por duração, aprovação e preservação de arquivo inconclusivo. O cliente HTTP foi exercitado em loopback. Não houve descoberta externa, upload externo nem teste de limpeza em acervo real.

A versão auditada possui alterações locais não publicadas no repositório privado. O código requer adaptação para outras fontes compatíveis e autorizadas.

[Validação detalhada](../docs/VALIDACAO.md) · [Voltar](../README.md)
