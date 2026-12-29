# Painel de Tráfego & Buscas

## O que é

Painel pessoal e persistente, em português (PT-BR), para gerenciar e analisar acessos, buscas, engajamento, cliques e conversões de múltiplos sites e e-commerces, com rigor analítico: estatísticas calculadas no código a partir dos dados reais importados, interpretação da IA separada visualmente dos números, e nunca métrica, demografia ou receita inventada. Começa vazio de métricas, apenas com domínios de exemplo pré-cadastrados como escopos vazios prontos para receber dados reais — troque pelos seus domínios.

Categoria: seo

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço persistente em português (PT-BR) chamado "Painel de Tráfego & Buscas", aberto para gerenciar e analisar acessos, buscas, engajamento, cliques e conversões de múltiplos sites e e-commerces — já trazendo "minha-loja.com.br" (tipo: E-commerce) e "meu-site.com" (tipo: Site/Serviços) pré-cadastrados como escopos vazios prontos para receber dados reais (troque pelos seus domínios reais). Deve funcionar bem no desktop e no celular.

Navegação e layout:
- 6 abas limpas no topo:
  1. Visão Geral
  2. Buscas & SEO
  3. Acessos & Engajamento
  4. Conversões & Cliques
  5. Ciência de Dados
  6. Importação & Relatórios
- Barra compacta de contexto logo abaixo das abas: seletor de domínio ativo ("Todos", "minha-loja.com.br", "meu-site.com" ou novos domínios cadastrados), seletor de período (7d, 30d, 90d ou personalizado, sempre com comparação ao período anterior equivalente), data/hora da última coleta/importação e alternador de tema claro/escuro persistido.
- Desktop em layout amplo com gráficos e tabelas lado a lado onde agrega leitura; celular fluido e empilhado, sem overflow horizontal e com alvos de toque mínimos de 44×44 px.

1. Visão Geral (Multi-Site):
- Placar consolidado ou por domínio selecionado, exibindo variação percentual vs. período anterior para: Acessos/Sessões, Usuários, Cliques, Impressões, Taxa de Engajamento e Conversões/CTAs.
- Série temporal comparativa (período atual vs. período anterior) com seletor de métrica (acessos, cliques, impressões ou conversões).
- Gestão de domínios: cadastrar, editar ou remover sites/e-commerces informando domínio, nome amigável, tipo ("E-commerce" ou "Site/Serviços"), URLs/painéis vinculados e metas principais.

2. Buscas & SEO (Cliques & Impressões):
- Consultas que mais geram tráfego, páginas mais clicadas, impressões, cliques, CTR médio e posição média.
- Separação entre desempenho orgânico tradicional e recursos de IA generativa (AI Overviews / AI Mode) quando essas colunas/métricas estiverem presentes nos arquivos importados do Google Search Console.
- Identificação automática de oportunidades reais (ex.: termos e páginas com alto volume de impressões e baixo CTR para o domínio selecionado).
- Filtros por consulta, URL/página, dispositivo e busca textual, com ordenação nas tabelas.

3. Acessos & Engajamento:
- Sessões, usuários novos vs. recorrentes, tempo médio de engajamento, taxa de engajamento/rejeição e páginas por sessão.
- Distribuição por canais de origem (orgânico, direto, social, pago, referência) e por dispositivos (mobile vs. desktop vs. tablet).
- Mapa de calor / distribuição por dia da semana e faixa horária (quando o export/coleta fornecer granularidade de data/hora).

4. Conversões & Cliques (Adaptativo: E-commerce vs. Site):
- Exibir o funil e as métricas adaptadas ao tipo do domínio selecionado:
  - Para domínios do tipo E-commerce (ex.: minha-loja.com.br): Visualizações de produto → Adições ao carrinho → Checkouts iniciados → Compras concluídas, receita e taxa de conversão.
  - Para domínios do tipo Site/Serviços (ex.: meu-site.com): Sessões → Cliques em WhatsApp/Contato/CTAs → Formulários enviados / Leads / Downloads.
- Comparativo de conversão por canal de origem e dispositivo.

5. Ciência de Dados & População de Acesso:
- Regra estrita de rigor analítico: calcular todas as estatísticas, segmentações e anomalias no código a partir dos dados reais importados/coletados — separar visualmente "Dado calculado" de "Interpretação da IA". Nunca inventar demografia, renda, idade ou métricas ausentes no arquivo.
- Estatísticas automáticas do período: média, mediana, desvio padrão e detecção de picos/quedas fora do padrão (anomalias).
- Perfil da população de acesso (com base estrita no que existir nos dados): distribuição geográfica (país/estado/cidade), dispositivos/SO/navegadores, horários e dias de pico e proporção novos vs. recorrentes.
- Comparador de coortes/períodos: selecionar Período A vs. Período B (ou dois segmentos, ex.: mobile vs. desktop) e comparar variações reais.
- Área "Hipóteses & Ações": permitir transformar qualquer insight da IA ou anomalia detectada em uma hipótese/tarefa rastreável (com status: Aberta, Em teste, Validada, Descartada; domínio; responsável; e notas de resultado).

6. Importação, Coleta & Relatórios:

A) Coleta híbrida (Upload local + Acesso direto via navegador):
- Upload de arquivos JSON e CSV (exports de Google Search Console, GA4, Cloudflare Analytics, GitHub Pages, hospedagem compartilhada e planilhas próprias de vendas/acessos):
  - Pré-visualização antes de salvar, mapeamento assistido de colunas e detecção automática de duplicidades e períodos sobrepostos (permitindo mesclar sem duplicar ou substituir o período).
- Acesso direto via navegador autenticado do usuário — o Chrome/Edge dele, já logado nos painéis — (modo estritamente somente leitura) aos painéis: GA4, Cloudflare, GitHub Pages, painel da hospedagem/HostGator, WordPress e Google Search Console. Nunca em navegador interno/nuvem sem sessão e sem fallback silencioso para essa rota; se a sessão no Chrome/Edge do usuário não estiver acessível, registrar a fonte como não lida, com o motivo, e entregar o restante. Fechar a aba ao terminar.
  - Exigir confirmação inline de autorização antes de iniciar qualquer coleta autenticada.
  - Autenticação segura: encaminhar usuário/senha ESTRITAMENTE ao formulário seguro (secure form) ou cofre de senhas nativo do Muse. Nunca gravar, exibir ou exportar credenciais, cookies ou tokens em texto puro no banco do Espaço, logs, contexto enviado à IA ou backups JSON.
  - Se houver 2FA, CAPTCHA, SSO ou bloqueio anti-bot, interromper aquela fonte com aviso claro e oferecer upload direto do export JSON/CSV — sem cair para navegador interno/nuvem.
  - Atualização agendada opcional (quando o usuário pedir): coleta somente leitura em horas redondas mais uma coleta diária deslocada (ex.: 09:20) para não colidir com a horária; trava anti-duplicidade — se uma coleta anterior ainda estiver rodando, pular a ocorrência e registrar; importar deduplicando; reportar só mudança relevante ou falha. Métrica derivada se valida contra a fonte antes de virar fato (agregação errada não é anomalia).

B) Atuação da IA (tom analítico, técnico e direto — em 2 frentes):
- Frente 1 (Insights automáticos): a partir dos dados reais agregados do domínio/período, apontar anomalias, diferenças entre mobile vs. desktop, janelas de maior conversão e oportunidades de palavras-chave com alta impressão e baixo CTR — sempre com selo "Interpretação da IA" separado dos números calculados.
- Frente 2 (Relatório executivo e técnico em etapas salvas): geração passo a passo salva no servidor (evitando timeout), com barra de progresso, retry automático em falha e retomada do ponto onde parou (resumo do período → buscas & SEO → engajamento & conversões → ciência de dados/população → anomalias & oportunidades → plano de hipóteses e ações).

C) Exportação e backup:
- PDF limpo A4 (compatível com Ctrl+P, sempre em fundo branco corporativo, texto escuro, sem abas ou interface do Muse, com quebras de página limpas).
- Markdown (.md) e CSV dos dados consolidados.
- Backup completo em JSON exportável e importável com validação de esquema antes de aplicar, excluindo explicitamente qualquer credencial ou dado de autenticação.

Persistência no servidor:
- Salvar integralmente: múltiplos domínios cadastrados (tipo, metas e URLs vinculadas), histórico de arquivos/exports importados e coletas, métricas consolidadas por período, insights e relatórios gerados em etapas, hipóteses & ações, histórico de conversas/análises e preferências visuais (tema, domínio e período padrão).
- Atualizações futuras do espaço nunca devem apagar domínios, dados importados ou relatórios existentes.

Regras de ouro e travas de segurança:
- Começar completamente vazio de métricas, acessos, cliques ou conversões fictícias — manter apenas "minha-loja.com.br" e "meu-site.com" pré-cadastrados como escopos vazios prontos para receber seus primeiros arquivos ou coletas (troque pelos seus domínios reais).
- Nunca inventar acessos, cliques, receita, demografia, posições ou métricas. Quando não houver dado importado para uma seção, exibir estado vazio claro com atalho para importar/coletar.
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões, substituições, coletas autenticadas e restauração de backup.

Identidade visual e acessibilidade:
- Tema claro e escuro alternáveis e persistidos, com estética sóbria de painel analítico/fintech:
  - Escuro (padrão inicial): fundo #0b0f14, cartões #111827, bordas sutis #1f2937, texto principal #f3f4f6, texto secundário #94a3b8.
  - Claro: fundo #f8fafc, cartões #ffffff, bordas #e2e8f0, texto principal #0f172a, texto secundário #475569.
  - Destaque sóbrio em azul/índigo (#2563eb / #4f46e5 no claro; #60a5fa / #818cf8 no escuro), com cores semânticas discretas para variações positivas/negativas e anomalias.
- Tipografia sans-serif nítida para interface e prosa + números tabulares (tabular-nums) em português (pt-BR) em KPIs, tabelas, percentuais e datas.
- Folha A4 para impressão/PDF sempre em fundo branco corporativo, independentemente do tema ativo na tela.
```

Depois de criado, troque os domínios de exemplo pelos seus, importe o primeiro export (Search Console, GA4 ou Cloudflare) em Importação & Relatórios, confira o mapeamento de colunas na pré-visualização e exporte um backup JSON local. Teste o espaço e peça ajustes no chat até ficar do seu jeito.
