# Procurando Emprego

## O que é

Painel pessoal e persistente, em português, para organizar e acelerar a busca por emprego remoto, com veracidade estrita, automação segura e revisão humana antes de qualquer candidatura: radar de vagas de feeds públicos e do e-mail, classificação por trilha de carreira com compatibilidade transparente, currículos por trilha ancorados num perfil verificado, rastreador de candidaturas, gerador de currículo/carta por vaga com análise ATS e simulador de entrevistas embutido. Começa vazio, sem vagas, empresas, candidaturas ou experiências fictícias. Inclui Auto Aplicar assistido e visível no navegador do próprio usuário (Chrome/Brave ou outro navegador dele com a extensão/plugin conectado): abre uma aba na frente do usuário, preenche o formulário final passo a passo só com fatos comprovados do perfil verificado, pausa nas paradas de segurança e nunca envia nada automaticamente — quem clica no botão final de envio é o próprio usuário, depois de revisar. Nada roda na nuvem, em segundo plano ou num navegador invisível do assistente; se a extensão não estiver instalada/conectada no navegador do usuário, o Auto Aplicar não inicia e oferece instalar/conectar ou o modo rascunho copiar/colar, nunca um desvio silencioso para a nuvem.

Categoria: carreira-e-emprego

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço persistente em português chamado "Procurando Emprego": um painel pessoal para organizar e acelerar minha busca por emprego remoto, com foco em veracidade estrita, automação segura, revisão humana antes de qualquer candidatura e Auto Aplicar assistido e visível no meu próprio navegador, sem nada automático e com o clique final de envio sempre meu (seção 6). Deve funcionar bem no desktop e no celular.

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
- Histórico cronológico de movimentações (mudanças de status e datas), incluindo o log de cada execução do Auto Aplicar (seção 6): data/hora, versão exata do currículo/carta, perguntas/respostas preenchidas, status da execução, etapa atual, último sinal da extensão no meu navegador, número de tentativas e erro classificado quando houver.
- Ao mover uma candidatura para "Encerrada", abrir campo de motivo (desistência, sem retorno, rejeição, oferta aceita/recusada) e comentários de aprendizado para registrar lições práticas.

4. Gerador por Vaga (Currículo, Carta & Análise ATS):
- Selecionar uma vaga do Radar/Candidaturas ou colar a descrição manualmente.
- Gerar em etapas salvas (para evitar timeout):
  1. Análise de palavras-chave estilo ATS: separar termos obrigatórios e desejáveis em "Presentes no meu perfil", "Faltantes mas reais (posso destacar)" e "Ausentes (não inventar)";
  2. Currículo adaptado no mesmo modelo tabular europeu sóbrio, priorizando experiências e projetos reais mais relevantes para a vaga;
  3. Carta de apresentação objetiva, técnica e honesta, sem clichês genéricos.
- Tudo gerado como rascunho para minha revisão e edição direta antes de exportar (PDF A4 limpo, Markdown ou copiar em 1 clique).
- Regra inviolável: os materiais são rascunho para minha revisão; o envio só acontece por mim, na aba visível do meu navegador durante o Auto Aplicar assistido da seção 6 (ou manualmente com o rascunho), com preenchimento ancorado no Perfil Verificado e paradas de segurança. Nunca enviar candidatura automaticamente, nunca na nuvem e nunca sem eu ver e clicar no envio final.
- Logo após gerar os materiais, oferecer o botão "Auto Aplicar com IA" usando exatamente esta versão do currículo e da carta.

5. Entrevistas (Simulador embutido):
- Simulador de entrevistas vinculado à vaga ou trilha selecionada (usando a descrição da vaga e o meu Perfil Verificado como contexto).
- Modos: Recrutador/RH, Técnica da trilha e Comportamental (estrutura STAR), em português ou inglês.
- Fluxo interativo: uma pergunta por vez, feedback objetivo apontando pontos fortes, lacunas técnicas e sugestões de resposta mais claras ancoradas exclusivamente em experiências reais do meu perfil. Salvar histórico de simulações.

6. Auto Aplicar com IA (no Meu Navegador, Visível — Assistido, Nada na Nuvem):
- Regra central de onde roda: o Auto Aplicar abre uma aba/janela no meu próprio navegador (Chrome, Brave ou outro navegador meu com a extensão/plugin do assistente instalado e conectado), na minha frente, para eu ver tudo o que acontece em tempo real, poder pausar, corrigir qualquer campo e assumir o controle a qualquer momento. É proibido executar em navegador na nuvem, em segundo plano, headless ou invisível para mim; nenhuma etapa de preenchimento ou envio acontece fora da aba visível no meu aparelho. Se a extensão/plugin não estiver instalado, conectado ou autorizado naquele navegador, o Auto Aplicar não inicia: mostrar o passo a passo para instalar/conectar e oferecer o modo rascunho copiar/colar ou abrir o link final manualmente — nunca desviar silenciosamente para um navegador na nuvem.
- Botão "Auto Aplicar com IA" disponível nos detalhes de qualquer vaga no Radar de Vagas, em Candidaturas e logo após gerar os materiais no Gerador por Vaga.
- Pré-requisitos automáticos antes de abrir a aba no meu navegador (incluindo extensão/plugin conectado e autorizado por mim naquele navegador):
  - Verificar se a vaga tem URL final válida e está com status "Aberta" (nunca iniciar em link 404/410 ou apenas no agregador). O título na página final precisa ser idêntico ao título exibido no painel; título divergente bloqueia o Auto Aplicar, remove o selo "Aberta" e volta a vaga para reverificação, nunca aplicar numa vaga diferente da exibida.
  - Selecionar automaticamente o currículo adaptado e a carta de apresentação já gerados para esta vaga (ou oferecer gerá-los primeiro em 1 clique usando a trilha correspondente).
  - Não duplicar: se a vaga já estiver em Candidaturas como "Aplicada" ou houver uma execução do Auto Aplicar em andamento/pausada para ela, avisar e oferecer retomar a execução existente em vez de iniciar outra.
- Fluxo de execução visível, na aba do meu navegador:
  1. Abrir o link final de candidatura (ex.: Greenhouse, Lever, Ashby, Workday, Gupy, site próprio da empresa) numa aba nova do meu navegador, trazendo essa aba para a frente e me avisando no espaço que ela abriu e onde.
  2. Preencher de forma visível e acompanhável, destacando o campo atual e avançando passo a passo (com pausa/interrupção a qualquer momento por mim), apenas campos com correspondência comprovada no meu Perfil Verificado e no pacote da vaga: nome profissional, e-mail/contatos atuais, links profissionais (LinkedIn, GitHub, portfólio), anexo do currículo em PDF A4 adaptado, carta de apresentação/mensagem e respostas a perguntas técnicas/experiência baseadas exclusivamente em fatos reais. Nada é preenchido fora da minha vista.
  3. Respeitar privacidade: nunca preencher nem armazenar CPF/RG/passaporte, endereço residencial completo ou telefone antigo sem eu digitar manualmente na hora, na própria aba. Login e sessão ficam no meu navegador; credenciais, cookies e tokens nunca saem dele nem são gravados no espaço, nos logs ou no backup.
- Conexão com a aba visível, sinal de vida e retomada (nunca continuar invisível nem travar em silêncio):
  - Ao clicar em "Auto Aplicar com IA", criar imediatamente no servidor um registro de execução persistido (id, vaga, versão dos materiais, data/hora, tentativa nº 1 e status inicial "Aguardando extensão no meu navegador") e mostrar feedback imediato na interface (toast + painel da execução com etapa atual, tempo decorrido e horário do último sinal da extensão), nunca apenas um spinner sem estado. A aba precisa abrir no meu navegador em segundos; se a extensão não responder, não estiver conectada ou a aba não abrir, mostrar o erro de forma legível, marcar a execução como "Falha com fallback manual" e oferecer instalar/conectar a extensão, o modo rascunho copiar/colar e o link final para abrir manualmente. Nunca fingir sucesso, nunca deixar a execução pendurada e nunca transferir a execução para a nuvem.
  - Enquanto a aba estiver aberta, a extensão no meu navegador envia um sinal de vida periódico ao espaço (a cada 15–30 segundos) com a etapa atual ("Aba aberta no meu navegador", "Página carregada", "Detectando campos", "Preenchendo campo X de Y", "Pausada/Aguardando usuário", "Aguardando minha revisão final"), a última atividade e o próximo passo. O painel da execução atualiza esse estado sem recarregar a página; fechar e reabrir o espaço retoma a exibição a partir do registro persistido, sem perder nem duplicar a execução.
  - Se eu fechar a aba, pausar a extensão ou o sinal de vida vencer (cerca de 90–120 segundos sem sinal), a execução pausa na hora e é marcada como "Pausada (aba fechada/sem sinal da extensão)": nada continua preenchendo ou enviando sem eu ver. Avisar inline/toast e liberar as ações "Reabrir aba no meu navegador e retomar", "Gerar rascunho copiar/colar", "Abrir link final manualmente" e "Cancelar execução", preservando log, materiais e perguntas pendentes. Execução sem sinal nunca é exibida como rodando saudável nem fica em "em andamento" infinito; cancelar não apaga o log nem marca a vaga como aplicada.
  - Retomada segura e idempotente, sempre por ação minha: reabrir a aba fica ligado à mesma execução/vaga, com número da tentativa, início/fim, etapa onde parou e erro classificado, sem repreencher o que já foi feito e sem duplicar candidatura. Não existe retry automático em segundo plano; nova tentativa só quando eu clicar, com a aba visível de novo. Se o estado do envio for incerto (ex.: eu cliquei em enviar e a página caiu), parar e pedir minha conferência (tela/e-mail de confirmação e aba Candidaturas) antes de qualquer nova tentativa, para nunca enviar duplicado.
  - Uma execução ativa por vaga, com trava (lock/lease) renovada pelo sinal da extensão: tentativa nova só começa quando a anterior terminou, foi cancelada ou teve o lease expirado, de modo que duas abas nunca preencham ou enviem o mesmo formulário ao mesmo tempo.
- Paradas obrigatórias de segurança (Human-in-the-Loop):
  - Pausar imediatamente na aba visível e me chamar para assumir o meu navegador quando encontrar: login/2FA, CAPTCHA/Cloudflare, upload bloqueado, perguntas legais/autorização de trabalho/patrocínio de visto ainda não cadastradas no perfil, ou qualquer campo obrigatório que não exista no meu Perfil Verificado.
  - Nunca inventar resposta, métrica, tempo de experiência ou "Sim/Não" em perguntas desconhecidas; registrar a pergunta pendente para que eu responda e, opcionalmente, salve essa resposta no meu perfil para futuras vagas (só salvar com minha escolha explícita).
- Trava do clique final (sem exceção, nada automático):
  - Depois de preencher, gerar um resumo claro do que foi preenchido + alerta de qualquer campo incerto, destacar na aba o botão final de envio ("Submit/Enviar") e PAUSAR. Quem clica no envio final sou sempre eu, na aba do meu navegador, depois de revisar campo a campo; o assistente/extensão nunca clica em enviar, nem com confirmação prévia, nem em segundo plano. Sem o meu clique, nada é enviado.
  - Permitir alternar por vaga se desejo apenas gerar um rascunho de preenchimento para copiar/colar caso o site bloqueie a extensão no meu navegador ou eu prefira preencher tudo manualmente.
- Registro pós-aplicação (Logs e Rastreabilidade):
  - Após o meu clique de envio e a confirmação na tela, mover a vaga para a aba "Candidaturas" com status "Aplicada" (ela some do Radar, inclusive duplicatas da mesma vaga) e conferir o título na tela/e-mail de confirmação: se a confirmação trouxer título diferente do aplicado, marcar a candidatura como divergente/encerrada, me avisar com os dois títulos e não contar como aplicação válida.
  - Salvar no histórico da candidatura: data/hora da aplicação, versão exata do currículo e carta enviados, resumo das perguntas/respostas preenchidas na aba visível e status da execução (Aguardando extensão no meu navegador, Aba aberta, Preenchendo, Pausada/Aguardando usuário, Aguardando minha revisão final, Pausada por aba fechada/sem sinal, Falha com fallback manual, Cancelada ou Concluída), com etapa atual, último sinal da extensão, tentativas e erro classificado. Execução pausada ou interrompida fica retomável do ponto onde parou, sempre reabrindo a aba no meu navegador por ação minha, sem repreencher nem reenviar o que já foi feito.

Persistência e backup:
- Salvar integralmente no servidor: Perfil Verificado, trilhas e currículos base, lista de filtros/bloqueios do Gmail, vagas coletadas e manuais, status de verificação de links, candidaturas com histórico e aprendizados, materiais gerados por vaga, logs e estado retomável das execuções do Auto Aplicar (etapa atual, último sinal da extensão no meu navegador, trava/lease e expiração, tentativas com erro classificado, perguntas pendentes e respostas que eu optar por salvar no perfil), histórico de entrevistas e preferências visuais.
- Exportar e importar backup completo em JSON com validação de estrutura (nunca incluir tokens, senhas, cookies, dados sensíveis nem valores que eu digitei manualmente durante um Auto Aplicar) — o backup local é a proteção contra a perda do espaço: exporte após registrar candidaturas e materiais importantes.
- Atualizações futuras do espaço nunca devem apagar dados reais já salvos.

Regras de ouro e travas de segurança:
- Começar completamente vazio de vagas, empresas, candidaturas ou experiências fictícias (apenas com a estrutura de trilhas pronta para edição).
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões, restauração de backup, paradas do Auto Aplicar e confirmação do clique final de envio.
- Auto Aplicar nunca é automático e nunca roda na nuvem: só na aba visível do meu navegador, comigo vendo cada preenchimento; sem URL final válida com título idêntico e status "Aberta", sem materiais gerados/revisados e sem o meu próprio clique no botão final de envio, o formulário não é submetido. Sem extensão conectada no meu navegador, ele não inicia — oferece instalar/conectar ou rascunho manual, nunca um navegador invisível.
- Auto Aplicar nunca continua invisível nem trava em silêncio: aba fechada ou sinal da extensão vencido pausa a execução na hora, com retomada só por ação minha reabrindo a aba no meu navegador, ou fallback manual/rascunho; retomada nunca duplica sessão ativa nem reenvia candidatura já enviada ou com envio incerto.

Visual:
- Visual limpo, minimalista e sóbrio com alternância de tema claro/escuro persistido (ou modo escuro como padrão: fundo preto OLED #050505 ou azul profundo/cinza ardósia #0b0f14, cartões #111827, bordas sutis #1f2937, texto #f3f4f6 e azul claro de destaque #60a5fa).
- Tipografia sans-serif nítida e números tabulares (tabular-nums) em datas, compatibilidades (%) e contadores.
- Currículo exportado em PDF A4 sempre mantendo o modelo tabular europeu sóbrio (cabeçalho azul-marinho escuro, coluna lateral cinza-azulada clara e fundo branco na área principal), independentemente do tema ativo na tela.
```

Depois de criado, importe suas referências reais em Perfil & Currículos, confira trilhas e senioridades, rode a primeira sincronização do Radar e exporte um backup JSON local. No primeiro Auto Aplicar, confirme que a aba abriu no seu próprio navegador (Chrome/Brave) e que você vê cada campo sendo preenchido, confira o resumo campo a campo e clique você mesmo no envio final; teste também o modo rascunho para copiar/colar. Se a extensão não estiver conectada, o Auto Aplicar deve parar e pedir a instalação/conexão ou oferecer o rascunho — nunca rodar na nuvem nem ficar preso em "em andamento"; fechar a aba deve pausar a execução. Teste o espaço e peça ajustes no chat até ficar do seu jeito.
