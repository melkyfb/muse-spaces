# Procurando Emprego

## O que é

Painel pessoal e persistente, em português, para organizar e acelerar a busca por emprego remoto, com veracidade estrita, automação segura e revisão humana antes de qualquer candidatura: radar de vagas de feeds públicos e do e-mail, classificação por trilha de carreira com compatibilidade transparente, currículos por trilha ancorados num perfil verificado, rastreador de candidaturas, gerador de currículo/carta por vaga com análise ATS e simulador de entrevistas embutido. Começa vazio, sem vagas, empresas, candidaturas ou experiências fictícias, e nunca envia candidatura automaticamente.

Categoria: carreira-e-emprego

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço persistente em português chamado "Procurando Emprego": um painel pessoal para organizar e acelerar minha busca por emprego remoto, com foco em veracidade estrita, automação segura e revisão humana antes de qualquer candidatura. Deve funcionar bem no desktop e no celular.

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
- Filtros combináveis: trilha, faixa de compatibilidade (%), senioridade, fonte, status (Aberta, Antiga, Encerrada, Verificação pendente) e busca textual. Botões rápidos: "Gerar currículo/carta", "Mover para Candidaturas" e "Ocultar/Ignorar".

3. Candidaturas (Rastreador & Histórico):
- Acompanhamento de vagas em pipeline ou tabela pesquisável com estados: Aplicada, Em processo, Em espera e Encerrada.
- Campos por candidatura: empresa, título, trilha, compatibilidade (%), URL final, versão do currículo/carta enviada, data de aplicação, próxima etapa/follow-up, salário/moeda (opcional) e notas.
- Histórico cronológico de movimentações (mudanças de status e datas).
- Ao mover uma candidatura para "Encerrada", abrir campo de motivo (desistência, sem retorno, rejeição, oferta aceita/recusada) e comentários de aprendizado para registrar lições práticas.

4. Gerador por Vaga (Currículo, Carta & Análise ATS):
- Selecionar uma vaga do Radar/Candidaturas ou colar a descrição manualmente.
- Gerar em etapas salvas (para evitar timeout):
  1. Análise de palavras-chave estilo ATS: separar termos obrigatórios e desejáveis em "Presentes no meu perfil", "Faltantes mas reais (posso destacar)" e "Ausentes (não inventar)";
  2. Currículo adaptado no mesmo modelo tabular europeu sóbrio, priorizando experiências e projetos reais mais relevantes para a vaga;
  3. Carta de apresentação objetiva, técnica e honesta, sem clichês genéricos.
- Tudo gerado como rascunho para minha revisão e edição direta antes de exportar (PDF A4 limpo, Markdown ou copiar em 1 clique).
- Regra inviolável: nunca enviar candidaturas automaticamente nem interagir com formulários externos de aplicação em meu nome.

5. Entrevistas (Simulador embutido):
- Simulador de entrevistas vinculado à vaga ou trilha selecionada (usando a descrição da vaga e o meu Perfil Verificado como contexto).
- Modos: Recrutador/RH, Técnica da trilha e Comportamental (estrutura STAR), em português ou inglês.
- Fluxo interativo: uma pergunta por vez, feedback objetivo apontando pontos fortes, lacunas técnicas e sugestões de resposta mais claras ancoradas exclusivamente em experiências reais do meu perfil. Salvar histórico de simulações.

Persistência e backup:
- Salvar integralmente no servidor: Perfil Verificado, trilhas e currículos base, lista de filtros/bloqueios do Gmail, vagas coletadas e manuais, status de verificação de links, candidaturas com histórico e aprendizados, materiais gerados por vaga, histórico de entrevistas e preferências visuais.
- Exportar e importar backup completo em JSON com validação de estrutura (nunca incluir tokens, senhas ou dados sensíveis) — o backup local é a proteção contra a perda do espaço: exporte após registrar candidaturas e materiais importantes.
- Atualizações futuras do espaço nunca devem apagar dados reais já salvos.

Regras de ouro e travas de segurança:
- Começar completamente vazio de vagas, empresas, candidaturas ou experiências fictícias (apenas com a estrutura de trilhas pronta para edição).
- Zero alert(), confirm() ou prompt() nativos: usar toasts discretos de feedback e confirmações inline para exclusões e restauração de backup.

Visual:
- Visual limpo, minimalista e sóbrio com alternância de tema claro/escuro persistido (ou modo escuro como padrão: fundo preto OLED #050505 ou azul profundo/cinza ardósia #0b0f14, cartões #111827, bordas sutis #1f2937, texto #f3f4f6 e azul claro de destaque #60a5fa).
- Tipografia sans-serif nítida e números tabulares (tabular-nums) em datas, compatibilidades (%) e contadores.
- Currículo exportado em PDF A4 sempre mantendo o modelo tabular europeu sóbrio (cabeçalho azul-marinho escuro, coluna lateral cinza-azulada clara e fundo branco na área principal), independentemente do tema ativo na tela.
```

Depois de criado, importe suas referências reais em Perfil & Currículos, confira trilhas e senioridades, rode a primeira sincronização do Radar e exporte um backup JSON local. Teste o espaço e peça ajustes no chat até ficar do seu jeito.
