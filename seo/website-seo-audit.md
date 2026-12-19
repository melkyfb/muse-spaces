# Website SEO Audit

Painel persistente e bilíngue (PT-BR/EN) para consultoria, freelancers e agências gerenciarem auditorias técnicas, on-page e de prontidão para AI Search de múltiplos sites/clientes: dashboard multi-cliente, rodadas/snapshots por data (Inicial, 30 e 90 dias), checklists ponderados, achados com matriz Impacto × Esforço e selo Dado verificado vs. Hipótese técnica, coleta de exports (Search Console, PageSpeed/Lighthouse, Screaming Frog), inspeção de URL somente leitura, triagem assistida por IA como rascunho para revisão humana e relatórios Executivo/Técnico white-label (A4/PDF, Markdown, CSV). Começa vazio, nunca inventa métricas nem promete posicionamento, e credenciais só vivem no cofre seguro — no espaço, apenas metadados.

## Como recriar com o Muse

```markdown
Crie um espaço chamado "Website SEO Audit", persistente e bilíngue (PT-BR / EN), voltado para consultoria, freelancers e agências gerenciarem auditorias técnicas, on-page e de prontidão para AI Search de múltiplos sites/clientes, com rodadas/snapshots por data e relatórios white-label.

Idioma bilíngue (interface, achados e relatórios):
- Alternador rápido "PT-BR | EN" sempre visível no cabeçalho, traduzindo menus, rótulos, checklists, status, mensagens e relatórios em tempo real.
- Cada achado, nota de escopo e texto narrativo de relatório possui conteúdo em PT-BR e EN, com edição lado a lado no desktop (PT-BR vs. EN), botão "Adaptar com IA (PT-BR ↔ EN)" (adaptação técnica natural, não apenas tradução literal) e controle automático de sincronização: editar um idioma sem atualizar ou confirmar o outro marca o item como "Dessincronizado".
- Campos estruturados (severidade, impacto × esforço, responsável, SLA, status, URLs/templates, métricas de Core Web Vitals e datas) são fonte única compartilhada entre os dois idiomas.
- Indicador clicável no cabeçalho exibindo a contagem de itens dessincronizados que filtra diretamente a lista de achados pendentes de revisão bilíngue.

Navegação, layout e painel multi-cliente:
- Barra lateral fixa no desktop (recolhível/empilhada no celular) com 5 módulos principais + área de Configurações da Agência (white-label, backup e preferências):
  1. Escopo & Perfil do Site
  2. Checklist Técnico & Performance
  3. On-Page, Conteúdo & Arquitetura
  4. Achados & Plano de Ação
  5. Triagem IA & Relatórios
- Painel inicial multi-cliente (Dashboard): cartões/tabela com todos os clientes e domínios, filtro por status da rodada (Rascunho, Em coleta, Em revisão, Entregue, Em reauditoria), progresso ponderado dos checklists (descontando itens N/A com justificativa), placar de achados por severidade, contagem de dessincronizados e atalho para criar novo cliente ou nova rodada/snapshot por data (ex.: Auditoria Inicial, Reauditoria 30 dias, Reauditoria 90 dias).
- Barra compacta de contexto da auditoria ativa: seletor de Cliente/Domínio, seletor de Rodada/Snapshot ativa (com indicador da data), alternador PT-BR | EN, filtro rápido "Dessincronizados" e alternador de tema claro/escuro persistido.

1. Escopo & Perfil do Site:
- Cadastro por cliente/domínio: nome do cliente, domínio principal e subdomínios/ambientes em escopo, tipo de site (Institucional, SaaS, Blog/Editorial, E-commerce, Local), idioma(s) e país(es)-alvo, CMS/stack tecnológica, metas orgânicas, observações e exclusões explícitas.
- Gestão de rodadas/snapshots por data: criar novas rodadas (ex.: Inicial, 30 dias, 90 dias) copiando estrutura de perfil/checklist quando desejado e preservando intactas as rodadas anteriores para comparação histórica.
- Controle de autorização e inspeção: responsável autorizador, data/referência de escopo e checkbox obrigatório de confirmação de autorização antes de disparar inspeção automática autenticada via navegador.
- Autenticação segura para inspeção (ex.: staging, Basic Auth ou painel CMS): quando necessário, encaminhar usuário e senha ESTRITAMENTE ao formulário seguro (secure form) ou gerenciador/cofre de senhas nativo do Muse. No formulário comum do perfil, guardar apenas metadados não sensíveis (ex.: rótulo da conta, URL de login/staging e indicação de que a credencial está protegida no cofre nativo).
- Configurações White-label da Agência (acessível em Configurações e aplicado nos relatórios): nome da agência, logo (upload), cor de destaque (hex) e rodapé de contato/links.

2. Checklist Técnico & Performance:
- Estrutura pronta para uso (sem dados de clientes fictícios), cobrindo:
  - Rastreamento e indexação: robots.txt, sitemap XML, códigos de status HTTP, cadeias de redirecionamento, canonicals, paginação, hreflang (quando aplicável) e indexabilidade/snippet.
  - Renderização e arquitetura técnica: renderização JavaScript (SSR/CSR/hidratação), conteúdo principal visível em texto, mobile-first, HTTPS/segurança básica, headers HTTP e higiene de parâmetros/URLs.
  - Performance e Core Web Vitals (separando explicitamente dados de campo CrUX vs. laboratório Lighthouse/PageSpeed): LCP (Bom ≤ 2,5 s | Precisa melhorar 2,5–4,0 s | Ruim > 4,0 s), INP (Bom ≤ 200 ms | 200–500 ms | > 500 ms — métrica que substituiu o FID em março de 2024) e CLS (Bom ≤ 0,1 | 0,1–0,25 | > 0,25), avaliados no percentil 75 em janela de 28 dias quando houver dados de campo.
  - Dados estruturados: presença, validade sintática/semântica em Schema.org e consistência com o conteúdo visível (consultando documentação oficial do Google Search Central antes de afirmar elegibilidade a recursos ricos).
  - Prontidão para AI Search (alinhado ao guia oficial do Google de maio de 2026): requisitos técnicos de elegibilidade para AI Overviews e AI Mode (indexada, permitida para snippet, conteúdo útil não genérico, rastreável e com boa experiência). Tratar llms.txt explicitamente como arquivo opcional/informativo para agentes externos — nunca como fator de ranking, requisito de elegibilidade ou substituto de robots.txt/sitemap no Google.
- Status por item: "Não verificado", "Aprovado", "Atenção", "Falha" ou "N/A" (exigindo justificativa obrigatória para N/A).
- Progresso ponderado descontando itens N/A e separando claramente itens "Não verificado" de "Aprovado" (nunca contar não verificado como aprovado).
- Filtros por categoria, status e busca textual; notas/evidências por item; e botão "Promover a achado" em qualquer item marcado como Atenção ou Falha.

3. On-Page, Conteúdo & Arquitetura:
- Checklist e notas dedicados (com mesma regra de status, justificativa N/A, filtros e botão "Promover a achado"):
  - Metadados e snippets: title tags (unicidade, clareza, alinhamento à intenção), meta descriptions e controle de snippet.
  - Hierarquia e semântica: estrutura de headings (H1–H6), legibilidade HTML e organização do conteúdo principal.
  - Links internos e arquitetura: profundidade de cliques, páginas órfãs, textos-âncora descritivos, navegação e breadcrumbs.
  - Qualidade e duplicação: conteúdo duplicado/raso, canibalização de intenções, alinhamento à intenção de busca e sinais de qualidade, experiência e autoridade (conteúdo original, autoria clara, fontes e transparência).
  - Mídia: atributo alt descritivo, dimensões explícitas (width/height para evitar CLS), formatos modernos, lazy loading adequado (sem atrasar o elemento LCP).
- Registro de URLs/templates prioritários da rodada (ex.: Home, Categoria, Produto/Serviço, Artigo, Landing Page) vinculáveis diretamente aos achados.

4. Achados & Plano de Ação:
- Placar visual no topo com contagem por severidade (Crítico, Alto, Médio, Baixo, Oportunidade) e matriz interativa Impacto × Esforço (Quick Wins: alto impacto / baixo esforço; Projetos Estratégicos: alto impacto / alto esforço; Preenchimento: baixo impacto / baixo esforço; Baixa Prioridade: baixo impacto / alto esforço).
- Campos completos por achado:
  - Identificador, título e categoria (Técnico, Performance/CWV, Dados Estruturados, AI Search, On-Page, Conteúdo, Arquitetura);
  - Severidade (Crítico, Alto, Médio, Baixo, Oportunidade), Impacto (Alto/Médio/Baixo), Esforço (Alto/Médio/Baixo) e quadrante calculado automaticamente;
  - Origem da evidência: selo explícito "Dado verificado" (importado/inspecionado/comprovado) ou "Hipótese técnica" (indício que requer validação adicional);
  - URL(s) ou template afetado, evidência técnica (trecho HTML/JSON-LD/header/métrica), recomendação prática e critério objetivo de validação;
  - Governança: responsável (Agência vs. Cliente/Dev), prazo/SLA, status do fluxo humano (Rascunho da IA → Validado → Enviado ao Cliente → Corrigido → Revalidado) e histórico de revalidação (data, rodada, resultado e observações);
  - Conteúdo bilíngue lado a lado (PT-BR vs. EN) para título, resumo executivo (impacto no negócio), descrição técnica, recomendação e critério de validação, com alerta "Dessincronizado", botão "Adaptar com IA (PT-BR ↔ EN)" e botão "Copiar achado" em 1 clique.
- Comparação lado a lado entre rodadas/snapshots do mesmo cliente: selecionar Rodada A vs. Rodada B e listar claramente achados Resolvidos, Persistentes e Novos (além de variação do progresso do checklist e métricas importadas quando disponíveis).
- Filtros combináveis por severidade, quadrante Impacto × Esforço, status, responsável, origem (Verificado vs. Hipótese), status de sincronização EN/PT, template/URL e busca textual.

5. Triagem IA & Relatórios:

A) Coleta e Ingestão de Dados (3 vias, mantendo tudo separado entre verificado e hipótese):
- Uploads/exports locais (parsing com pré-visualização, validação e detecção de duplicidades antes de aplicar):
  - Google Search Console (CSV/Excel/JSON): desempenho geral e relatórios de recursos de IA generativa (AI Overviews e AI Mode), reconhecendo cliques, CTR médio e impressões (disponíveis desde dezembro de 2026), além de colunas opcionais de grupos de consultas, parcela de impressões de IA e grupos de propriedades quando presentes no arquivo. Exibir aviso visível de que exports diretos da interface do GSC têm limite padrão de 1.000 linhas representativas (enquanto os totais exibidos incluem dados omitidos).
  - PageSpeed Insights / Lighthouse (JSON): extrair LCP, INP, CLS, FCP, TTFB, oportunidades e diagnósticos, identificando claramente quando são dados de campo (CrUX) vs. laboratório.
  - Screaming Frog (CSV): códigos HTTP, canonicals, diretivas meta robots, titles, meta descriptions, H1/H2, profundidade, links internos, imagens sem alt/dimensões e dados estruturados.
- Inspeção automática de URL via navegador do Muse (modo estritamente somente leitura):
  - Permitir informar uma URL individual (incluindo staging ou páginas protegidas por login/Basic Auth).
  - Exigir confirmação inline de autorização/escopo antes de executar.
  - Quando a página exigir autenticação, usar exclusivamente usuário/senha via formulário seguro (secure form) ou gerenciador/cofre de senhas nativo do Muse — nunca alterar configurações, publicar ou enviar formulários de edição no site do cliente.
  - Coletar title, meta description, meta robots, canonical, headings, status/headers disponíveis, JSON-LD, robots.txt, sitemap XML e llms.txt (se existir).
  - Fallback automático transparente: se houver 2FA, CAPTCHA, SSO, bloqueio anti-bot, renderização JS incompleta ou indisponibilidade do cofre de senhas naquele fluxo, interromper com aviso claro e oferecer abertura manual ou upload/colagem direta do HTML/export.
- Colagem/upload manual de artefatos técnicos (HTML, robots.txt, sitemap XML, llms.txt, schema JSON-LD, headers HTTP).

B) Triagem Assistida por IA e Fontes Oficiais:
- Atuação em 3 frentes, sempre gerando RASCUNHOS para revisão humana (nunca publicar achado direto como Validado/Confirmado):
  1. Triagem técnica assistida dos artefatos/exports importados ou inspecionados (gerando rascunhos de achados já classificados por severidade, impacto × esforço e marcados como Dado verificado vs. Hipótese técnica conforme a evidência);
  2. Adaptação técnica bilíngue PT-BR ↔ EN entre os campos de cada achado;
  3. Camada executiva para clientes: explicar impacto no negócio de forma clara, direta e honesta — nunca prometer "1º lugar no Google", volume de tráfego ou autoridade sem dados importados reais.
- Pesquisa web em fontes oficiais: consultar Google Search Central, Schema.org e MDN para validar diretivas, regras atuais de indexação, dados estruturados e recursos de IA. Exibir sempre link clicável e data/hora da consulta; se indisponível ou não confirmado, aplicar selo explícito "Não verificado".
- Histórico pesquisável de triagens vinculado ao cliente/rodada, com conversão direta de rascunho em achado e exclusão com confirmação inline.

C) Relatórios (2 perfis, geração em etapas e exportação):
- Escolher perfil:
  - Relatório Executivo: visão de negócio, evolução entre rodadas (quando houver snapshot anterior), resumo de dados verificados, Quick Wins prioritários e próximos passos — sem jargão excessivo.
  - Relatório Técnico: metodologia e escopo, dados de campo vs. lab (Core Web Vitals), achados ordenados por severidade e impacto × esforço, URLs/templates afetados, evidências (trechos HTML/JSON-LD/headers), responsável, SLA e critérios objetivos de validação.
- Escolher idioma do relatório: PT-BR, EN ou Bilíngue (PT-BR + EN).
- Separação obrigatória em todo relatório entre "Dados verificados" e "Hipóteses técnicas", além de exibição das fontes oficiais consultadas com link e data/hora (ou "Não verificado").
- Aplicação automática do White-label da agência (nome, logo, cor de destaque e rodapé de contato).
- Geração em etapas salvas no servidor (evitando timeout), com barra de progresso, retry automático em falha e retomada do ponto onde parou (capa/contexto → resumo executivo/evolução → dados/checklists → achados detalhados → plano de ação/SLA → revisão de consistência bilíngue).
- Exportações:
  - Folha A4 limpa para impressão/PDF via Ctrl+P (sempre fundo branco corporativo, texto escuro, sem interface/menus do Muse, capa, sumário e quebras de página limpas);
  - Markdown (.md);
  - CSV de achados (colunas compatíveis com importação em Jira, Trello, ClickUp, Asana e Notion);
  - Copiar em 1 clique (resumo executivo ou achado individual).

Persistência no servidor e backup:
- Persistir integralmente múltiplos clientes/domínios, perfis e metas, rodadas/snapshots por data, progresso e justificativas N/A dos checklists (técnico e on-page), URLs/templates prioritários, achados (com campos PT-BR/EN, status de sincronização, responsável, SLA e histórico de revalidação), artefatos/exports importados (sem segredos), etapas e versões de relatórios, histórico da Triagem IA, configurações white-label e preferências de idioma/tema.
- Backup completo em JSON exportável e importável com validação de esquema antes de aplicar, excluindo explicitamente qualquer credencial ou dado de autenticação.
- Atualizações futuras do espaço não devem apagar clientes, rodadas ou achados existentes.

Regras de ouro e travas de segurança:
- Começar completamente vazio de clientes, domínios, métricas e achados fictícios — apenas com a estrutura dos checklists, categorias e textos-base de escopo/metodologia.
- Nunca inventar métricas de tráfego, posições, volume de busca, backlinks, pontuações CWV ou dados de clientes. Sem importação/inspeção real, deixar claro como "Não informado" ou "Hipótese técnica".
- Nunca prometer posicionamento garantido no Google ou em respostas de IA.
- Proteção estrita de credenciais: usuário, senha, cookies de sessão ou tokens reais NUNCA devem ser gravados, exibidos ou exportados em texto puro no banco do Espaço, logs, achados, capturas, contexto enviado à IA ou backups JSON. Usar exclusivamente o formulário seguro / cofre de senhas nativo do Muse.
- Inspeção autenticada somente leitura e condicionada à confirmação inline de autorização no escopo.
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões, substituições e restauração de backup.

Direção visual e acessibilidade:
- Consultoria técnica editorial com modo claro e escuro alternáveis (persistidos):
  - Claro (padrão inicial confortável para leitura/revisão): fundo #f8fafc, cartões #ffffff, bordas #e2e8f0, texto principal #0f172a, texto secundário #475569.
  - Escuro: fundo #0b0f14, cartões #111827, bordas #1f2937, texto principal #f3f4f6, texto secundário #94a3b8.
  - Acento sóbrio em azul/índigo (#1d4ed8 / #3730a3 no claro; #60a5fa / #818cf8 no escuro), com cores semânticas de bom contraste para severidades (Crítico, Alto, Médio, Baixo, Oportunidade), status e selo "Dessincronizado".
  - Folha de impressão/PDF A4 sempre em fundo branco corporativo, aplicando apenas a cor de destaque e logo do white-label.
- Tipografia: sans-serif nítida para interface e prosa + fonte monoespaçada (JetBrains Mono) com tabular-nums para URLs, códigos HTTP, trechos HTML/JSON-LD, métricas de Core Web Vitals, contagens e datas.
- Ícones SVG limpos e consistentes (não usar emojis como ícones de interface).
- Responsividade e acessibilidade: desktop com barra lateral fixa e edição lado a lado onde agrega produtividade; celular fluido/empilhado sem overflow horizontal, alvos de toque mínimos de 44×44 px e contraste mínimo de 4,5:1 em todo texto.
```
