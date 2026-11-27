# Limitações

- Implementei o monitor de fontes e o adaptador de upload para integrações específicas. Para utilizar outras fontes autorizadas e destinos, preciso adaptar e homologar esses componentes.
- O VCR Pro aplica duração mínima de 1.200 segundos e exige trilhas de vídeo e áudio. Um acervo de clipes curtos ou de mídia sem áudio exigiria uma decisão explícita de produto. Mantive os critérios originais na demonstração.
- O player web de demonstração apresenta um quadro informativo. A reprodução por iframe depende de provedor e configuração compatíveis e ainda não foi validada. O serviço web importa manifesto e miniaturas. O binário de vídeo segue pelo upload separado.
- As sugestões da web usam sinais e relacionamentos do catálogo. A demonstração tem um único registro e evidencia a ingestão, a navegação e a busca. Ainda não medi a qualidade das recomendações em acervos maiores.
- Utilizei estados e velocidades fictícios na fila de demonstração. Não servem como métricas de transferência ou capacidade.
- Realizei a validação em ambiente local com dados controlados. Ainda não disponibilizo o sistema comercialmente, não realizei testes de carga ou escala nem concluí a homologação de integrações externas ou uma auditoria abrangente de segurança.

A versão desktop auditada contém alterações locais não publicadas; os resultados não podem ser atribuídos automaticamente ao código remoto. Ainda não confirmei a reprodução das contagens em uma instalação diferente.
