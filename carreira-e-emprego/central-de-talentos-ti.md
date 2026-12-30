# Central de Talentos TI

## O que é

Espaço pessoal e persistente para gerenciar o cadastro em **vagas** e **bancos de talentos** a partir dos seus CSVs (`empresas_ti_linhas.csv` e `empresas_ti_talentos.csv`), com fila priorizada por situação do link, Perfil Verificado como fonte única de verdade, rastreador de progresso e **Cadastro Assistido com IA** na aba do navegador via plugin do Muse no Chrome.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço persistente em português chamado "Central de Talentos TI", voltado para uso pessoal, para organizar, priorizar e executar meu cadastro em vagas abertas e bancos de talentos de empresas de tecnologia a partir da importação dos meus arquivos CSV ("empresas_ti_linhas.csv" e "empresas_ti_talentos.csv"). Deve funcionar bem no desktop e no celular.

Navegação e layout:
- 4 abas limpas no topo: Fila de Cadastros, Empresas & Links, Perfil & Materiais e Importar / Backup.
- Barra compacta de status exibindo: total de empresas únicas, quantas estão com banco de talentos ativo, cadastros concluídos (meta do dia), pendentes e status de conexão do plugin do Muse no Chrome.
- Desktop em layout amplo (lista filtrável à esquerda + painel de ação e detalhes à direita); celular fluido e empilhado, sem overflow horizontal e com alvos de toque mínimos de 44×44 px.

1. Importar / Backup (Suporte nativo aos meus CSVs):
- Importação com pré-visualização e deduplicação automática dos arquivos:
  - "empresas_ti_linhas.csv" (colunas: nome, setor, pais, email, pagina_vagas, areas, status, paginas_alternativas, tipo_registro, link, situacao_link, texto_cadastro, fonte_banco);
  - "empresas_ti_talentos.csv" (colunas: nome, setor, pais, email, pagina_vagas, areas, status, paginas_alternativas, banco_de_talentos, status_banco, texto_cadastro, fonte_banco, portal_vagas_encontrado, tipo_portal).
- Regra de consolidação: unificar registros pelo nome normalizado da empresa, mantendo separados e visíveis o link da página de vagas, o link do banco de talentos (quando existir), páginas alternativas e e-mail de contato (quando houver). Nunca apagar o status de cadastro já feito ao reimportar um CSV atualizado.
- Permitir adicionar/editar empresas manualmente e exportar/importar backup completo em JSON com validação de esquema (sem tokens, senhas ou dados sensíveis).

2. Fila de Cadastros (Foco em execução diária):
- Fila inteligente ordenada por prioridade prática:
  1) Prioridade Alta: "Banco de talentos" com situacao_link "Link acessível", "Cadastro na própria página" ou "Link publicado no portal";
  2) Prioridade Média: empresas com "Indícios de listagem de vagas" ou "Portal de busca ou acesso às vagas";
  3) Prioridade Baixa / Verificação manual: registros com situacao_link "Não confirmado" (ou com e-mail direto preenchido para contato manual).
- Fluxo de status por empresa/link: Na fila → Em andamento → Cadastrado (Banco de Talentos) / Aplicado em Vaga / Sem vaga no momento / Link quebrado (404) / Ignorar.
- Controle de ritmo: meta diária configurável (ex.: 5 ou 10 cadastros por dia) com contador de progresso e registro automático de data/hora do último cadastro e data opcional de retorno/follow-up (ex.: revisar em 60 ou 90 dias).
- Filtros combináveis: tipo_registro (Empresa / Banco de talentos), situacao_link / status_banco, pais (Brasil, EUA, etc.), setor, areas (developer, devops, devsecops, analista, seguranca...), tem e-mail direto, status do meu cadastro e busca textual.
- Botões rápidos em cada item: "Abrir link", "Auto Cadastrar com IA (Chrome)", "Marcar como Cadastrado", "Copiar e-mail/texto" e "Reportar link quebrado".

3. Empresas & Links (Visão completa da base):
- Tabela pesquisável e paginada (50 linhas por página para manter performance leve com 1.300+ empresas) exibindo: nome, país, setor, áreas, tipo de registro, situação do link, e-mail, status do cadastro e notas pessoais.
- Painel lateral de detalhes ao clicar em uma empresa: todos os links (página de vagas, banco de talentos, fonte_banco, páginas alternativas), texto_cadastro extraído, histórico de ações realizadas, campo livre de anotações e senha/login NUNCA salvos aqui (apenas um campo booleano opcional "Exige conta no portal").

4. Perfil & Materiais (Fonte Única de Verdade):
- Perfil verificado do candidato: nome profissional, e-mail atual, links profissionais (LinkedIn, GitHub, portfólio), localização/fuso horário, autorização de trabalho/visto, pretensão salarial/moeda opcional, disponibilidade, idiomas e resumo por trilha (ex.: Full Stack, DevOps/Cloud, Segurança, Analista).
- Upload ou cadastro de currículos base em PDF/texto separados por trilha (ex.: PT-BR e EN).
- Regra rígida anti-alucinação: nunca inventar experiência, tecnologia, certificação, métrica ou resposta desconhecida. Nunca solicitar, armazenar ou preencher automaticamente CPF/RG/passaporte, endereço residencial completo ou telefone antigo.

5. Cadastro Assistido com IA (Plugin do Muse no Chrome — Human-in-the-Loop):
- Botão "Auto Cadastrar com IA (Chrome)" disponível na Fila de Cadastros e nos detalhes da empresa.
- Execução na aba ativa do navegador do usuário:
  1. Abrir o link do banco de talentos (prioritário) ou da página de vagas no Chrome do usuário.
  2. Preencher automaticamente apenas campos com correspondência comprovada no Perfil Verificado: nome, e-mail, links (LinkedIn/GitHub/portfólio), upload do currículo selecionado e respostas padronizadas já cadastradas.
  3. Paradas obrigatórias de segurança: pausar imediatamente e avisar quando encontrar criação de conta/login/2FA, CAPTCHA/Cloudflare, perguntas legais/visto não cadastradas ou qualquer campo obrigatório ausente no Perfil Verificado.
  4. Trava do clique final ("Revisar antes de enviar" como padrão): exibir resumo do que foi preenchido + alertas de pendências e PAUSAR antes de clicar em "Enviar/Submit/Cadastrar", aguardando confirmação explícita do usuário.
  5. Fallback imediato: se o plugin não estiver conectado ou o portal bloquear automação, exibir botão de copiar dados em 1 clique por campo (nome, e-mail, LinkedIn, GitHub, resumo curto) para cadastro manual rápido.
- Pós-cadastro: ao confirmar que enviou, atualizar automaticamente o status da empresa para "Cadastrado (Banco de Talentos)" ou "Aplicado em Vaga", salvando data/hora, link usado e qual versão do currículo foi anexada.

Regras de ouro e travas de segurança:
- Começar completamente vazio de empresas fictícias (apenas pronto para receber o upload dos CSVs).
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões e restauração de backup.
- Atualizações futuras do espaço nunca devem apagar o progresso de cadastros nem os arquivos importados.

Visual:
- Visual limpo, minimalista e sóbrio com alternância de tema claro/escuro persistido (modo escuro como padrão: fundo #0b0f14, cartões #111827, bordas sutis #1f2937, texto #f3f4f6 e azul claro de destaque #60a5fa; badges semânticos discretos: verde para link acessível/cadastrado, âmbar para pendente/verificação, cinza para não confirmado).
- Tipografia sans-serif nítida e números tabulares (tabular-nums) em contadores, datas e paginação.
```
