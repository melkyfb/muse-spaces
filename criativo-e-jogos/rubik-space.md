# Rubik Space

## O que é

Espaço pessoal de speedcubing: cronometrar resoluções de cubo mágico com scrambles e regras WCA, importar históricos do csTimer sem duplicar, acompanhar a evolução em gráficos e estatísticas (PB, Mo3, Ao5, Ao12, Ao100) e estudar métodos com checklist de algoritmos e tira-dúvidas com IA. Foco principal no 3x3x3, com suporte a 2x2x2, 4x4x4, 5x5x5, Pyraminx, Megaminx, Skewb e Square-1. Começa vazio de solves: nenhum tempo fictício, só a estrutura de sessões/variantes e a base de tutoriais.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Rubik Space", persistente e em português, voltado para uso pessoal para cronometrar resoluções, importar históricos do csTimer, acompanhar a evolução em gráficos e estudar métodos de cubo mágico — com foco principal no 3x3x3 e suporte a variantes (2x2x2, 4x4x4, 5x5x5, Pyraminx, Megaminx, Skewb e Square-1).

Navegação e layout:
- 5 abas limpas no topo: Timer, Resultados & Histórico, Gráficos & Estatísticas, Tutoriais & Dicas e Importar / Backup.
- Desktop fluido com painéis lado a lado onde agrega leitura (ex.: cronômetro + estatísticas rápidas da sessão); celular empilhado sem overflow horizontal e com alvos confortáveis de toque (mínimo 44x44 px).

1. Timer (Cronômetro & Sessões WCA):
- Seletor rápido de sessão e modalidade (padrão: 3x3x3), com criação/renomeação/exclusão de múltiplas sessões e gerador de embaralhamentos (scrambles) seguindo a notação oficial WCA para cada variante, além de botão para gerar novo scramble ou copiar o scramble atual.
- Controles de acionamento: barra de espaço no desktop e toque em área ampla no celular, com tempo de segurar configurável (0s, 0,3s ou 0,5s estilo csTimer) e feedback visual claro (vermelho = segurando / não pronto; verde = pronto para soltar).
- Inspeção WCA de 15 segundos opcional (configurável nas preferências): contagem regressiva com avisos visuais/sonoros opcionais em 8s e 12s, penalidade automática de +2 ao passar de 15s e DNF ao passar de 17s.
- Modo Foco opcional: ao iniciar a contagem, oculta menus, barras e estatísticas laterais, destacando apenas o tempo grande centralizado sem distrações.
- Atalhos rápidos de teclado e botões acessíveis após cada solve: aplicar/remover +2, marcar/desmarcar DNF, gerar novo scramble, adicionar comentário/nota rápida e excluir o último tempo (com confirmação inline).
- Painel compacto de resumo da sessão ativa ao lado do timer: último tempo, PB (melhor single), Mo3, Ao5, Ao12 e Ao100 atuais.

2. Resultados & Histórico:
- Tabela paginada (ex.: 20/50/100 solves por página) com todos os tempos da sessão ou de todas as sessões, exibindo: número, data/hora, tempo final (sinalizando +2 em âmbar ou DNF em vermelho escuro), Ao5/Ao12 no ponto, scramble, variante e comentário.
- Busca por texto (scramble ou comentário), filtros combináveis por sessão, modalidade/variante, período e penalidade (+2 / DNF / OK).
- Edição inline ou em drawer lateral de qualquer solve: alternar OK / +2 / DNF, editar comentário, mover para outra sessão ou excluir com confirmação inline.

3. Gráficos & Estatísticas (Análise & Coach IA):
- Cálculo automático seguindo as regras WCA (descartando o melhor e o pior tempo na janela):
  - Melhor single (PB), pior tempo, média global (Mean), Mean of 3 (Mo3), Ao5, Ao12 e Ao100 (atuais e melhores da sessão);
  - Desvio padrão (indicador de consistência) e percentual de +2 e DNF.
- Gráficos interativos e responsivos:
  - Evolução temporal (tempos brutos + curvas sobrepostas de Ao5, Ao12 e Ao100);
  - Histograma de distribuição de tempos (ex.: faixas de 2s ou 5s configuráveis);
  - Gráfico comparativo entre sessões ou modalidades.
- Coach IA (didático, direto e prático): botão para analisar os dados reais da sessão selecionada (identificando gargalos de consistência, impacto de +2/DNF, variação entre sessões e sugerindo foco de treino objetivo com base nos números reais — nunca inventar tempos ou métricas). A resposta do Coach IA é renderizada como Markdown formatado (títulos, listas, negrito, tabelas e código quando vierem), nunca exibindo a sintaxe crua (##, *, etc.) como texto.

4. Tutoriais & Dicas:
- Base pronta e revisável dentro do espaço, organizada por nível:
  - Básico (Método de Camadas para 3x3x3 e notação de movimentos U, D, L, R, F, B, prime e duplo);
  - Intermediário (transição para CFOP / 2-Look OLL e 2-Look PLL);
  - Avançado (F2L intuitivo/algorítmico, OLL e PLL completos, além de dicas de lookahead e fingertricks).
- Checklist de progresso por algoritmo/etapa (marcar como "Não iniciado", "Estudando" ou "Memorizado"), com busca e filtro por categoria/status e campo de nota pessoal por algoritmo (ex.: seu fingertrick preferido).
- Tira-dúvidas com IA integrado à aba: responder dúvidas sobre notação, transições, algoritmos, fingertricks e planos de prática em tom didático, direto e prático. Salvar histórico de perguntas e respostas. As respostas do tira-dúvidas também são renderizadas como Markdown formatado, sem exibir a sintaxe crua.

5. Importar / Backup (csTimer & Segurança de Dados):
- Importação direta de arquivos JSON/TXT (backup completo do csTimer) e CSV:
  - Detectar automaticamente as sessões e modalidades contidas no arquivo;
  - Preservar tempos brutos, penalidades (+2 e DNF), scrambles originais, datas e comentários;
  - Pré-visualização antes de confirmar a importação, indicando quantos solves novos serão adicionados e quantos já existem;
  - Mesclagem inteligente sem duplicar (identificação por combinação de timestamp/tempo/scramble).
- Exportação e backup completo:
  - Exportar backup completo em JSON (com validação de esquema ao reimportar);
  - Exportar sessão ou histórico em CSV e em formato JSON compatível com o csTimer;
  - Exportar resumo de evolução em PDF limpo A4 (fundo branco, texto escuro, sem interface do Muse; compatível com Ctrl+P, trazendo PBs, médias, gráficos principais e resumo da sessão).

Persistência no servidor:
- Salvar integralmente todas as sessões, solves (tempo, scramble, penalidade +2/DNF, data, comentário e variante), preferências do cronômetro (inspeção WCA, tempo de segurar barra de espaço, modo foco, alertas), progresso/notas nos tutoriais e algoritmos, histórico de conversas com o Coach IA e preferência de tema claro/escuro.
- Atualizações futuras do espaço nunca devem apagar solves ou sessões reais existentes.

Regras de ouro e travas de segurança:
- Começar completamente vazio de solves e tempos fictícios (manter apenas a estrutura inicial de sessões/variantes e a base de tutoriais pronta para uso).
- Nunca inventar algoritmos não verificados nos tutoriais nem métricas/tempos inexistentes na análise do Coach IA.
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões, mesclagens e restauração de backup.

Visual:
- Tema claro/escuro persistido, com estética sóbria de ferramenta técnica moderna (estilo csTimer refinado):
  - Escuro (padrão inicial): fundo #0b0f14, cartões #111827, bordas sutis #1f2937, texto #f3f4f6.
  - Claro: fundo #f8fafc, cartões #ffffff, bordas #e2e8f0, texto #0f172a.
  - Destaque discreto em azul/índigo (#2563eb / #4f46e5 no claro; #60a5fa / #818cf8 no escuro).
  - Fonte monoespaçada JetBrains Mono com tabular-nums no cronômetro, scrambles e tabelas de tempos para que os dígitos nunca "pulem" durante a contagem.
  - Cores semânticas claras e de bom contraste: vermelho (segurando / não pronto), verde (pronto para soltar), âmbar (+2) e vermelho escuro (DNF).
  - Exportação em PDF A4 sempre em fundo branco, independentemente do tema ativo na tela.
```

Depois de criado, importe um backup real do csTimer e confira a pré-visualização antes de confirmar: os números de solves novos e já existentes têm de bater com o que você espera, e importar o mesmo arquivo duas vezes não pode duplicar nada. Cronometre uma sessão curta com inspeção ligada e confira +2/DNF automáticos e o Ao5 descartando melhor e pior. Os pontos que mais importam na prática: nenhum tempo fictício de exemplo, Coach IA só falando dos seus números reais e backup exportável que reimporta sem perda.
