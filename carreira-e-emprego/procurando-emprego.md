# Procurando Emprego

## O que é

Painel pessoal e persistente, em português, para organizar e acelerar a busca por emprego remoto, com veracidade estrita, automação segura e revisão humana antes de qualquer candidatura: radar de vagas de feeds públicos e do e-mail, classificação por trilha de carreira com compatibilidade transparente, currículos por trilha ancorados num perfil verificado, rastreador de candidaturas, gerador de currículo/carta por vaga com análise ATS e simulador de entrevistas embutido. Começa vazio, sem vagas, empresas, candidaturas ou experiências fictícias. Inclui Auto Aplicar assistido pelo plugin de navegador do Muse: preenche o formulário final só com fatos comprovados do perfil verificado, pausa nas paradas de segurança e nunca clica no envio final sem confirmação explícita do usuário. A execução roda em segundo plano com heartbeat persistido e watchdog: se o navegador não abrir ou o sinal de vida vencer, a execução é marcada como sem resposta, com retry seguro ou fallback manual, nunca presa em "em andamento" silencioso.

Categoria: carreira-e-emprego

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço persistente em português chamado "Procurando Emprego": um painel pessoal para organizar e acelerar minha busca por emprego remoto, com foco em veracidade estrita, automação segura, revisão humana antes de qualquer candidatura e Auto Aplicar assistido com trava no clique final (seção 6). Deve funcionar bem no desktop e no celular.

Navegação e layout:
- 5 abas limpas no topo: Radar de Vagas, Candidaturas, Gerador por Vaga, Perfil & Currículos e Entrevistas.
- Desktop em layout amplo com listas e painéis laterais onde agrega leitura (ex.: lista de vagas à esquerda + detalhes e ações à direita); celular fluido e empilhado, sem overflow horizontal e com alvos de toque confortáveis (mínimo 44x44 px).
- Barra compacta de status exibindo: última atualização dos feeds, última leitura do Gmail, contagem de vagas abertas/recentes e botão de sincronização manual.

1. Perfil & Currículos (Fonte Única de Verdade):
- Perfil verificado do candidato: experiências reais, projetos, tecnologias comprovadas, formação, idiomas e certificações com status exato (Concluída, Em andamento ou Interrompida). Permitir importar ou colar minhas referências base (PDF, DOCX, TXT, MD ou texto colado) e editar cada item manualmente.
- Regra rígida anti-alucinação: nunca inventar experiência, tecnologia, certificação, métrica, resultado ou empresa. Todo currículo, carta ou análise gerado pela IA deve usar exclusivamente fatos comprováveis registrados neste perfil; se faltar algum dado ou métrica, sinalizar explicitamente (ex.: "[inserir métrica real]") em vez de fabricar.
- Privacidade e dados sensíveis: nunca solicitar, armazenar ou exibir documentos pessoais (CPF, RG, passaporte), endereço residencial completo ou telefone antigo no espaço. Manter apenas contatos profissionais atuais definidos pelo usuário.
- Currículos base separados por trilha de carreira (ex.: Full Stack, Analista de Sistemas, DevOps/Cloud, Segurança, DevSecOps — permitindo criar/editar/remover trilhas), cada um com sua senioridade real declarada naquela trilha (ex.: Júnior, Pleno, Sênior, Especialista).
- Modelo visual de currículo (tabular europeu sóbrio): cabeçalho azul-marinho escuro com nome e contatos em branco; coluna lateral esquerda em cinza-azulado claro com habilidades, certificações (com status exato), educação e idiomas; coluna principal à direita com resumo profissional e experiência.
- Exportação de qualquer currículo em PDF limpo A4 (compatível com Ctrl+P, sem interface/abas do Muse, fundo branco/layout exato do modelo com cores preservadas na impressão) e cópia em texto/Markdown.

2. Radar de Vagas (Coleta, Classificação e Higiene de Links):
- Coleta automática 2x ao dia em feeds públicos de vagas remotas: Jobicy, Remotive, Remote OK, We Work Remotely, Working Nomads e Himalayas. Exibir data/hora da última coleta por fonte e fallback/aviso claro se alguma fonte estiver indisponível ou bloquear acesso (nunca apagar vagas já coletadas por falha temporária).
- Leitura somente-leitura do Gmail (últimos 30 dias): buscar apenas vagas enviadas por e-mail (recrutadores, indicações ou newsletters úteis), com lista editável de filtros/remetentes bloqueados para nunca importar alertas automáticos de agregadores indesejados. Nunca enviar, apagar ou alterar e-mails.
- Adição manual por URL: campo para colar o link de qualquer vaga; tentar extrair título, empresa, descrição, senioridade, local/fuso e link final de candidatura (com fallback imediato para colagem manual de texto caso o site bloqueie scraping ou exija login).
- Deduplicação: identificar e mesclar vagas duplicadas entre fontes usando URL final canônica ou combinação normalizada de empresa + título.
- Classificação por trilha: atribuir cada vaga à trilha mais aderente, dando peso muito maior ao título da vaga do que à descrição (para evitar que uma vaga de "Frontend" que apenas menciona Docker no rodapé caia em "DevOps/Cloud").
- Cálculo transparente de compatibilidade (%): cruzar requisitos da vaga com o Perfil Verificado e exibir o detalhamento (requisitos atendidos, parciais e ausentes). Aplicar penalidade explícita quando a vaga exigir senioridade acima da minha senioridade real naquela trilha.
- Higiene e status real do link:
  - Vagas com mais de 30 dias são marcadas automaticamente como "Antiga" e movidas para fora das listas principais (visíveis apenas por filtro).
  - Verificação diária de links: marcar como "Encerrada" ao detectar 404/410 ou aviso explícito de vaga fechada. Se o site bloquear o verificador (ex.: Cloudflare/403/login), marcar como "Verificação pendente" em vez de assumir encerramento.
  - Regra de ouro: uma vaga só conta como "Aberta" se estiver ativa no site final de candidatura, não apenas listada no agregador.
- Filtros combináveis: trilha, faixa de compatibilidade (%), senioridade, fonte, status (Aberta, Antiga, Encerrada, Verificação pendente) e busca textual. Botões rápidos: "Gerar currículo/carta", "Auto Aplicar com IA" (seção 6, só com URL final válida e status "Aberta"), "Mover para Candidaturas" e "Ocultar/Ignorar".

3. Candidaturas (Rastreador & Histórico):
- Acompanhamento de vagas em pipeline ou tabela pesquisável com estados: Aplicada, Em processo, Em espera e Encerrada.
- Campos por candidatura: empresa, título, trilha, compatibilidade (%), URL final, versão do currículo/carta enviada, data de aplicação, próxima etapa/follow-up, salário/moeda (opcional) e notas.
- Histórico cronológico de movimentações (mudanças de status e datas), incluindo o log de cada execução do Auto Aplicar (seção 6): data/hora, versão exata do currículo/carta, perguntas/respostas preenchidas, status da execução, etapa atual, último heartbeat, número de tentativas (retry) e erro classificado quando houver.
- Ao mover uma candidatura para "Encerrada", abrir campo de motivo (desistência, sem retorno, rejeição, oferta aceita/recusada) e comentários de aprendizado para registrar lições práticas.

4. Gerador por Vaga (Currículo, Carta & Análise ATS):
- Selecionar uma vaga do Radar/Candidaturas ou colar a descrição manualmente.
- Gerar em etapas salvas (para evitar timeout):
  1. Análise de palavras-chave estilo ATS: separar termos obrigatórios e desejáveis em "Presentes no meu perfil", "Faltantes mas reais (posso destacar)" e "Ausentes (não inventar)";
  2. Currículo adaptado no mesmo modelo tabular europeu sóbrio, priorizando experiências e projetos reais mais relevantes para a vaga;
  3. Carta de apresentação objetiva, técnica e honesta, sem clichês genéricos.
- Tudo gerado como rascunho para minha revisão e edição direta antes de exportar (PDF A4 limpo, Markdown ou copiar em 1 clique).
- Regra inviolável: os materiais são rascunho para minha revisão; o envio só acontece pelo Auto Aplicar assistido da seção 6, com preenchimento ancorado no Perfil Verificado, paradas de segurança e confirmação explícita minha antes do clique final. Nunca enviar candidatura automaticamente sem essa confirmação.
- Logo após gerar os materiais, oferecer o botão "Auto Aplicar com IA" usando exatamente esta versão do currículo e da carta.

5. Entrevistas (Simulador embutido):
- Simulador de entrevistas vinculado à vaga ou trilha selecionada (usando a descrição da vaga e o meu Perfil Verificado como contexto).
- Modos: Recrutador/RH, Técnica da trilha e Comportamental (estrutura STAR), em português ou inglês.
- Fluxo interativo: uma pergunta por vez, feedback objetivo apontando pontos fortes, lacunas técnicas e sugestões de resposta mais claras ancoradas exclusivamente em experiências reais do meu perfil. Salvar histórico de simulações.

6. Auto Aplicar com IA (Plugin de Navegador do Muse — Assistido):
- Botão "Auto Aplicar com IA" disponível nos detalhes de qualquer vaga no Radar de Vagas, em Candidaturas e logo após gerar os materiais no Gerador por Vaga.
- Pré-requisitos automáticos antes de abrir o navegador:
  - Verificar se a vaga tem URL final válida e está com status "Aberta" (nunca iniciar em link 404/410 ou apenas no agregador). O título na página final precisa ser idêntico ao título exibido no painel; título divergente bloqueia o Auto Aplicar, remove o selo "Aberta" e volta a vaga para reverificação, nunca aplicar numa vaga diferente da exibida.
  - Selecionar automaticamente o currículo adaptado e a carta de apresentação já gerados para esta vaga (ou oferecer gerá-los primeiro em 1 clique usando a trilha correspondente).
  - Não duplicar: se a vaga já estiver em Candidaturas como "Aplicada" ou houver uma execução do Auto Aplicar em andamento/pausada para ela, avisar e oferecer retomar a execução existente em vez de iniciar outra.
- Fluxo de execução via plugin do navegador do Muse:
  1. Abrir o link final de candidatura (ex.: Greenhouse, Lever, Ashby, Workday, Gupy, site próprio da empresa).
  2. Detectar e preencher automaticamente apenas campos com correspondência comprovada no meu Perfil Verificado e no pacote da vaga: nome profissional, e-mail/contatos atuais, links profissionais (LinkedIn, GitHub, portfólio), anexo do currículo em PDF A4 adaptado, carta de apresentação/mensagem e respostas a perguntas técnicas/experiência baseadas exclusivamente em fatos reais.
  3. Respeitar privacidade: nunca preencher nem armazenar CPF/RG/passaporte, endereço residencial completo ou telefone antigo sem eu digitar manualmente na hora. Credenciais, cookies e tokens de login nunca são gravados no espaço, nos logs ou no backup.
- Execução em segundo plano, heartbeat e retry (nunca travar em silêncio):
  - Ao clicar em "Auto Aplicar com IA", criar imediatamente no servidor um registro de execução persistido (id, vaga, versão dos materiais, data/hora, tentativa nº 1 e status inicial "Na fila/Aguardando navegador") e mostrar feedback imediato na interface (toast + painel da execução com etapa atual, tempo decorrido e horário do último heartbeat), nunca apenas um spinner sem estado. Se o disparo da tarefa em segundo plano falhar na hora (agente/navegador indisponível, permissão negada, tarefa recusada), mostrar o erro de forma legível, marcar a execução como "Falha com fallback manual" e oferecer o modo rascunho copiar/colar e o link final para abrir manualmente; nunca fingir sucesso nem deixar a execução pendurada.
  - A tarefa em segundo plano grava um heartbeat periódico no servidor (a cada 15–30 segundos) com a etapa atual ("Abrindo navegador", "Página carregada", "Detectando campos", "Preenchendo campo X de Y", "Pausada/Aguardando usuário", "Aguardando revisão final"), a última atividade e o próximo passo. A interface atualiza esse estado sem recarregar a página; fechar e reabrir o espaço retoma a exibição a partir do registro persistido, sem perder nem duplicar a execução.
  - Watchdog de execução travada: se o navegador não confirmar abertura em até cerca de 60 segundos, ou se nenhum heartbeat chegar por cerca de 90–120 segundos, marcar a execução como "Sem resposta (heartbeat vencido)", avisar inline/toast que ela pode ter travado e liberar as ações "Tentar novamente", "Gerar rascunho copiar/colar", "Abrir link final manualmente" e "Cancelar execução", preservando log, materiais e perguntas pendentes. Execução sem heartbeat nunca é exibida como rodando saudável nem fica em "em andamento" infinito; cancelar não apaga o log nem marca a vaga como aplicada.
  - Retry seguro e idempotente: cada nova tentativa fica ligada à mesma execução/vaga, com número da tentativa, início/fim, etapa onde parou e erro classificado. Retry automático (com espera crescente entre tentativas e limite de cerca de 3) só para falha transitória anterior a qualquer preenchimento ou envio (navegador não abriu, tarefa não iniciou, timeout de rede). Nunca retry automático após parada human-in-the-loop (login/2FA, CAPTCHA/Cloudflare, upload bloqueado, pergunta legal/desconhecida), após a pausa de revisão final ou depois de um clique de envio confirmado ou incerto; nesses casos, só ação manual minha. Se o estado do envio for incerto, parar e pedir minha conferência (tela/e-mail de confirmação e aba Candidaturas) antes de qualquer nova tentativa, para nunca enviar duplicado.
  - Uma execução ativa por vaga, com trava (lock/lease) renovada pelo heartbeat: tentativa nova só começa quando a anterior terminou, foi cancelada ou teve o lease expirado pelo watchdog, de modo que duas sessões nunca preencham ou enviem o mesmo formulário ao mesmo tempo.
- Paradas obrigatórias de segurança (Human-in-the-Loop):
  - Pausar imediatamente e me chamar para assumir o navegador quando encontrar: login/2FA, CAPTCHA/Cloudflare, upload bloqueado, perguntas legais/autorização de trabalho/patrocínio de visto ainda não cadastradas no perfil, ou qualquer campo obrigatório que não exista no meu Perfil Verificado.
  - Nunca inventar resposta, métrica, tempo de experiência ou "Sim/Não" em perguntas desconhecidas; registrar a pergunta pendente para que eu responda e, opcionalmente, salve essa resposta no meu perfil para futuras vagas (só salvar com minha escolha explícita).
- Trava do clique final (Configurável):
  - Modo padrão ("Revisar antes de enviar"): preencher todo o formulário, gerar um resumo claro do que foi preenchido + alerta de qualquer campo incerto e PAUSAR antes de clicar no botão final de envio ("Submit/Enviar"), aguardando minha confirmação explícita. Sem essa confirmação, nada é enviado.
  - Permitir alternar por vaga se desejo apenas gerar um rascunho de preenchimento para copiar/colar caso o site bloqueie o plugin do navegador.
- Registro pós-aplicação (Logs e Rastreabilidade):
  - Após o envio confirmado, mover a vaga automaticamente para a aba "Candidaturas" com status "Aplicada" (ela some do Radar, inclusive duplicatas da mesma vaga) e conferir o título na tela/e-mail de confirmação: se a confirmação trouxer título diferente do aplicado, marcar a candidatura como divergente/encerrada, me avisar com os dois títulos e não contar como aplicação válida.
  - Salvar no histórico da candidatura: data/hora da aplicação, versão exata do currículo e carta enviados, resumo das perguntas/respostas preenchidas pelo bot e status da execução do plugin (Na fila/Aguardando navegador, Abrindo navegador, Preenchendo, Pausada/Aguardando usuário, Aguardando revisão final, Sem resposta/heartbeat vencido, Falha com fallback manual, Cancelada ou Concluída), com etapa atual, último heartbeat, tentativas de retry e erro classificado. Execução pausada ou interrompida fica retomável do ponto onde parou, sem repreencher nem reenviar o que já foi feito.

Persistência e backup:
- Salvar integralmente no servidor: Perfil Verificado, trilhas e currículos base, lista de filtros/bloqueios do Gmail, vagas coletadas e manuais, status de verificação de links, candidaturas com histórico e aprendizados, materiais gerados por vaga, logs e estado retomável das execuções do Auto Aplicar (etapa atual, último heartbeat, trava/lease e expiração, tentativas de retry com erro classificado, perguntas pendentes e respostas que eu optar por salvar no perfil), modo da trava do clique final, histórico de entrevistas e preferências visuais.
- Exportar e importar backup completo em JSON com validação de estrutura (nunca incluir tokens, senhas, cookies, dados sensíveis nem valores que eu digitei manualmente durante um Auto Aplicar) — o backup local é a proteção contra a perda do espaço: exporte após registrar candidaturas e materiais importantes.
- Atualizações futuras do espaço nunca devem apagar dados reais já salvos.

Regras de ouro e travas de segurança:
- Começar completamente vazio de vagas, empresas, candidaturas ou experiências fictícias (apenas com a estrutura de trilhas pronta para edição).
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões, restauração de backup, paradas do Auto Aplicar e confirmação do clique final de envio.
- Auto Aplicar nunca é envio automático: sem URL final válida com título idêntico e status "Aberta", sem materiais gerados/revisados e sem minha confirmação explícita no resumo final, o formulário não é submetido.
- Auto Aplicar nunca trava em silêncio: execução em segundo plano sem heartbeat dentro do prazo vira "Sem resposta" pelo watchdog, com retry idempotente limitado (só antes de preenchimento/envio) ou fallback manual/rascunho; retry nunca duplica sessão ativa nem reenvia candidatura já enviada ou com envio incerto.

Visual:
- Visual limpo, minimalista e sóbrio com alternância de tema claro/escuro persistido (ou modo escuro como padrão: fundo preto OLED #050505 ou azul profundo/cinza ardósia #0b0f14, cartões #111827, bordas sutis #1f2937, texto #f3f4f6 e azul claro de destaque #60a5fa).
- Tipografia sans-serif nítida e números tabulares (tabular-nums) em datas, compatibilidades (%) e contadores.
- Currículo exportado em PDF A4 sempre mantendo o modelo tabular europeu sóbrio (cabeçalho azul-marinho escuro, coluna lateral cinza-azulada clara e fundo branco na área principal), independentemente do tema ativo na tela.
```

Depois de criado, importe suas referências reais em Perfil & Currículos, confira trilhas e senioridades, rode a primeira sincronização do Radar e exporte um backup JSON local. No primeiro Auto Aplicar, confira o resumo de preenchimento campo a campo antes de confirmar o envio, teste também o modo rascunho para copiar/colar e confirme que o painel da execução mostra etapa e último heartbeat; se o navegador não abrir, a execução deve cair em "Sem resposta" pelo watchdog com retry/fallback, nunca ficar presa em "em andamento". Teste o espaço e peça ajustes no chat até ficar do seu jeito.
