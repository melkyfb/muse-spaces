# Taverna RPG

## O que é

Mesa de RPG de mesa com IA como Mestre: campanhas múltiplas salvas no servidor, chat narrativo por turnos com grupo misto (jogadores humanos locais alternando turnos e NPCs companheiros controlados pelo Mestre), rolador de dados 3D sob demanda, fichas e inventário sincronizados com a narração, itens com efeitos reais, NPCs e locais como entidades do jogo, diário da campanha e exportação da história como livro.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Taverna RPG", persistente e em português, de RPG de mesa com a IA do espaço como Mestre. Princípio central: o Mestre narra, mas o sistema é a fonte de verdade da mecânica — estado, itens, condições e resultados de dados vivem no servidor e a narração atualiza esse estado por efeitos estruturados validados, nunca só por texto.

Campanhas:
- Múltiplas campanhas salvas, cada uma com nome, sistema (D20 Simplificado ou Narrativo), gênero (Fantasia Medieval, Sci-Fi/Cyberpunk, Terror/Investigação, Pós-Apocalíptico ou Livre), tom (Épico-Sério, Sombrio-Tenso ou Descontraído-Bem-humorado) e premissa.
- Grupo misto: jogadores humanos locais que alternam turnos na mesma tela e NPCs companheiros aliados controlados pelo Mestre, com ordens rápidas (Atacar, Curar, Investigar, Recuar).
- Começar completamente vazio, sem campanha de exemplo.

Mesa de Jogo:
- Chat narrativo com indicador claro de quem é o turno; o Mestre narra, controla inimigos e interpreta os NPCs aliados.
- Histórico paginado: abrir sempre na última página, seletor de 10/20/50 ações por página com preferência salva, navegação Primeira/Anterior/Próxima/Última no topo e no rodapé, carregando só a página atual do servidor; ao enviar ação ou receber narração nova, ir para a última página. Nunca renderizar a história inteira de uma vez.
- Memória longa: resumo automático da campanha a cada 10 narrações, usado como contexto do Mestre junto com fichas, diário, personagens e locais.
- Sincronização automática: dano, cura, item ganho/perdido/transferido/guardado e condições narrados atualizam fichas e inventário, com aviso visual do que mudou.
- Imagem do evento sob demanda por botão, nunca bloqueando a história.
- Modo "Perguntar ao Mestre": interrupção fora de personagem para perguntar o que o personagem já sabe ou conhece; responde com base em ficha, diário, memória e cena atual, sem avançar a história, sem consumir turno e sem disparar evento, dano ou teste; fica registrada em bloco visualmente distinto, com opção de declarar ação imediata que entra no fluxo normal.

Dados e testes:
- Rolador d4, d6, d8, d10, d12, d20 e d100, com animação 3D física sob demanda em overlay que libera memória ao fechar, e rolagem rápida sempre disponível.
- Modificador do atributo somado automaticamente, mostrando dado puro + modificador contra a dificuldade.
- Botões de teste embutidos na fala do Mestre, roláveis uma única vez.
- Calibragem de dificuldade: escala explícita 5 muito fácil, 8 fácil, 10 médio, 12 desafiador, 15 difícil, 18 muito difícil, 20 quase impossível; tarefa rotineira de personagem competente não pede teste ou pede dificuldade baixa; maioria dos testes entre 8 e 12, mirando 60–75% de sucesso para quem é competente, considerando o modificador; 13+ reservado para tensão real; dificuldades recentes visíveis ao Mestre para não repetir o mesmo número por inércia.
- Cada botão de teste e o rolador manual mostram a chance: "precisa 9+ no dado · ≈60% de sucesso".

Confiabilidade (obrigatório):
- Idempotência total: toda submissão (rolagem 3D/rápida/teste embutido, ação do jogador, ordem a NPC, continuar cena, abertura, pergunta ao Mestre, usar/transferir item) tem ID único e conteúdo fixo; o servidor mantém um ledger de requisições processadas e, em retry, duplo clique ou reconexão, devolve o resultado já registrado em vez de rolar ou narrar de novo.
- Cliente trava a mesa enquanto a submissão está em voo; em falha de rede mostra "Verificando resultado…", guarda a submissão pendente no navegador e consulta o servidor ao reconectar; só oferece "Tentar novamente (mesmo envio)" quando o servidor confirma que nada foi registrado.

Fichas, inventário e efeitos:
- Fichas completas de jogadores e companheiros: nome, classe, atributos, HP, ouro, habilidades, notas e condições (Sede, Fome, Sangramento, Exaustão etc.), protegidas contra valores quebrados.
- Inventário por raridade (Comum, Incomum, Raro, Lendário) com Equipar, Usar, Transferir, Guardar em local, Pegar de volta e Descartar; itens comuns em texto, itens raros/especiais com imagem gerada sob demanda e botão "Ilustrar item" para qualquer um.
- Item é entidade única com dono ou local atual exclusivo: está com um personagem ou guardado num local, nunca em dois inventários ao mesmo tempo. Transferir, guardar e pegar movem, nunca copiam. O Mestre enxerga onde cada item está e não narra uso de item que ficou em outro lugar.
- Reconciliação de duplicados: cópias exatas consolidadas num registro só; ambiguidade sinalizada na interface para o usuário remover a cópia ou confirmar como distinto, sem apagar item distinto de verdade.
- Efeitos de item visíveis e reais: equipável (arma, armadura, ferramenta, acessório) mostra o bônus e ele entra somado no botão de teste e no rolador; consumível não equipa — tem "Usar em…" com escolha de alvo, prévia do que muda, cargas (ex.: garrafa de 500 ml = 5 goles, cada gole remove Sede), efeito aplicado de verdade no alvo (HP, condição, carga consumida, item reduzido/removido ao acabar) e aviso na mesa do que mudou; item sem efeito mecânico se declara narrativo. Usar algo que não mudaria nada no alvo é recusado sem consumir, salvo confirmação. Todo efeito é editável no item, e o Mestre aplica o efeito registrado, sem inventar outro.

Locais, Personagens e Grupos:
- Menu próprio com submenus Locais, Personagens e Grupos.
- Personagens: todo NPC nomeado com quem o grupo interage é entidade persistente e editável (nome, papel, descrição, relação com o grupo, HP, condições, itens que carrega e onde está), criada pelo Mestre ao introduzir a pessoa na narração. Usar e transferir item aceitam qualquer personagem da campanha como alvo — jogador, companheiro ou NPC —, não só quem está no grupo.
- Locais: cada lugar conhecido é entidade com descrição, itens guardados ali e personagens presentes; itens e pessoas num local se veem mutuamente.
- Grupos: quem está junto agora (jogadores, companheiros e NPCs na cena/local atual), com mover qualquer pessoa entre grupo, local e ausente.
- O Mestre enxerga personagens, locais e grupos ao narrar, cria e atualiza essas entidades em vez de inventar nomes soltos, e não narra interação com quem não está presente sem mover a pessoa. NPCs e locais já citados no diário são migrados sem duplicar, com ambiguidade sinalizada.

Diário, livro e backup:
- Diário da campanha automático e editável: eventos cronológicos, NPCs, missões ativas/concluídas e lugares.
- Exportar para virar livro: Markdown com capa, premissa, personagens, história cronológica em capítulos por dia de jogo com imagens embutidas e diário como apêndice; e folha A4 de impressão do livro inteiro para salvar em PDF.
- Persistência no servidor de campanhas, chat, fichas, inventário, personagens, locais, grupos, imagens, diário e resumos; backup JSON exportável/importável com validação; PDF A4 via impressão com fichas e crônica resumida.

Visual e regras:
- Taverna noturna acolhedora fixa: fundo #1a120d, superfícies #261b14, texto #f3e8d2, âmbar #d97706, vermelho selo #b91c1c; títulos serifados de RPG, fonte limpa no chat.
- Desktop em duas colunas (chat narrativo à esquerda, painel lateral fixo com resumo do grupo, turno e rolador); celular empilhado com abas fluidas, sem overflow.
- Sem alert/confirm/prompt nativos; confirmações inline e avisos próprios.
```

Depois de criado, teste o espaço jogando uma cena curta e peça ajustes no chat (dificuldade dos testes, efeitos de itens, visual) até ficar do seu jeito. Os pontos que mais importam na prática: a mesa abrir na última página, nenhum item existir em dois lugares, usar item em NPC funcionar e falha de rede nunca duplicar uma rolagem.
