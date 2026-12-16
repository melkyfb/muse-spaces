# Taverna RPG

## O que é

Mesa de RPG de mesa com IA como Mestre e mundo vivo: campanhas múltiplas salvas no servidor, dossiê secreto de aventura gerado antes da primeira cena (arco principal, histórias paralelas e banco de ganchos), relógio de mundo com bastidores ocultos e fog of war entre estado real e conhecido, chat narrativo por turnos com grupo misto, rolador de dados 3D sob demanda, fichas e inventário sincronizados com a narração, itens com efeitos reais, NPCs e locais como entidades do jogo, diário da campanha e exportação da história como livro.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Taverna RPG", persistente e em português, de RPG de mesa com a IA do espaço como Mestre. Princípio central: o Mestre narra, mas o servidor é a fonte única de verdade da mecânica — estado, itens, condições, relógio de mundo, dossiê secreto da aventura, bastidores e resultados de dados vivem no servidor, e a narração atualiza esse estado exclusivamente por efeitos estruturados validados, nunca só por texto. Em caso de efeito estruturado inválido (ex.: remover item inexistente ou afetar NPC ausente), aplicar validação tolerante: rejeitar apenas o efeito inválido com aviso discreto de auditoria sem derrubar a narração, e oferecer botão "Ajustar/Desfazer efeito" na mensagem para correção rápida.

Campanhas:
- Múltiplas campanhas salvas, cada uma com nome, sistema (D20 Simplificado ou Narrativo), gênero (Fantasia Medieval, Sci-Fi/Cyberpunk, Terror/Investigação, Pós-Apocalíptico ou Livre), tom (Épico-Sério, Sombrio-Tenso ou Descontraído-Bem-humorado) e premissa.
- Regras claras por sistema: D20 Simplificado usa atributos, modificadores e dificuldades numéricas; Narrativo dispensa atributos pesados e usa rolagem 2d6 / teste narrativo em 3 faixas (Sucesso total, Sucesso com custo/complicação, Falha com consequência), mantendo fichas simplificadas, inventário, condições e entidades funcionando igualmente.
- Grupo misto: jogadores humanos locais que alternam turnos na mesma tela e NPCs companheiros aliados controlados pelo Mestre, com ordens rápidas (Atacar, Curar, Investigar, Recuar).
- Começar completamente vazio, sem campanha de exemplo.

Gerador de Aventura Pré-Mesa (Dossiê Secreto do Mestre):
- Ao criar uma campanha (após definir sistema, gênero, tom, premissa e grupo), antes de abrir a primeira cena, o servidor executa uma geração estruturada em etapas — salva passo a passo, com barra de progresso, retry automático e retomada em caso de falha para evitar timeout — que monta o Dossiê Secreto do Mestre no Estado Real:
  - Arco Principal (Main Quest): ameaça central, antagonista/força motriz, 3 a 4 marcos narrativos (Início, Complicação, Reviravolta, Clímax) e consequência caso o grupo ignore o problema, vinculada diretamente ao Relógio de Ameaça dos Bastidores.
  - 3 a 5 Histórias Paralelas (Side Quests): cada uma com conflito próprio, NPC ligado, local-alvo, recompensa mecânica real (item único, aliado ou pista-chave) e status estruturado (oculta, gancho_plantado, ativa, concluida, falhou).
  - Banco de Ganchos e Pistas: 2 a 3 ganchos concretos por missão (boato na taverna, bilhete, NPC em apuros, encontro na estrada) para o Mestre plantar organicamente conforme o local atual do grupo.
  - Mapa e Elenco Pré-semeados: os locais-chave (já conectados com tempo de viagem) e os NPCs importantes da trama são criados no Estado Real antes da abertura, mas permanecem totalmente ocultos na interface do jogador (Fog of War) até serem descobertos ou citados em jogo.
- Condução anti-railroading: a cada turno, o servidor injeta no contexto do Mestre apenas os marcos pendentes e 2 a 3 ganchos compatíveis com o local atual. Quando o Mestre planta um gancho ou o grupo avança uma etapa, o Mestre emite efeito estruturado atualizando o status da missão — só então ela aparece no Diário do Jogador. Se o grupo ignorar um gancho ou escolher outro caminho, o Mestre não bloqueia os jogadores: marca o gancho como ignorado, deixa o Relógio de Bastidores daquela trama avançar sozinho e pode reaproveitar o gancho em outro lugar ou gerar novas side quests sob demanda no meio da campanha.
- Proteção contra spoilers e Escudo do Mestre opcional: durante o jogo, o jogador vê apenas um selo "Aventura preparada pelo Mestre" (nada vaza no Diário, em Locais, em Personagens ou no modo "Perguntar ao Mestre"). Um botão opcional "Escudo do Mestre (contém spoilers)", protegido por confirmação inline, permite inspecionar, editar ou regenerar missões e ganchos se o usuário quiser atuar como co-mestre.
- Campanha importada de versão anterior sem dossiê: gerar a preparação retroativamente, coerente com o que já foi jogado (missões já resolvidas marcadas como concluídas, ganchos apontando para o que está aberto), em etapas retomáveis ao abrir a mesa.

Mundo Vivo e Eventos Fora do Contexto do Jogador (Bastidores + Fog of War):
- Relógio de Mundo persistente no servidor (ex.: Dia 1 · Manhã/Tarde/Noite/Madrugada), avançando automaticamente em viagens, descansos longos ou encerramento de cenas demoradas.
- Frentes e Relógios de Ameaça/Eventos ocultos: o servidor mantém eventos em andamento fora da vista do grupo (título, status, etapas como 2/4, prazo e consequência), integrados ao Arco Principal e às Side Quests.
- Gatilho de Bastidores: sempre que o Relógio de Mundo avança, o servidor executa uma etapa curta de simulação oculta em que o Mestre decide movimentações de NPCs, avanços de frentes e acontecimentos paralelos, aplicando efeitos estruturados ocultos no Estado Real sem narrar isso no chat principal.
- Separação estrita entre Estado Real e Estado Conhecido (Fog of War): o servidor e o Mestre enxergam o Estado Real; a interface do jogador (Locais, Personagens, Diário) exibe apenas o Estado Conhecido (ex.: "visto por último na Forja no Dia 1"). Quando o grupo visita o local, ouve boatos ou encontra pistas, o Estado Conhecido é atualizado com o que realmente aconteceu nos bastidores.

Mesa de Jogo:
- Chat narrativo com dois ritmos alternáveis: Modo Exploração (qualquer jogador age livremente) e Modo Combate/Tensão (ordem de turnos rígida com indicador claro de rodada e de quem é a vez). O Mestre narra, controla inimigos e interpreta os NPCs aliados.
- Histórico paginado: abrir sempre na última página, seletor de 10/20/50 ações por página com preferência salva, navegação Primeira/Anterior/Próxima/Última no topo e no rodapé, carregando só a página atual do servidor; ao enviar ação ou receber narração nova, ir para a última página. Nunca renderizar a história inteira de uma vez.
- Memória longa estruturada: resumo automático da campanha a cada 10 narrações consolidado em Resumos por Capítulo/Arco (imutáveis após fechados para evitar degradação por resumo sobre resumo) + lista editável de Fatos Fixos (Pinados) sempre injetada no contexto do Mestre junto com fichas, diário, personagens, locais, dossiê secreto e bastidores. Contexto enxuto: nunca injetar o histórico inteiro numa chamada.
- Sincronização automática: dano, cura, item ganho/perdido/transferido/guardado, progresso de missões e condições narrados atualizam fichas, inventário e diário via efeitos estruturados, com aviso visual do que mudou e opção de desfazer/ajustar.
- Imagem do evento sob demanda por botão, nunca bloqueando a história.
- Modo "Perguntar ao Mestre": interrupção fora de personagem para perguntar o que o personagem já sabe ou conhece; responde estritamente com base no Estado Conhecido (ficha, diário, memória e cena atual — nunca vazando segredos do Dossiê ou dos Bastidores), sem avançar a história, sem consumir turno e sem disparar evento, dano ou teste; fica registrada em bloco visualmente distinto, com opção de declarar ação imediata que entra no fluxo normal.

Dados e testes:
- Rolador d4, d6, d8, d10, d12, d20 e d100, com animação 3D física sob demanda em overlay que libera memória ao fechar, e rolagem rápida sempre disponível.
- Modificador do atributo, bônus de itens equipados e penalidades/bônus de condições somados automaticamente, mostrando dado puro + modificadores contra a dificuldade.
- Suporte a Vantagem e Desvantagem (rolar 2d20 e usar o maior/menor) e tratamento explícito de críticos (1 natural / 20 natural) no D20 Simplificado.
- Botões de teste embutidos na fala do Mestre, roláveis uma única vez (podendo carregar tag opcional de Vantagem/Desvantagem).
- Calibragem de dificuldade (D20): escala explícita 5 muito fácil, 8 fácil, 10 médio, 12 desafiador, 15 difícil, 18 muito difícil, 20 quase impossível; tarefa rotineira de personagem competente não pede teste ou pede dificuldade baixa; maioria dos testes entre 8 e 12, mirando 60–75% de sucesso para quem é competente considerando o modificador; 13+ reservado para tensão real; dificuldades recentes visíveis ao Mestre para não repetir o mesmo número por inércia.
- Cada botão de teste e o rolador manual mostram a chance real (já considerando Vantagem/Desvantagem quando houver): "precisa 9+ no dado · ≈60% de sucesso".

Confiabilidade (obrigatório):
- Idempotência total: toda submissão (rolagem 3D/rápida/teste embutido, ação do jogador, ordem a NPC, continuar cena, abertura, pergunta ao Mestre, usar/transferir item) tem ID único e conteúdo fixo; o servidor mantém um ledger de requisições processadas e, em retry, duplo clique ou reconexão, devolve o resultado já registrado em vez de rolar ou narrar de novo.
- Controle de concorrência (state_version): cada campanha mantém versão de estado incremental (travamento otimista); qualquer escrita valida a versão atual e, em caso de edição concorrente ou aba duplicada, recarrega o estado mais recente antes de confirmar.
- Cliente trava a mesa enquanto a submissão está em voo; em falha de rede mostra "Verificando resultado…", guarda a submissão pendente no navegador e consulta o servidor ao reconectar; só oferece "Tentar novamente (mesmo envio)" quando o servidor confirma que nada foi registrado.
- Prazo de ação: nenhuma ação encadeia múltiplas chamadas longas de inferência sem checar o prazo restante antes de cada uma; geração em etapas roda uma etapa por chamada, com o cliente chamando a próxima e mostrando progresso; se o prazo não comporta a chamada, salvar o progresso e devolver estado retomável em vez de erro. Erro de prazo vira mensagem legível na mesa com botão de retomar a mesma submissão pelo mesmo ID, nunca erro técnico cru para o jogador.

Fichas, inventário e efeitos:
- Fichas completas de jogadores e companheiros: nome, classe, atributos, HP, ouro, habilidades, notas e condições (Sede, Fome, Sangramento, Exaustão etc.), protegidas contra valores quebrados. Condições podem ter modificadores passivos/por turno configuráveis (ex.: Exaustão = -2 em testes físicos; Sangramento = -2 HP ao fim do turno), aplicados automaticamente pelo servidor.
- Inventário por raridade (Comum, Incomum, Raro, Lendário) com Equipar, Usar, Transferir, Guardar em local, Pegar de volta e Descartar; itens comuns em texto, itens raros/especiais com imagem gerada sob demanda e botão "Ilustrar item" para qualquer um.
- Dois tipos claros de posse: Item Único (entidade exclusiva com dono ou local atual único — nunca em dois lugares ao mesmo tempo; transferir, guardar e pegar movem, nunca copiam) e Item Empilhável (flechas, moedas, rações, poções idênticas: tipo + quantidade + dono/local, movendo N unidades sem duplicar). O Mestre enxerga onde cada item está e não narra uso de item que ficou em outro lugar.
- Reconciliação de duplicados: cópias exatas consolidadas num registro só; ambiguidade sinalizada na interface para o usuário remover a cópia ou confirmar como distinto, sem apagar item distinto de verdade.
- Efeitos de item visíveis e reais: equipável (arma, armadura, ferramenta, acessório) mostra o bônus e ele entra somado no botão de teste e no rolador; consumível não equipa — tem "Usar em…" com escolha de alvo, prévia do que muda, cargas (ex.: garrafa de 500 ml = 5 goles, cada gole remove Sede), efeito aplicado de verdade no alvo (HP, condição, carga consumida, item reduzido/removido ao acabar) e aviso na mesa do que mudou; item sem efeito mecânico se declara narrativo. Usar algo que não mudaria nada no alvo é recusado sem consumir, salvo confirmação inline. Todo efeito é editável no item, e o Mestre aplica o efeito registrado, sem inventar outro.

Locais, Personagens e Grupos:
- Menu próprio com submenus Locais, Personagens e Grupos (exibindo ao jogador apenas o Estado Conhecido, com data/hora da última informação).
- Personagens: todo NPC nomeado com quem o grupo interage é entidade persistente e editável (nome, papel, descrição, disposição estruturada — Hostil, Desconfiado, Neutro, Amigável, Aliado —, notas de relação com o grupo, HP, condições, itens que carrega e onde está), criada pelo Mestre ao introduzir a pessoa na narração (ou revelada a partir do elenco pré-semeado do Dossiê). Usar e transferir item aceitam qualquer personagem presente na cena/local como alvo — jogador, companheiro ou NPC —, não só quem está no grupo.
- Locais: cada lugar conhecido é entidade com descrição, locais conectados com tempo estimado de viagem (impedindo teleporte e acionando o Relógio de Mundo/Bastidores ao viajar), itens guardados ali e personagens presentes; itens e pessoas num local se veem mutuamente.
- Grupos: quem está junto agora (jogadores, companheiros e NPCs na cena/local atual), com mover qualquer pessoa entre grupo, local e ausente.
- O Mestre enxerga personagens, locais, conexões e grupos ao narrar, cria e atualiza essas entidades em vez de inventar nomes soltos, e não narra interação com quem não está presente sem mover a pessoa. NPCs e locais já citados no diário são migrados sem duplicar, com ambiguidade sinalizada.

Diário, livro e backup:
- Diário da campanha automático e editável: eventos cronológicos, NPCs, missões descobertas/ativas/concluídas e lugares (sempre respeitando o Estado Conhecido).
- Exportar para virar livro: montado no servidor com opção "Com imagens otimizadas" ou "Somente texto" (para não travar o navegador em campanhas longas), gerando Markdown com capa, premissa, personagens, história cronológica em capítulos por dia de jogo, diário como apêndice e apêndice opcional "Nos Bastidores da Aventura" (revelando o dossiê original, ganchos não explorados e eventos ocultos ao finalizar arcos ou a campanha); e folha A4 de impressão do livro inteiro para salvar em PDF (sem interface do Muse, compatível com Ctrl+P).
- Persistência no servidor de campanhas, chat, fichas, inventário, personagens, locais, grupos, relógio de mundo, dossiê secreto (arco principal, side quests e ganchos), frentes/bastidores, estado conhecido, imagens, diário, fatos fixos e resumos; backup JSON exportável/importável com validação; PDF A4 via impressão com fichas e crônica resumida.

Visual e regras:
- Taverna noturna acolhedora fixa: fundo #1a120d, superfícies #261b14, texto #f3e8d2, âmbar #d97706, vermelho selo #b91c1c; títulos serifados de RPG, fonte limpa no chat.
- Desktop em duas colunas (chat narrativo à esquerda, painel lateral fixo com relógio de mundo, modo Exploração/Combate, selo da aventura preparada, resumo do grupo, turno e rolador); celular empilhado com abas fluidas, sem overflow.
- Sem alert/confirm/prompt nativos; usar toasts próprios e confirmações inline.
```

Depois de criado, teste jogando uma cena curta e confira os pontos que mais importam na prática: a mesa abre na última página, nenhum item existe em dois lugares, usar item em NPC funciona, falha de rede nunca duplica uma rolagem, o dossiê não vaza para a interface e nenhuma ação estoura o prazo com erro técnico. Peça ajustes no chat até ficar do seu jeito.
