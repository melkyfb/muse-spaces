# Auto SEO Audit

Fila e registro de execuções de auditoria técnica de SEO: alvos com autorização registrada, coleta somente leitura executada pelo Muse a partir de um brief fechado, propostas P0/P1/P2 com aprovação item a item, verificação em produção distinguindo commit, deploy e estado público confirmado, reteste por item, rechecagem somente leitura agendável e contrato JSON versionado exportável e trava anti-duplicata de uma execução ativa por alvo. Mudança em produção nunca é automática.

## Como recriar com o Muse

```markdown
Crie um espaço chamado "Auto SEO Audit", persistente e em português brasileiro, separado, apenas como fila e registro de execuções de auditoria técnica de SEO. Quem executa a coleta é o Muse seguindo uma skill de auditoria de produção (inventário somente leitura, itens P0/P1/P2 numerados estáveis, aprovação item a item, rollback, verificação em produção com request novo). Mudanças só após aprovação item a item.

MVP:
- Alvos: domínio, URLs-semente, idiomas/locales, ambiente (produção/staging/homologação) e janela.
- Autorização registrada para painéis/repositório: responsável autorizador, data, referência (contrato/ticket/e-mail) e confirmação explícita. Sem autorização confirmada, botão de executar bloqueado.
- Credenciais nunca em campos comuns: só rótulo da conta e referência ao cofre seguro.
- Fila de execuções com estados: solicitada → coletando → aguardando aprovação → aplicando item aprovado → verificando em produção → concluída/falhou. Histórico por execução com diff antes/depois.
- Trava anti-duplicata: no máximo uma execução ativa por alvo (solicitada, coletando, aguardando aprovação, aplicando ou verificando). O servidor recusa criar/disparar nova execução para alvo que já tenha execução ativa, retornando erro claro com o ID da execução ativa, sem criar duplicata nem disparar o executor. Na UI, o botão Executar do alvo fica desabilitado com o motivo enquanto houver execução ativa dele.
- Coleta somente leitura: crawl interno limitado e respeitoso, robots.txt, sitemap-index e filhos, status/redirects, canonical, hreflang/x-default, title/description únicos e comprimentos, H1/estrutura, Open Graph/Twitter, JSON-LD, favicon/manifest, links internos e URLs com query, páginas órfãs (sitemap × links), soft 404 × 404 real, imagens (alt, dimensões, peso, formato), PDFs e X-Robots-Tag, performance pública quando mensurável sem inventar Core Web Vitals.
- Fontes autorizadas: Google Search Console e Bing Webmaster Tools como evidência de indexação/sitemap (somente leitura por padrão; reenvio de sitemap ou solicitação de indexação só como item aprovado), GitHub/Cloudflare somente leitura por alvo autorizado.
- Catálogo de verificações com IDs estáveis por categoria (crawl/indexação, sitemap, status/redirects, canonical/hreflang, metadados, estrutura, social/dados estruturados, imagens/arquivos, performance, painéis).
- Propostas P0/P1/P2 numeradas de forma estável com evidência, impacto, esforço, mudança exata, risco e rollback; aprovação item a item; pular encerra o item sem reembalagem. Item já decidido nunca é sobrescrito por nova devolução.
- Verificação em produção com request novo após deploy, distinguindo commit, deploy e estado público confirmado (apex e www, locales tocados).
- Contrato JSON versionado exportável: run_id, alvo, janela, referência de autorização; por verificação id estável, categoria, resultado pass/fail/not_tested/not_verified, evidência, fonte e data/hora; por proposta prioridade, número, evidência, impacto, mudança, risco, rollback, estado. Importação do mesmo contrato para devolução manual.
- Item não coletado nunca é pass; métrica indisponível é not_verified, nunca inventada.
- Reteste por item anexa ao histórico sem sobrescrever a evidência original.
- Rechecagem somente leitura agendável como registro (ex.: indexação após sitemap), sem alterações.
- Se o botão Executar não puder disparar o Muse fora do espaço, declarar na tela o fallback: registra a solicitação na fila e gera brief fechado para o Muse recolher e devolver evidências/propostas; não prometer execução instantânea.

Fora do MVP: recorrência automática de auditoria completa, escrita de conteúdo em massa, link building, qualquer técnica black-hat.

Começar vazio, sem alvos/clientes fictícios. Zero alert()/confirm()/prompt() nativos: confirmações inline. Visual sóbrio de engenharia, tema claro/escuro persistido, celular sem overflow horizontal.
```
