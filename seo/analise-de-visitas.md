# Análise de Visitas

Painel persistente de análise de visitas e buscas de websites: quem visita, de onde vem, tráfego humano versus bots/crawlers, países, páginas, consultas de busca, status HTTP, dispositivos e gráficos, com snapshots datados por fonte (Cloudflare, GA4, Search Console, Bing) e atualização diária somente leitura. Começa com hgpecas.com.br e melky.tech já adicionados, com medições reais rotuladas por fonte e período, sem números inventados.

## Como recriar com o Muse

```markdown
Crie um espaço chamado "Análise de Visitas", persistente e em português brasileiro, para analisar visitas e buscas de websites e identificar quem são os visitantes e de onde vêm. Já adicione hgpecas.com.br e melky.tech com as medições reais mais recentes disponíveis, cada número com fonte e período, sem inventar dados.

Inclua:
- Comparação entre sites e volume por janela (24h, 7 dias, 30 dias): requisições, visitas, pageviews, banda, cache hit e erros.
- Humano provável versus bot/scanner, com agentes principais nomeados e participação percentual.
- Países por métrica alternável (requisições e pageviews), páginas e caminhos mais acessados e sondados, TTFB quando medido.
- Buscas: cliques, impressões, consultas, páginas e países do Search Console e do Bing.
- Status HTTP, dispositivos, mitigações aplicadas e histórico de medições com gráficos de série temporal, países, humano vs bot, páginas, consultas, status e dispositivos.
- Adicionar, editar e remover sites; registrar medição manual; atualizar sob demanda e automaticamente uma vez por dia relendo os painéis somente leitura e gravando um novo snapshot por site.
- Série diária e dispositivos começam vazios quando não houver medição, sem números inventados.
- Credenciais nunca no espaço: só rótulo/referência ao cofre seguro. Nenhuma mudança em produção a partir do painel.
```
