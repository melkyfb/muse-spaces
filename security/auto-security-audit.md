# Auto Security Audit

Fila e registro de execuções de auditoria defensiva autorizada de segurança web: alvos com autorização/Regras de Engajamento obrigatórias, coleta somente leitura executada pelo Muse com brief fechado, propostas P0/P1/P2 com aprovação item a item, reteste por item e contrato JSON versionado para importar no espaço de registro oficial (Web App Security Audit). Mudança em produção nunca é automática.

## Como recriar com o Muse

```markdown
Crie um espaço chamado "Auto Security Audit", persistente e em português brasileiro, separado, apenas como fila e registro de execuções de auditoria defensiva autorizada de segurança web. Quem executa a coleta é o Muse seguindo uma skill de auditoria de produção (inventário somente leitura, itens P0/P1/P2 numerados estáveis, aprovação item a item, rollback, verificação em produção). Um espaço irmão de registro oficial (checklist OWASP/ASVS, achados, relatório) continua sendo a fonte da verdade; este espaço só orquestra e exporta JSON para ele.

MVP:
- Alvos: domínio, URLs, ambiente (produção autorizada/staging/homologação), janela, TLP 2.0, ASVS alvo (L1/L2/L3), exclusões explícitas e fontes somente leitura autorizadas (superfície pública; Cloudflare/GitHub somente leitura por alvo).
- Autorização/Regras de Engajamento obrigatórias para liberar execução: responsável autorizador, data, referência de contrato/NDA/ticket e confirmação explícita. Sem isso, botão de executar bloqueado.
- Credenciais nunca em campos comuns: só rótulo da conta e referência ao cofre seguro.
- Fila de execuções com estados: solicitada → coletando → aguardando aprovação → aplicando item aprovado → verificando em produção → concluída/falhou. Histórico por execução com diff antes/depois.
- Trava anti-duplicata por alvo (obrigatória): o servidor recusa criar/disparar nova execução para alvo que já tenha execução ativa (solicitada, coletando, aguardando aprovação, aplicando ou verificando), retornando erro claro com o ID da execução ativa, sem criar duplicata nem disparar o Muse. Na UI, o botão Executar do alvo fica desabilitado com o motivo enquanto houver execução ativa dele. Execução duplicada pode ser excluída na fila (com confirmação inline), liberando a trava.
- Coleta somente leitura: superfície pública (DNS, TLS, headers, CSP, cookies, redirects apex/www, robots.txt, security.txt, sitemap, 404 real) e Cloudflare/GitHub somente leitura por alvo autorizado. Nada de exploração, payload, brute force ou bypass.
- Mudança em produção nunca automática: propostas P0/P1/P2 numeradas de forma estável com evidência, impacto, mudança exata, risco, rollback e aprovação item a item; pular encerra o item sem reembalagem.
- Contrato JSON versionado exportável/importável para o espaço de registro oficial: run_id, alvo, janela, referência de autorização, TLP; por verificação id estável, categoria OWASP Top 10:2025/ASVS, resultado pass/fail/not_tested/not_verified, evidência sanitizada, fonte e data/hora; por proposta prioridade, número, evidência, impacto, mudança, risco, rollback e estado. Item não coletado nunca é pass.
- Reteste por item anexa ao histórico sem sobrescrever a evidência original.
- Se o botão Executar não puder disparar o Muse fora do espaço, declarar na tela o fallback: registra a solicitação na fila e gera brief fechado para o Muse recolher e devolver evidências/propostas; não prometer execução instantânea.
- Fora do MVP: SAST/secrets de repositório, recorrência agendada, outros painéis como alvo de mudança.
- Começar vazio, sem alvos/clientes fictícios. Zero alert()/confirm()/prompt() nativos. Visual sóbrio de engenharia de segurança, tema claro/escuro persistido, celular sem overflow horizontal.
```
