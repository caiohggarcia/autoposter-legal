# Equipe Caio

A equipe de IA do Caio. Cada funcionário é uma tarefa agendada (em claude.ai/code, Tarefas agendadas). Tudo o que eles fazem aparece na Central.

**Central da Equipe:** https://claude.ai/artifact/EKUjjGFWG5i2g14zdgf4nz
O código da página está em `central.html`.

## Como funciona

1. **Os funcionários trabalham no horário deles.** Cada um continua entregando no canal de sempre (e-mail, notificação, WhatsApp) e também passa a aparecer na Central.
2. **O Gerente da Equipe recolhe tudo** às 8h13, 13h13 e 19h13. Ele lê o resultado de cada execução e cria um card na Central: relatório, alerta ou pedido de aprovação. Às 19h ele fecha o dia.
3. **Você decide na Central.**
   - **Esperando você:** aprovar, pedir ajuste ou "agora não". Se marcar "avisar agora", o funcionário roda de novo na hora com a sua resposta.
   - **Equipe:** ver quem está ligado, rodar agora, ligar ou desligar.
   - **Pedidos:** escrever um pedido para alguém. Com "começar agora", ele já começa; sem isso, o Gerente repassa na próxima rodada.
4. **Regra de ouro:** nada é enviado, publicado, pago ou apagado sem o seu sim, a não ser o que você já autorizou nas instruções de cada tarefa.

## O banco da Central

| Coleção | Para quê | Campos |
|---|---|---|
| `funcionarios` | quem é quem | nome, cargo, area, ordem, frentes, trigger_id, rotina, faz, ultima_coleta, ultimo_resumo |
| `entregas` | o que cada um entregou | funcionario, titulo, resumo, detalhes, frente, tipo (relatorio, alerta, aprovacao), status (feito, aguardando, aprovado, ajuste, arquivado), criado_em, origem_sessao, link, resposta |
| `pedidos` | o que você pediu | texto, para, status (novo, em_andamento, feito), criado_em, resposta |

Áreas usadas na página: Direção, Secretaria, Jurídico, Social Media, Tráfego e Vendas, Financeiro, Mentoria, Operações.
Frentes: OAB, Inconformare, Caderno Aberto, Advocacia, MGD e chácara, Pessoal.

## Como contratar um funcionário novo

1. Crie a tarefa agendada (peça ao Claude: "contrate um funcionário para ...").
2. Cadastre o funcionário na coleção `funcionarios` com o `trigger_id` da tarefa.
3. Pronto: o Gerente já passa a recolher o trabalho dele. Se quiser que ele entregue direto na Central, sem esperar o Gerente, cole no fim das instruções dele o bloco abaixo.

```
CENTRAL DA EQUIPE: no fim, registre a entrega em https://claude.ai/artifact/EKUjjGFWG5i2g14zdgf4nz
com ArtifactData (ToolSearch "select:ArtifactData"), action "set", collection "entregas",
doc_id "<seu id>-AAAAMMDDHHMM", campos funcionario, titulo, resumo (2 a 4 frases), detalhes,
frente, tipo (relatorio | alerta | aprovacao), status ("aguardando" para alerta e aprovacao,
senão "feito"), criado_em (ISO). Leia também os pedidos com para == "<seu id>" e status "novo",
faça o que for possível e marque "feito" com uma resposta curta (update com if_version).
```

## Quem é quem (29/11/2026)

| Área | Funcionário | Quando |
|---|---|---|
| Direção | Gerente da Equipe | todo dia 8h13, 13h13, 19h13 |
| Secretaria | Secretária | seg a sex 7h38 |
| Secretaria | Assistente Pessoal (resumo da manhã) | desligado |
| Jurídico | Advogado de Prazos | seg e sex 8h55 |
| Jurídico | Advogado da Revplast | seg e sex 8h52 |
| Jurídico | Revisor Jurídico OAB | seg 7h51 |
| Social Media | Social Media OAB | todo dia 6h44 |
| Social Media | Estrategista de Conteúdo | dom 9h46 |
| Social Media | Estrategista Digital | dom 19h50 |
| Social Media | Lembrete de Posts | seg a sex 5h38 |
| Social Media | Agendador TikTok OAB | a cada 5 dias 15h17 |
| Social Media | Carrosséis TikTok OAB, Conferência da Noite | desligados |
| Tráfego e Vendas | Gestor de Tráfego | todo dia 21h41 |
| Financeiro | Financeiro (semana) | seg 10h22 |
| Financeiro | Assessor Financeiro (mês) | dia 10, 9h |
| Financeiro | Cobrança dos Inquilinos | dia 5, 8h46 |
| Mentoria | Assistente da Mentoria | qui 13h52 |
| Operações | Organizador de Downloads | dom 10h |
| Operações | Check-in do Autoposter | dia 24, 9h |

Horários de Brasília.
