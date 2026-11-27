# VCR Pro — processamento e automação de mídia

Desenvolvi este aplicativo desktop em C#/.NET 10 com WPF. O motor coordena processos externos, valida arquivos, registra metadados e mantém estados persistentes para recuperação e novas tentativas.

## Interface

![Painel de operação em repouso](assets/screenshots/operacao.png)

![Fila de tarefas de demonstração](assets/screenshots/fila.png)

Capturei a interface em uma cópia temporária, com nomes, contas e estados fictícios. Mantive a descoberta e a transferência externa desativadas.

## Engenharia

- Separação entre App (WPF e view models), Core (contratos e políticas) e Engine (orquestração, persistência e integração).
- FFmpeg para operações de mídia e miniaturas; FFprobe para inspeção de contêiner e trilhas.
- Regras de duração mínima e presença de áudio e vídeo; resolução registrada sem mínimo geral observado.
- Catálogo, filas persistentes, controle de concorrência, retentativas e recuperação de arquivos parciais.
- Cliente HTTP de publicação e reconciliação de resultados, com upload externo como etapa separada.

## Validação e estado

Na validação local, obtive um build Release sem erros ou avisos e 918 testes selecionados aprovados, sem falhas; dois cenários excluídos antes da execução. A validação independente de três arquivos sintéticos comprovou rejeição por duração, aprovação e preservação de arquivo inconclusivo. O cliente HTTP foi exercitado em loopback. Não incluí descoberta externa, upload externo ou limpeza de acervo real na validação.

A versão auditada possui alterações locais não publicadas no repositório privado. Para utilizar outras fontes autorizadas, ainda preciso adaptar e homologar as integrações.

[Validação detalhada](../docs/VALIDACAO.md) · [Voltar](../README.md)
