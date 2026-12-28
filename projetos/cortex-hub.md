# Cortex Hub

[← Voltar ao portfólio](../README.md)

Painel para acompanhar e acionar uma equipe de agentes de IA no Claude Code. Um único servidor reúne vários projetos e mostra, ao vivo, o que cada agente está fazendo.

**Código:** privado · **Imagens:** projeto e eventos de demonstração

![Cartões dos agentes e histórico de atividades](../imagens/cortex-operacoes.png)

## O problema

Quando vários agentes trabalham em projetos diferentes, fica difícil saber quem está fazendo o quê, o que já terminou e o que precisa de revisão.

## O que eu construí

- **Equipe de agentes:** papéis de planejamento, arquitetura, desenvolvimento, revisão, segurança, documentação e UI/UX, coordenados por um orquestrador.
- **Fluxo de trabalho:** a demanda passa por plano, implementação e revisão. Se a revisão reprovar, ela volta para o desenvolvedor.
- **Acompanhamento ao vivo:** atividade de cada agente, histórico de ações e métricas por demanda.
- **Vários projetos:** o servidor encontra os projetos configurados e permite alternar entre eles.
- **Envio de tarefas:** a tarefa sai do painel para o Claude Code, que edita os arquivos. No fim, o painel lista o que mudou.
- **Escritório animado:** os agentes aparecem em suas salas enquanto trabalham e circulam quando estão livres.

![Escritório animado com os agentes](../imagens/cortex-escritorio.png)

## Arquitetura

```mermaid
flowchart LR
  A[Agentes no Claude Code] -->|hooks| B[Arquivo de eventos]
  B --> C[Servidor Node.js]
  C --> D[Painel no navegador]
  D -->|nova tarefa| C
  C -->|modo headless| A
```

## Decisões técnicas

- **Revisão humana:** a execução pelo painel pode editar arquivos, mas o commit fica para depois da revisão.
- **Registro que não atrapalha:** se a gravação de um evento falhar, o agente continua o trabalho.
- **Eventos em arquivo:** cada ação vira uma linha JSON, sem precisar de banco de dados.
- **Sem dependências:** o servidor usa só os módulos nativos do Node.js, e o escritório é desenhado em Canvas.

## Tecnologias

Node.js, JavaScript, Canvas, Claude Code (agentes, hooks e modo headless)
