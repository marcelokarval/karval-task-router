# Karval Task Router

**Roteamento adaptativo de modelos para agentes de IA**

[English](README.md)

**Status: somente especificação.** Este repositório contém o desenho, os contratos propostos e o plano de implementação. Ainda não há pacote instalável, servidor KTR em execução nem versão publicada. Repositório público pretendido: `marcelokarval/karval-task-router`.

## Por que KTR?

Quando vários agentes compartilham um orçamento de modelos, uma boa opção padrão raramente atende a todas as tarefas. Uma extração rápida, uma revisão independente e a continuação de um trabalho têm necessidades diferentes. Sem uma política comum, também é difícil distinguir o modelo recomendado, o solicitado pelo cliente e o que realmente executou a tarefa.

O KTR foi projetado para operadores de agentes, desenvolvedores de orquestração e equipes que precisam explicar a escolha de modelo entre diferentes clientes. Ele combina classificação de tarefas com regras de permissões, orçamento, capacidades dos modelos e continuidade. Um serviço compartilhado pode aplicar uma política consistente e registrar evidências sem vincular o fluxo ao OpenChamber, ao OmniRoute ou a um fornecedor de modelos.

## Uma interação futura

Um operador pede ao agente: “resuma os títulos deste guia público”. O cliente transforma o pedido em uma descrição delimitada: extrair texto, somente leitura, dados públicos, nova tarefa. O KTR classifica a tarefa elegível e usa o perfil `economy` para recomendar a combinação fictícia `example/compact#standard` sob a revisão `rev-17`. O cliente valida a combinação para essa tarefa e, se sua própria política autorizar, despacha a mesma tarefa e combinação pela interface nativa. Um recibo posterior pode indicar “aceito pelo cliente; modelo efetivo ainda não observado”. Uma continuação com admissão verificada para a mesma tarefa, projeto e escopo preserva a combinação se ela ainda for elegível.

Veja os [exemplos de payload](docs/examples.md) para essa interação e uma alteração rejeitada. Eles descrevem comportamento futuro.

## Arquitetura em resumo

```text
Cliente agente ── pedido tipado ──> KTR ── atributos permitidos ──> Adaptador do classificador
               <── decisão ────────┘  └── política + evidência ───> SQLite
         │
         ├── valida e despacha pela própria interface nativa
         └── informa admissão, observação e resultado separadamente
```

O KTR é planejado como serviço MCP em TypeScript/Node.js, com Streamable HTTP interno autenticado como transporte compartilhado principal. O classificador fornece uma categoria; a política resolve a combinação exata. O KTR não cria sessões, não intermedeia inferência e não trata um recibo como prova de execução. Prompts brutos e credenciais ficam fora do contrato de roteamento; a telemetria externa vem desativada por padrão. A aplicação obrigatória da política vale apenas nos caminhos do cliente com cobertura comprovada e ativação explícita.

## Resultados planejados

- **v0.1 Fundação → v0.2 MCP compartilhado:** rotas reproduzíveis e política revisionada passam a estar disponíveis por um serviço MCP com escopo definido.
- **v0.3 Skills e integração → v0.4 Gestão conversacional:** clientes compatíveis descobrem orientações verificadas e operadores podem simular alterações de política e submetê-las a aprovação independente.
- **v0.5 Observabilidade → v0.6 Inteligência → v0.7 Aplicação obrigatória:** comparar o roteamento com a execução observada, reproduzir decisões de política e qualificar os caminhos de despacho que podem aplicá-la.
- **v0.8 Comunidade e CLI → v1.0 Compatibilidade estável:** facilitar avaliação e uso e publicar um contrato estável e testado quando estiver pronto.

O [roadmap](docs/roadmap.md) define as evidências esperadas e o trabalho opcional. São metas, sem datas ou versões publicadas.

## Leia e contribua

- Para começar: [índice da documentação](docs/README.md) e [conceitos](docs/concepts.md).
- Para operadores e integradores: [configuração](docs/configuration.md), [integrações de clientes](docs/integrations.md) e [operações](docs/operations.md).
- Para quem implementa ou revisa: [arquitetura](docs/architecture.md), [contratos](docs/contracts.md) e [proposta OpenSpec](openspec/changes/define-karval-task-router/proposal.md).
- Para contribuir: [guia de contribuição](CONTRIBUTING.md), [código de conduta](CODE_OF_CONDUCT.md) e [histórico de mudanças](CHANGELOG.md). Para achados sensíveis, consulte a [política de segurança](SECURITY.md).

## Licença

[Apache License 2.0](LICENSE).
