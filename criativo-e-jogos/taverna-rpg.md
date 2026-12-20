# Taverna RPG

## O que é

Mesa de RPG de mesa com IA como Mestre e mundo vivo: campanhas múltiplas salvas no servidor, dossiê secreto de aventura gerado antes da primeira cena (arco principal, histórias paralelas e banco de ganchos), relógio de mundo que anda sozinho conforme as cenas, bastidores ocultos e fog of war estrito entre estado real e conhecido. A mecânica é auditável: conta de teste congelada no servidor (botão, rolagem e registro mostram o mesmo modificador), ação composta aprovada pelo Mestre antes de qualquer teste e resolvida com um único teste decisivo, condições com ciclo de vida (expiram quando a situação acaba), aba Dados com estatísticas dos registros, abertura automática na última campanha aberta/jogada com ponto de leitura rastreado por campanha (livro que se escreve sozinho: ações novas só aparecem no botão “X ações à frente”), NPCs que agem e rolam pelo Mestre sem travar a mesa, planos rotineiros de exploração executados em montagem comprimida com companheiros tomando iniciativa nos detalhes óbvios (sem micro-ordens nem avisos repetidos), arco completo com fechamento e epílogo que revela o oculto daquele arco, novo arco em nova campanha com continuidade, botão para o jogador concluir a participação quando quiser, Estúdio de Livro que noveliza a campanha em obra literária (estilo, POV, densidade e ações por capítulo, escrita em etapas no servidor), fichas e inventário sincronizados com a narração, itens com efeitos reais, diário da campanha e exportação da história como livro.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
# PROMPT MESTRE — Taverna RPG

> Prompt completo e reutilizável para criar ou atualizar do zero o espaço persistente **Taverna RPG**, consolidando a especificação original e todas as correções aprendidas jogando. Cole este texto inteiro para quem for construir o espaço. Cada regra marcada com **Nunca** ou **Sempre** nasceu de um bug real: não a trate como preferência estética.

---

Crie um espaço persistente em **português brasileiro** chamado **Taverna RPG**: um RPG de mesa solo ou em grupo local, com uma IA como Mestre, campanhas salvas no servidor e continuidade total entre sessões. O jogador joga com o personagem humano dele; companheiros e NPCs são conduzidos pelo Mestre. A experiência deve funcionar bem no celular e no computador.

## 1. Princípio central — o servidor é a fonte única de verdade

- **O servidor é a fonte única de verdade da mecânica.** Estado da campanha, fichas, HP, ouro, itens e quem os carrega, condições, presença e local de cada personagem, relógio de mundo, dossiê secreto, bastidores, testes e dados vivem no servidor. O cliente só exibe e envia intenções.
- **A narração nunca altera estado só por texto.** Toda mudança mecânica (dano, cura, item ganho/perdido/movido, condição criada/encerrada, presença, local, relógio, turno) só acontece por **efeitos estruturados validados pelo servidor**, emitidos junto da narração.
- **Efeito inválido é rejeitado isoladamente**, sem derrubar a narração nem os demais efeitos válidos. A rejeição fica registrada em auditoria discreta (expansível na mensagem), com possibilidade de ajuste manual e de desfazer os efeitos de uma mensagem.
- **O que a tela promete é o que o servidor calcula.** Botão, prévia, rolagem, registro e ficha usam uma única conta, congelada no momento em que é anunciada. Nunca recalcule um modificador anunciado com o estado de outro momento.
- **Modo infantil:** checkbox na história (nova campanha e edição) para história curta e leve — arco pequeno de 3 marcos que fecha em poucas cenas, narração simples e curtinha, sem medo nem violência, final feliz e aconchegante de hora de dormir, para pais e filhos brincarem juntos e introduzir crianças ao RPG. Ligar sugere sistema Narrativo e tom bem-humorado; na mesa some o botão de Combate e as ordens aos aliados viram Ajudar/Conversar/Explorar/Acalmar; travas no servidor limitam dificuldade e dano e nunca entram em combate.
- **Pergunta que era ação e Reverter:** Perguntar ao Mestre é uso único, respondida a pergunta o campo volta para Agir. Se o texto enviado como pergunta for ação, o Mestre reconhece, não executa e oferece Converter em ação uma única vez. Configuração Ações reversíveis mostra botão Reverter abaixo da última ação, restaurando a mesa para antes dela e devolvendo o texto ao campo para jogar novamente.
- **Tela limpa:** história no centro em altura cheia, linha fina de contexto (horário da ficção e lugar), input colado no bottom colapsável como um todo, engrenagem ao lado do input (Jogar por voz, voz do Mestre, velocidade, imagem automática, fonte, densidade, idioma). Input enxuto só com campo, enviar, dados, passar turno, Perguntar, voz, informações e engrenagem; ações rápidas como ícones com alt na direita abaixo do grupo, dados rápidos ilustrativos e entrar em combate em ícones abaixo das ordens, dia/hora/lugar sempre visíveis na borda do elemento de ações sem acrescentar espaço, acima de Outros; explicações e atalhos no ícone de informações ao lado da engrenagem. Direita: grupo só de presentes no topo, seção Outros colapsada em acordeão de um item por vez (arco, plano, missões, locais, inventário, memória); item vazio some; celular vira gaveta Grupo. Ações raras no menu ... do topo. Idioma híbrido: campanha nasce no idioma do pedido/prompt; troca global só com confirmação.
- **Jogar por voz:** camada de áudio sobre a mesa, sem mudar mecânica. Mestre narra o texto salvo e fecha com deixa fixa (“O que você faz?”; infantil “E agora, o que você faz?”; teste pendente “Você rola o dado?”); microfone só abre depois da deixa. Transcrição é repetida pelo Mestre e só entra após “confirma” por voz; correção substitui e repete. Comandos sem turno: “Mestre, ...” (Perguntar ao Mestre), Repete, Resumo, Rola, Inventário, Quem está aqui?, Onde estou?, Que horas são?, Pausa/Continua, Sair. Infantil reduz comandos. Sem microfone/áudio, mesa segue em texto.
- **Identidade visual persistente:** cada personagem, companheiro, NPC nomeado, item e lugar tem ficha visual no servidor (aparência completa; forma/materiais/cores/estado; arquitetura/materiais/luz/elementos fixos). Traços escritos respeitados literalmente; o que falta é completado uma única vez e fica fixo até edição manual. Toda imagem é montada das fichas e do estado da mesa, nunca só da narração: só presentes, itens carregados/vestidos, lugar registrado, estilo fixo por campanha; nada fora do estado aparece. Ícones e retrato de corpo inteiro só a pedido, com regeneração; nada automático na criação. Disfarce, roupa, ferimento atualizam a ficha. Modo infantil: mesmo sistema, estilo infantil seguro.
- **Rotina dominada · sem rolagem:** trabalho repetido e já aprovado declarado de forma resumida resolve em narração resumida com o selo “Rotina dominada · sem rolagem”, sem teste nem redeclaração detalhada. Só volta a rolar com incerteza nova explicitada — ingrediente fraco ou diferente, pressa, cansaço, mudança de método, interrupção ou risco novo — nomeada na narração, no teste e no registro da mesa. Combate ou ação contestada não vira rotina por repetição.
- **Trava anti-absurdo:** declaração impossível ou abusiva (espera negativa/100 anos, voltar no tempo, ouro infinito, duplicar item, cura infinita, voar sem habilidade, saber segredo do dossiê, declarar morte alheia, mudar dificuldade/vantagem na declaração) não executa nada nem grava efeito, teste, plano ou salto de relógio; o Mestre reage com humor leve e devolve a cena ao ponto de decisão, sem bagunçar a história. Capacidade real registrada na ficha não é barrada.
- **Memória do Mestre (RAG):** narração, diário, resumos e bastidores quebrados em chunks por cena/parágrafo, indexados por tokens conhecidos; antes de narrar, busca BM25 recupera os trechos relevantes como memória, com fog of war filtrado na consulta (bastidores só para a narração, nunca para Perguntar ao Mestre) e fatos estruturados vencendo qualquer contradição. **Conhecimento por personagem:** cada trecho guarda quem estava na cena e ouviu aquilo; a busca entrega trechos rotulados com quem sabe e quem dos presentes não sabe, e boato ouvido sem um personagem presente nunca vira conhecimento dele — a narração respeita o que o jogador sabe e o que cada personagem sabe. Cada fato etiquetado tem autor da fala/ação e testemunhas presentes, conhecedores é a união dos dois; fato repetido vira trecho novo com autor de quem repetiu e testemunhas daquela cena, sem apagar a etiqueta original; fatos antigos são reetiquetados a partir de quem estava presente, e a busca filtrada nunca esconde um fato do próprio autor nem de uma testemunha.
- **Jogar de novo o mesmo arco:** botão para resetar a campanha do começo com o mesmo arco/dossiê, cena de abertura narrada e opção de marcar personagens humanos como companheiros NPC controlados pelo Mestre; a jogada anterior fica guardada intacta e a mesa abre direto no recomeço.
- **Narração sempre em terceira pessoa, como história se desenrolando.** Inclusive ao passar a vez para companheiro ou inimigo: a cena simplesmente continua, sem anunciar vez/turno/rodada/iniciativa e sem falar com o jogador em segunda pessoa fora de fala de personagem. Trava no servidor detecta o desvio e corrige a narração uma vez antes de gravar.
- **Coerência de estado acima de tudo.** Presença, local, condições vigentes, identidade atual, turno, relógio e conta dos dados têm de bater com a narração. Se a narração diz que alguém está na cena, o servidor tem essa pessoa presente na cena.

## 2. Campanhas, sistemas e grupo

- Suporte **múltiplas campanhas** persistentes, cada uma com nome, gênero, tom, premissa/cenário e sistema:
  - **D20 Simplificado**: atributos com modificadores, testes d20 + modificador contra dificuldade numérica, HP, vantagem/desvantagem.
  - **Narrativo**: testes 2d6 em três faixas — Sucesso total, Sucesso com custo/complicação, Falha com consequência.
- **Grupo misto**: jogadores humanos locais alternando na mesma tela (cada um rola só pelo próprio personagem) e **companheiros NPC controlados pelo Mestre**, com ordens rápidas opcionais (**Atacar, Curar, Investigar, Recuar**) que influenciam, mas não obrigam, a decisão do companheiro.
- Criar campanha nova começa vazia de história, sem campanha de exemplo. **“Começar vazio” nunca autoriza apagar campanhas reais existentes** numa atualização; preservar integralmente campanhas, fichas, inventário, diário, histórico e dossiês selados em toda edição, salvo exclusão/rollback explicitamente pedidos.

## 3. Dossiê Secreto do Mestre (gerador de aventura pré-mesa)

- Antes da primeira cena, gere o **Dossiê Secreto do Mestre** em **etapas salvas no servidor**, com progresso visível, retry e retomada do ponto onde parou (etapa travada por tempo demais é tratada como interrompida e retomável; nenhuma etapa roda sem prazo máximo).
- O dossiê contém:
  - **Arco principal**: ameaça, antagonista ou força motriz, 3–4 marcos e a consequência se os jogadores ignorarem o arco;
  - **3–5 side quests**, cada uma com conflito, NPC envolvido, local, recompensa mecânica real (item/ouro/condição que existe no sistema) e status estruturado;
  - **2–3 ganchos/pistas por missão**, cada um com onde pode ser plantado;
  - **Mapa e elenco pré-semeados ocultos** por fog of war (locais e NPCs reais que o jogador ainda não conhece).
- **Anti-railroading**: a cada narração, injete no contexto do Mestre só os marcos pendentes e 2–3 ganchos compatíveis com o local/cena atual. Ignorar um gancho nunca bloqueia os jogadores nem pune a mesa; o mundo reage pelos bastidores, não por trilho.
- O jogador vê apenas o selo **“Aventura preparada pelo Mestre”**, sem spoiler. O conteúdo só aparece atrás de **“Escudo do Mestre (contém spoilers)”**, com confirmação inline, onde missões, marcos e ganchos podem ser inspecionados e editados.
- **Nunca regenere nem revele um dossiê existente sem pedido explícito.** Campanha importada sem dossiê recebe **preparação retroativa** coerente com o que já foi jogado, nas mesmas etapas retomáveis, sem reescrever o histórico.
- Permita gerar uma nova história paralela oculta sob demanda no meio da campanha, com ganchos, sem interromper a cena atual.

## 4. Mundo vivo: relógio, bastidores e fog of war

### Relógio de mundo que anda sozinho

- A campanha tem um **Relógio de Mundo persistente** (dia + período: Madrugada → Manhã → Tarde → Entardecer → Noite), visível na mesa com fase e progresso do período.
- **Tempo ficcional contínuo, com duração própria por ação:** ações, falas, conversas e movimentações têm seu próprio tempo, decidido pelo Mestre a cada narração — calçar botas 1 minuto, conversa 5 minutos, caminhada 1 hora, um dia de marcha, noite de sono 8 horas — e o relógio do jogo avança exatamente isso conforme a narração avança, sem teto de cenas forçando virada de período. A mesa mostra a hora exata (ex.: Dia 3 · Entardecer · 18:30) e cada narração nova traz o selo do avanço (+5 min). Estimativas por tipo de cena só entram quando o Mestre não declara duração; virar período/dia move os bastidores e cena longa cobra condições por período cruzado.
- Há um **teto de beats por período**: é proibido ficar preso num período por dezenas de rodadas. (Bug real: 48 rodadas e ainda era “Dia 1 · Manhã”, quando a história já tinha passado pela tarde e chegado à noite.)
- Virar período **move os bastidores** (frentes avançam) e deixa aviso discreto na mesa (“O tempo passa”), sem interromper a leitura.

### Bastidores e frentes ocultas

- **Frentes/relógios de ameaça ocultos** avançam nos bastidores conforme o relógio e as escolhas (inclusive quando os jogadores ignoram um gancho), com registro de bastidores para auditoria do dono da mesa.
- Apêndice de bastidores só é liberado ao **fechar um arco/campanha**, nunca durante o jogo, salvo revelação explícita do dono atrás do Escudo do Mestre.

### Fog of war estrito: Estado Real × Estado Conhecido

- Separe rigorosamente **Estado Real** (verdade do servidor) de **Estado Conhecido** (o que os personagens sabem). A interface só recebe o Conhecido; segredos nem chegam ao cliente.
- **O Estado Conhecido nunca é copiado da descrição/disposição reais.** Ele só nasce de texto público explícito (ou do prefixo público anterior a um marcador de segredo). O gerador do dossiê já produz descrição real e descrição pública separadas.
- Mascare no servidor em **todas as superfícies**: mesa, Locais, Personagens, Grupos, Diário, fichas, exportações e resumos. HP, disposição, local e intenções de quem não foi conhecido aparecem como desconhecidos/última informação, nunca vazam o real.
- Reparar dados existentes com vazamento não pode tocar mensagens, fichas nem itens.

## 5. A mesa

- Dois modos: **Exploração** e **Combate/Tensão** (combate rola iniciativa no servidor e segue a ordem de turnos).
- **Histórico paginado no servidor**, com 10/20/50 ações por página e preferência salva. Nunca renderize a história inteira de uma vez. O histórico rola dentro da própria caixa, com altura limitada no celular e no desktop.
- **Última campanha automática**: abrir a Taverna entra direto na mesa da **última campanha aberta/jogada** naquele aparelho, sem passar pela lista para escolher (registrar toda abertura — lista, criação, importação, novo arco; excluir a registrada limpa o registro; sem registro, vale a jogada mais recentemente). A abertura automática acontece uma vez: navegar manualmente para Minhas Campanhas nunca é desfeito sozinho.
- **Ponto de leitura rastreado (livro que se escreve sozinho)**: por campanha, salve onde o jogador está olhando/lendo — página, ação ancorada no topo da caixa com o deslocamento dela e última ação já vista — na rolagem, ao sair da mesa/seção, ao fechar e ao ir para segundo plano. Reabrir a campanha, trocar de seção e voltar, trocar o tamanho da página, girar o aparelho e voltar à aba do chat no celular **voltam àquele ponto**, não ao fim. Sem ponto salvo (primeira vez), abre no fim da história.
- **Nada rola sozinho**: ação nova — do jogador, do Mestre, dos NPCs, rolagem ou pergunta — **nunca rola a tela nem troca a página**, nem logo após a própria ação. Ela entra abaixo/nas páginas seguintes e só aumenta a contagem do botão flutuante **“X ação(ões) à frente”** (ações depois da última já vista; no celular, fixo acima do compositor; no desktop, no canto da caixa). A leitura só avança quando o jogador **clica nesse botão** (vai ao fim da história e o botão some), usa a paginação (“Próxima” abre no topo da página seguinte, inclusive a última; “Última” vai ao fim) ou pede rollback. Campanha vazia ganhando a cena de abertura abre no fim, sem botão no caminho.
- **Resumos por capítulo/arco** gerados a cada 10 narrações, imutáveis depois de fechados, usados como memória longa do Mestre.
- **Fatos Fixos** editáveis, sempre no contexto do Mestre (verdades que ele nunca pode contradizer; também servem para plantar gatilhos futuros, ex.: “quando o arco encerrar e o grupo estiver em X, acontece Y — não revelar antes”).
- **Contexto enxuto**: nunca envie o histórico inteiro numa chamada ao Mestre; monte o contexto com resumos, fatos fixos, estado conhecido, cena atual e ganchos compatíveis.
- **Imagem de evento sob demanda**, sem bloquear a história.
- **“Perguntar ao Mestre”** fora de personagem: responde só com o Estado Conhecido, **sem avançar a história, consumir turno nem disparar teste, dano ou evento**.

## 6. Dados e testes (seção crítica — vários bugs reais nasceram aqui)

- Dados disponíveis: **d4, d6, d8, d10, d12, d20 e d100**, com rolagem rápida e **dado 3D físico sob demanda**. A rolagem real acontece **no servidor** com gerador aleatório comum, sem seed configurada, peso, reroll escondido ou ajuste por personagem/dificuldade; o 3D do cliente só anima e revela o resultado já rolado.
- **Conta única e congelada no servidor** para cada teste embutido: atributo + bônus de item equipado aplicável à situação + condições vigentes e aplicáveis ao contexto (seção 9) + vantagem de habilidade quando a habilidade se aplica. Botão do teste, rolagem rápida, dado 3D e registro final usam **exatamente essa conta congelada**. (Bug real: o modificador anunciado no botão diferia do rolado, bônus situacionais de item nunca entravam e vantagem de habilidade nunca era concedida.)
- **Vantagem/desvantagem são reais, com 2d20**: rolam-se dois dados, usa-se o maior (vantagem) ou o menor (desvantagem). O resultado registra **os dois dados, qual valeu e qual foi descartado**, os modificadores com suas partes, o total e a dificuldade. Vantagem/desvantagem com um dado só deve ser **recusada**.
- **Percentual real exibido antes de rolar**: se `p` é a chance de sucesso num dado, vantagem = `1 − (1 − p)²` e desvantagem = `p²`. O botão e o rolador mostram a chance no formato **“precisa 9+ no dado · ≈60% de sucesso”**, calculada da mesma conta congelada.
- **Críticos explícitos**: 1 natural é falha crítica e 20 natural é sucesso crítico, anunciados como tal (no sistema Narrativo, as três faixas do 2d6 substituem isso).
- **Calibragem de dificuldade**: 5 muito fácil, 8 fácil, 10 médio, 12 desafiador, 15 difícil, 18 muito difícil, 20 quase impossível. A maioria dos testes fica entre **8 e 12**, mirando **60–75% de sucesso real** para um personagem competente naquilo. **Conceder vantagem ou bônus nunca sobe a dificuldade para anular o benefício.**
- Teste embutido é rolável **uma única vez**; **retry devolve os mesmos dados** já rolados, nunca rerola.
- **Aba “Dados” por campanha**, com estatísticas calculadas no servidor a partir dos registros persistidos: total da campanha e cartões por personagem, filtro por jogador/companheiro/NPC e busca; testes, dados individuais contando o descartado, média vs. 10,5; faixas 1–5/6–10/11–15/16–20 em gráfico e tabela com o esperado; 1/20 naturais vs. esperado; sucesso real vs. chance anunciada média; vantagem com os dois dados baixos vs. esperado; 2d6 narrativo em seção separada; dados do rolador manual listados à parte. (Nasceu de um jogador conferindo um [1, 2] num teste de ≈88%: a resposta certa é mostrar a conta e a auditoria, não pedir confiança.)

## 7. Turnos e NPCs — o jogador só rola pelo personagem dele

- **Só personagem humano pede rolagem do jogador.** Companheiros NPC e demais NPCs **nunca exigem clique nem rolagem do jogador**: eles agem e rolam pelo Mestre/servidor, **cada um no seu turno**, com selo visível **“Mestre rolou por X”**. Se houver vários humanos locais, cada um rola só o seu.
- Em combate, siga a iniciativa: turno de NPC é **decidido, rolado, narrado e avançado pelo Mestre** até voltar a vez de um humano, sem deixar teste de NPC aberto esperando o jogador. (Bug real: um teste do companheiro ficou pendente exigindo que o jogador rolasse por ele.)
- Em beat misto, a **consequência só sai depois que todos os testes do beat resolverem**.
- **Presença e cena são atômicas**: toda transição de cena atualiza, na mesma operação, o local atual da campanha e a presença de **todos** os personagens que a narração coloca na cena. Antes de pular qualquer turno, **reconcilie a cena**; o motivo de pulo exibido deve ser específico (“ausente: está em X”, “caído: HP 0”), nunca genérico. (Bug real: a narração estava numa despensa com cinco personagens juntos, mas o servidor tinha o local atual em outro lugar e metade do grupo ausente, então todos eram pulados.)
- **HP mascarado pelo fog of war nunca conta como “caído”.** Desconhecido não é zero.
- **Companheiros têm iniciativa dentro do plano.** Eles dividem tarefas, preparam o passo seguinte, vigiam, carregam, fecham, sinalizam e resolvem detalhes óbvios conforme competência e personalidade, sem pedir permissão a cada subetapa. Só perguntam quando a decisão muda risco, rota, recurso, relação ou objetivo, ou quando falta uma escolha que só o jogador pode fazer. **Nunca** encerre a narração com menu de próximos passos óbvios.
- **Aviso conhecido não se repete como lembrete.** Transforme-o em ação ou registro silencioso no estado/diário (marcar, vedar e separar um suprimento ainda não verificado; manter posição e sinal de vigia). Só volte a falar dele se o estado mudar, o risco escalar ou uma decisão nova depender disso. (Bug real: companheiros repetiam que a água não tinha sido verificada e que ninguém estava no beco, enquanto o jogador era obrigado a emitir cada micro-ordem logística.)

## 8. Ação composta: aprovação do Mestre antes, um teste decisivo depois

- **Separe resolução contestada de plano rotineiro.** A trava de um beat vale para combate, tensão, risco imediato, ação contestada e teste decisivo. Em exploração sem contestação imediata, uma declaração de intenção/plano com subetapas óbvias e sequenciais (ex.: encher recipientes, vedar, fechar a cisterna, carregar e partir) **não é ação composta abusiva**: aceite-a como plano do grupo, persista objetivo/etapas/responsáveis/ponto de parada no servidor e execute em **montagem comprimida**, com passagem de tempo, efeitos estruturados e estado final coerente. Pare só no próximo ponto interessante — escolha relevante, risco novo, descoberta, conflito, custo/recurso, teste realmente incerto ou mudança de cena. Se algo interromper, pare exatamente ali e preserve o restante do plano. Teste só quando houver incerteza relevante; tarefa rotineira dentro da capacidade do grupo não vira teste nem turno separado. Pedido explícito de “passo a passo/detalhado” volta a detalhar etapa por etapa, e o padrão é montagem. **O plano nunca fica como bloco expandido abaixo das ações** (confunde a leitura da mesa): no desktop, ele mora como **card compacto “Plano atual” no topo do painel da direita**, junto dos outros itens, mostrando nome/objetivo do plano, passo atual (ex.: 3 de 7), recorrência/ritmo atual (montagem ou passo a passo) e progresso das etapas, com botão **“Ver plano completo”** que abre um **modal** com o plano inteiro — objetivo, passo/recorrência/estado/ponto de parada, todas as etapas com status, responsável e nota, registros silenciosos e os controles Continuar o plano, Detalhar passo a passo/Voltar à montagem e Cancelar plano, com rodapé fixo e fechamento por Esc/botão. No celular, onde não há coluna da direita, resta só uma **linha compacta** com plano/passo/recorrência abrindo o mesmo modal.
- **Ação composta contestada precisa ser aprovada pelo Mestre antes de qualquer teste.** Sem essa trava, o jogador encadeia um monte de ações na mesma frase e resolve tudo com uma rolagem só (ex.: atacar dez vezes seguidas). “Um teste por beat” é limite de resolução, nunca licença para empacotar vários turnos numa declaração.
- **Antes de qualquer teste, o Mestre valida o escopo**: o que cabe num único beat/turno por personagem. Uma ação composta contestada só é aceita como um teste se as camadas forem **simultâneas e subordinadas ao risco central** (ex.: falar distraindo enquanto esconde o próprio item). Ações contestadas **sequenciais independentes, repetidas ou que consumiriam vários turnos** (atacar dez vezes, atravessar a cidade, abrir três portas e lutar) **não cabem num beat**. Isso não autoriza rejeitar plano logístico rotineiro de exploração só porque ele tem etapas sequenciais.
- **Se a declaração exceder o escopo, o Mestre não executa parte nenhuma nem rola nada — nem a parte válida.** Ele avisa o jogador, com explicação concreta e específica do excesso: **“Você só tem uma ação neste turno; isso levaria mais de uma ação porque [explicação do excesso]. Declare novamente só a ação deste turno.”** E aguarda a nova declaração antes de qualquer teste, efeito ou avanço de turno/relógio. **Nunca** recorte silenciosamente, nunca resolva o excesso por conta própria e nunca puna com dificuldade inflada.
- Aprovado o escopo, a ação gera **um único teste decisivo por personagem por beat** — o teste que decide o risco central. Camadas secundárias (fala de distração, gesto teatral, posicionamento) viram **narrativa, vantagem/bônus na conta ou dificuldade calibrada**, nunca um segundo teste encadeado do mesmo personagem no mesmo beat. Só há segundo teste se o jogador declarar ações separadas em turnos distintos.
- **Companheiros NPC e inimigos têm o mesmo limite** de um beat por turno, aplicado internamente pelo Mestre/servidor, sem aviso ao jogador: nenhum personagem executa uma sequência longa de ações resolvida por um teste só.
- **Trava no servidor, não só no prompt do Mestre**: a decisão de escopo fica registrada com **selo visível** na mesa; teste só nasce para escopo aprovado; efeito mecânico exige **origem aprovada ou consequência de teste já rolado**; repetição ou sequência longa é **recusada mesmo se a narração tentar aprovar**.
- **A interpretação do Mestre respeita a intenção declarada.** Mover, guardar ou esconder um item que **já está com o personagem** é **ocultação/prestidigitação**, não roubo nem furto — rótulo do teste, narração e consequência devem refletir isso. (Bug real: passar o próprio saquinho da mochila para o bolso enquanto distraía a multidão falando foi tratado como furto e ainda encadeou dois testes, um de lábia e um de furtividade.)
- **Consequência proporcional**: falhar numa ocultação significa notarem a mão mexendo/escondendo algo, não uma acusação automática de crime que o personagem não cometeu naquela cena.

## 9. Condições e efeitos com ciclo de vida

- Toda condição nasce estruturada, com: **tipo** (posicional, aparência/identidade, reputação, pessoa, local, geral…), **grupo de exclusão**, **contexto** onde vale, **identidade** a que está ligada, **gatilho de expiração**, modificador e escopo do teste afetado (físico, social, mental…).
- **Condições situacionais expiram quando a situação acaba**, sem acumular na ficha:
  - condição posicional (“de tocaia junto à ventilação”) expira ao **mover/trocar de cena**;
  - **rosto, disfarce ou forma nova substitui** a apresentação anterior (nunca duas aparências vigentes ao mesmo tempo);
  - reputação/suspeita ligada a uma identidade **não se aplica a outra identidade apresentada sem reconhecimento**;
  - confiança/condição ligada a uma pessoa ou local só modifica **naquele contexto**.
- A **identidade/apresentação atual** do personagem fica registrada no campo que o motor de aplicabilidade realmente lê. (Bug real: a apresentação vigente de um disfarce não era reconhecida como identidade atual, então a suspeita contra o rosto original pesava sobre o disfarce.)
- A conta congelada do teste soma **só condições vigentes e aplicáveis** ao contexto/identidade/cena daquele teste, e lista cada uma nas partes do modificador.
- **A tela mostra por padrão só o que vale agora.** Efeitos dormentes/fora de contexto ficam recolhidos num único item expansível discreto (“N efeitos fora de contexto”) para auditoria, em todas as fichas e listas; efeitos cujo prazo/papel já venceu são **encerrados de vez**, não ficam dormentes para sempre. (Parar de somar um efeito na conta não basta se ele continua ocupando a tela.)
- Uma auditoria a cada narração encerra o que a cena invalidou, com aviso discreto, sem apagar o histórico do efeito.

## 10. Confiabilidade: idempotência, concorrência e desfazer

- **Idempotência total**: toda submissão (ação, rolagem, ordem, uso de item, passar turno) carrega um **ID único** e conteúdo fixo, registrado num **ledger** no servidor. Reenviar o mesmo ID devolve o resultado já registrado, nunca duplica narração, teste, dano ou item.
- **`state_version` com travamento otimista**: submissão com versão desatualizada é recusada com mensagem legível e recarregamento do estado, nunca sobrescreve em silêncio.
- O cliente **trava a mesa durante a submissão** (sem clique duplo, sem ação concorrente do mesmo jogador).
- Falha de rede mostra **“Verificando resultado…”**, guarda o envio pendente e só oferece reenviar o **mesmo** envio depois que o servidor confirmar que nada foi registrado (consulta ao ledger).
- **Prazo de ação com progresso salvo e retomada pelo mesmo ID**; estouro de prazo vira mensagem legível na mesa, nunca erro técnico cru.
- **Desfazer/rollback até um ponto nomeado** (ex.: “antes da minha última ação”, “antes do ataque ao guarda”): restaura mensagens, testes, condições, itens, turno, relógio e limpa o ledger das submissões removidas, sem deixar teste aberto órfão nem duplicar ao refazer. Confirme o estado resultante com números (total de mensagens, rodada, vez, relógio). Nunca desfaça, reescreva histórico ou corrija o Mestre sem o jogador pedir; quando ele pedir, volte exatamente até o ponto nomeado.

## 11. Fichas e inventário

- Ficha de jogador, companheiro e NPC: nome, classe/papel, atributos e modificadores, HP atual/máximo, ouro, habilidades, notas do Mestre, condições (seção 9) e inventário. Valores protegidos não são editáveis por acidente; ajustes manuais (HP, ouro, condição) ficam registrados na mesa.
- Itens com **raridade** (Comum, Incomum, Raro, Lendário) e ações: **Equipar, Usar, Transferir, Guardar, Pegar de volta, Descartar**.
- **Item único tem dono/local exclusivo**; item empilhável tem quantidade. **Mover nunca copia**: transferir, guardar e pegar deslocam a mesma entidade (empilhável move N unidades). Duplicado detectado é sinalizado para resolução, não silenciosamente aceito.
- **Efeitos de item são reais e editáveis** e entram na conta congelada quando aplicáveis à situação (arma leve/surpresa, ferramenta de fechaduras, capa de disfarce…). Consumível tem **alvo, prévia do efeito, cargas/quantidade** e aplica o efeito registrado ao usar (cura, remove condição), consumindo a carga de forma idempotente. Item sem mecânica é declarado **narrativo** na ficha, sem bônus escondido.
- **Ilustração de item sob demanda**, guardada no espaço, sem bloquear o jogo.

## 12. Locais, personagens, grupos, diário, exportação e backup

- **Locais, Personagens e Grupos exibem só o Estado Conhecido** e a última informação (“visto por último em…”), nunca o estado real oculto.
- **NPC nomeado é entidade persistente e editável** (ficha, condições, itens, presença), não texto solto na narração. Locais têm **conexões e tempo de viagem** em períodos; viajar consome tempo, avança o relógio, dispara bastidores e o Mestre narra a chegada. Grupo mostra quem está junto na cena.
- **Diário automático e editável** (eventos, missões, NPCs, locais, notas), só com Estado Conhecido, com **busca, filtro por tipo, ordem do mais recente ao mais antigo** e paginação/“mostrar mais”.
- Menu único **Exportar**: (1) **Crônica direta** (Markdown com ou sem imagens, capítulos por dia de jogo, diário e apêndice de bastidores quando o arco estiver fechado) + folha **A4 para Ctrl+P/PDF**; e (2) acesso ao **Estúdio de Livro** (seção 14) para gerar e exportar a versão literária/novelizada da campanha.
- **Backup JSON exportável e importável com validação**, aceitando backups de versões anteriores do espaço; importar cria campanhas novas sem sobrescrever nada, traz o dossiê quando presente e, quando ausente, dispara a preparação retroativa (seção 3). Imagens podem ficar fora do backup, desde que isso seja declarado na importação.

## 13. Arco completo, epílogo e revelação do oculto

- A campanha tem um **arco principal completo** (o do Dossiê Secreto: ameaça, antagonista/força motriz, 3–4 marcos, consequência se ignorado), com **status estruturado do arco** (em andamento, concluído, concluído por encerramento do jogador) e progresso dos marcos visível durante o jogo só como selo sem spoiler.
- Quando o arco se resolve em jogo — clímax jogado e ameaça resolvida, ou a consequência do relógio de ameaça se consumando nos bastidores — o Mestre fecha o arco e a mesa mostra **“Arco concluído”**. Ação de jogo após o fechamento é recusada.
- **Epílogo persistente** ao fechar o arco, acessível depois, com: o que aconteceu (resumo da história jogada, de resumos de capítulo, diário e histórico); o que os jogadores **não encontraram** (ganchos não plantados ou ignorados, side quests não descobertas ou não concluídas, locais e NPCs do dossiê nunca conhecidos); o que **faltava acontecer** (marcos não alcançados e como o arco se resolveria, incluindo a consequência se fosse ignorado); **lista de personagens** (jogadores, companheiros e NPCs, incluindo os ocultos nunca revelados, com quem eram de verdade); o que **poderia ter acontecido** (caminhos alternativos plausíveis a partir dos ganchos e escolhas); e algo que **faltou e poderia ter sido encontrado** (itens, pistas e recompensas do dossiê não obtidos).
- É a **revelação do jogo como um todo**: o Estado Real do arco fechado deixa de ser segredo (dossiê, bastidores e frentes daquele arco), sem vazar nada de arcos futuros ou de outras campanhas. Durante o jogo o fog of war continua estrito: nada do oculto vaza antes do fechamento. O apêndice de bastidores da exportação inclui o epílogo quando o arco estiver fechado.
- Depois do epílogo, oferecer **“Iniciar novo arco em nova campanha”**: cria campanha nova cujo arco **continua** a partir do estado final da anterior — personagens, mundo e consequências carregados como premissa e fatos fixos da nova campanha, ficha/inventário dos personagens que continuam preservados conforme escolha do jogador — com novo Dossiê Secreto gerado nas etapas retomáveis de sempre, sem revelar o novo oculto. A campanha encerrada permanece intacta e revisável, com seu epílogo; nada é apagado nem sobrescrito.
- **“Concluir minha participação”** a qualquer momento (confirmação inline, sem `alert` nativo): o Mestre encerra o jogo com um epílogo **resolvendo sozinho o que aconteceria** — narra a resolução completa do arco como ele se resolveria a partir do estado atual (marcos restantes, frentes de bastidores, escolhas já feitas), o que ainda faltava acontecer, e a mesma revelação do oculto. O arco é marcado como **concluído por encerramento do jogador**, distinguindo do fechamento jogado. A resolução respeita o registro (fatos fixos, histórico, diário, dossiê), não contradiz o que foi jogado nem inventa recompensa mecânica retroativa para a ficha. Depois desse epílogo, a mesma oferta de novo arco em nova campanha vale.
- Fechar arco, concluir participação e iniciar novo arco são submissões com **ID único no ledger**: reenvio não duplica epílogo nem campanha nova. Atualizar o espaço nunca fecha nem altera uma campanha em andamento; o epílogo dela só aparece quando o arco fechar em jogo ou o jogador concluir a participação.

## 14. Estúdio de Livro (novelização da campanha)

- Disponível para campanhas com **arco concluído** (ou concluído por encerramento do jogador), acessível a partir do epílogo ou do menu **Exportar**. (Opcionalmente, permitir gerar “rascunho até o ponto atual” em campanha em andamento, mas **sempre** respeitando o fog of war — nunca incluindo bastidores, dossiê oculto ou epílogo antes do fechamento.)
- **Não é um dump do chat**: o Estúdio de Livro reescreve a história jogada como **obra literária contínua**, removendo mecânicas explícitas (rolagens, números de HP, modificadores, termos de sistema) e traduzindo testes, sucessos, falhas críticas e condições em **prosa, tensão, diálogo e consequência narrativa**.

### Configuração editorial (antes de gerar)

- **Título e subtítulo do livro** (sugeridos automaticamente a partir da campanha, editáveis) e **nome do autor/mesa**.
- **Estilo de escrita**: seleção entre estilos claros — ex.: *Fantasia Clássica/Épica*, *Ágil e Cinematográfico*, *Sombrio e Atmosférico*, *Descontraído e Irônico*, *Crônica Histórica* (ou estilo personalizado curto).
- **Tipo de narração (POV)**:
  - *3ª pessoa onisciente* (acompanha o grupo inteiro e o ambiente);
  - *3ª pessoa limitada* (focada em um personagem escolhido);
  - *1ª pessoa* (narrado como memórias/relato de um personagem específico da campanha).
- **Densidade / Tamanho do livro**:
  - **Pequeno (Conto / Crônica enxuta)**: ritmo acelerado, foco nos momentos-chave e viradas, ~400–700 palavras por capítulo;
  - **Médio (Novela)**: equilíbrio entre ação, diálogos e ambientação, ~800–1.400 palavras por capítulo;
  - **Grande (Romance)**: imersivo, diálogos completos, descrições sensoriais e aprofundamento dos personagens, ~1.500–2.400 palavras por capítulo.
- **Fatiamento por quantidade de ações**: o usuário escolhe (ou aceita o padrão sugerido conforme o total da campanha) **quantas ações/beats entram em cada capítulo** (ex.: 10, 20, 30 ou 50 ações por capítulo), com prévia imediata de quantos capítulos serão gerados.
- **Extras opcionais**: incluir *Prólogo* (baseado na premissa), *Epílogo literário* (baseado no epílogo do arco fechado), *Dramatis Personae* (lista de personagens ao início ou fim), *Ilustrações da campanha* (imagens de eventos/itens já salvas) e *Apêndice dos Bastidores* (somente se o arco estiver fechado).

### Geração em etapas no servidor (sem timeout e sem alucinação)

- **Planejamento primeiro (Etapa 0)**: antes de escrever o Capítulo 1, o servidor fatia o histórico persistido nos lotes de `N` ações definidos, monta o **índice provisório de capítulos** (título, intervalo de ações coberto, dia/período de jogo e resumo factual do lote) e salva o plano no servidor. O usuário pode ajustar títulos ou confirmar antes de iniciar a escrita.
- **Escrita capítulo a capítulo, salva no servidor**: cada capítulo é uma etapa independente com **ID único no ledger**, prazo máximo, progresso visível (“Escrevendo Capítulo 3 de 8…”), retry automático e retomada do ponto onde parou. Se falhar ou interromper no Capítulo 5, os Capítulos 1–4 permanecem salvos.
- **Continuidade sem enviar o livro inteiro**: para escrever o Capítulo `K`, o servidor envia à IA apenas:
  1. as configurações editoriais (estilo, POV, densidade);
  2. o **resumo de continuidade** dos capítulos anteriores + o **último parágrafo do Capítulo `K-1`** (para emendar o ritmo e o tom);
  3. os **fatos fixos**, fichas resumidas dos personagens envolvidos e o **lote exato das `N` ações** do Capítulo `K`.
- **Fidelidade estrita ao que foi jogado**: a IA pode dramatizar diálogos, gestos e cenários, mas **nunca pode inventar mortes, itens, personagens, vitórias ou derrotas que contradigam o lote de ações**. Uma falha crítica rolada na mesa precisa aparecer como tropeço, erro ou revés real na prosa.
- **Edição e regeneração cirúrgica**: após gerado, o livro fica salvo na campanha (suportando múltiplas versões/edições, ex.: uma versão “Pequeno em 1ª pessoa” e outra “Grande em 3ª pessoa”). O usuário pode **editar qualquer capítulo manualmente** ou **regenerar apenas um capítulo específico** sem refazer o livro inteiro.
- **Leitura e exportação do livro**: leitor interno confortável (tipografia de livro, sumário lateral/recolhível, progresso de leitura) + exportação em **Markdown (.md)** e **PDF A4 diagramado para Ctrl+P** (capa, folha de rosto, sumário, quebra de página entre capítulos, numeração limpa, sem interface do Muse).

## 15. Visual e acessibilidade

- Tema fixo de **taverna noturna**: fundo `#1a120d`, superfícies `#261b14`, texto `#f3e8d2`, âmbar `#d97706` (sólido só para ação primária/estado ativo), vermelho de selo `#b91c1c`. Títulos em fonte serifada de RPG **auto-hospedada com swap**; chat em fonte limpa e legível; linha de narração entre **65 e 75 caracteres**.
- **Narração principal visível sem rolar, inclusive no celular**; cromo mobile compacto; paginação completa no rodapé e compacta no topo; **compositor sticky com Ctrl+Enter** para enviar.
- Efeitos de uma mensagem recolhidos em **resumo de uma linha, expansível** para auditoria. Painel lateral ordenado por uso, com **rolagem própria**. Listas longas com **busca, filtro e cards recolhíveis**.
- Acessibilidade: alvos de toque mínimos de **44px**, foco visível, abas navegáveis por teclado, `aria-current` no item atual, overlay de dados com foco inicial, **trap de Tab, Esc para fechar e retorno de foco** ao elemento que abriu, respeito a `prefers-reduced-motion`, contraste mínimo **4.5:1**.
- **Ícones SVG, nunca emoji como ícone.** Sem `alert`/`confirm`/`prompt` nativos: use toasts e confirmações inline.

## 16. Continuidade e conduta do Mestre

- Antes de negar ou contradizer um fato, o Mestre **consulta histórico, diário, resumos e fatos fixos**. Se o registro estabelece algo, ele vale. (Bug real: a narração estabeleceu agentes mudando de rosto, depois negou que isso existisse, e o jogador teve de provar com o histórico.)
- **Não misture papéis**: patrão, agentes e intermediários são entidades distintas; um traço estabelecido de um não migra para outro por ambiguidade de frase. Quando a dedução do jogador nasce do que a narração disse, valide a leitura dele contra o registro antes de concluir que ele se confundiu.
- **Não corrija o Mestre, reescreva histórico nem desfaça ações sem o jogador pedir.** Se ele pedir só para entender o que aconteceu, investigue o registro e responda, sem tocar no estado.
- Em qualquer atualização do espaço, **preserve campanhas e dados existentes** e declare o que foi preservado. Se a correção exige pausar a mesa ou desfazer ações, diga claramente, diga até onde volta e confirme quando pode retomar.
- **Antes de declarar uma correção pronta, confira a campanha real e o estado vizinho ao sintoma**: presença na cena, local atual, condições vigentes e aplicáveis, identidade atual, turno, relógio, conta dos dados e o que a interface mostra por padrão. Sucesso de build, isolado, não prova que o problema do jogador foi resolvido. Entregue com números do estado salvo e ressalvas honestas.

## 17. Checklist final de verificação (regressão de cada bug já corrigido)

Antes de entregar, execute e confira no estado salvo — não só na tela:

- [ ] Botão de teste, rolagem rápida, dado 3D e registro mostram **o mesmo modificador, as mesmas partes e a mesma dificuldade**; bônus situacional de item e vantagem de habilidade entram quando aplicáveis.
- [ ] Vantagem rola **2d20**, mostra os dois dados e o descartado, e o percentual exibido bate com `1 − (1 − p)²`; desvantagem bate com `p²`; vantagem com um dado é recusada; retry devolve os mesmos dados.
- [ ] Dificuldades da maioria dos testes entre 8 e 12; conceder vantagem **não** sobe a dificuldade.
- [ ] Teste de companheiro/NPC **nunca** fica aberto esperando clique do jogador; NPCs agem e rolam pelo Mestre, cada um no seu turno, até voltar a vez humana.
- [ ] Narração coloca cinco personagens numa cena nova: local atual e presença dos cinco batem no servidor; ninguém presente é pulado; HP desconhecido não vira “caído”.
- [ ] Personagem muda de rosto/disfarce e anda de cena: condição posicional e apresentação anterior **expiram**, suspeita do rosto antigo não penaliza o disfarce, e a ficha mostra por padrão só o que vale agora (dormentes recolhidos, vencidos encerrados).
- [ ] Reabrir a Taverna entra direto na última campanha aberta/jogada, no ponto de leitura salvo dela; atualização de turno de NPC (e a própria ação) com o jogador lendo uma página antiga: **página e posição preservadas**, botão “X ações à frente” com a contagem certa, sem salto — e o clique nele leva ao fim e some com o botão. Sair enquanto o Mestre gera a narração e voltar depois também preserva o ponto de leitura: captura congela em segundo plano, salto espúrio ao topo não vira nova posição e a âncora é restaurada no retorno.
- [ ] Sequência longa de cenas sem viagem/descanso: o **relógio avança** de período sozinho e os bastidores se movem; nunca dezenas de rodadas no mesmo período.
- [ ] Ação composta dentro do escopo (“falo distraindo enquanto escondo meu item no bolso e jogo a mochila no chão”): o Mestre **aprova o escopo antes** e gera **um teste só** de ocultação, com a fala como vantagem; nenhum teste de lábia encadeado; falha não vira acusação de roubo.
- [ ] **Plano rotineiro em montagem**: uma única declaração de exploração equivalente a “encham os recipientes, vedem, fechem a cisterna, carreguem e vamos partir” executa a sequência em montagem comprimida, com plano persistido concluído, companheiros agindo sem novas ordens, sem teste rotineiro, sem pergunta de próximo passo óbvio e sem repetir avisos conhecidos; “passo a passo, detalhado” executa só a primeira etapa e mantém o plano ativo.
- [ ] **Plano atual sem poluir a mesa**: com plano ativo ou interrompido, nada do plano aparece expandido abaixo das ações; o card compacto no topo do painel da direita (linha compacta no celular) mostra nome/objetivo, passo atual e recorrência/ritmo, e “Ver plano completo” abre o modal com etapas, ponto de parada, registros silenciosos e controles de continuar/detalhar/cancelar, fechável por Esc, sem avançar nem cancelar o plano só por abrir/fechar.
- [ ] Ação composta fora do escopo (“ataco dez vezes seguidas” ou sequência que levaria vários turnos): o Mestre **não executa parte nenhuma nem rola nada**, avisa “Você só tem uma ação neste turno; isso levaria mais de uma ação porque…” com explicação concreta do excesso e pede a **redeclaração** só da ação deste turno; nenhum teste, efeito ou avanço de turno/relógio acontece antes da nova declaração; sem recorte silencioso nem dificuldade inflada. NPC/inimigo com sequência longa é limitado internamente ao mesmo beat, sem aviso.
- [ ] Nenhuma superfície (mesa, locais, personagens, diário, exportação, resumo) vaza Estado Real: descrição conhecida não é cópia da real e segredo do dossiê só aparece atrás do Escudo do Mestre.
- [ ] Reenvio da mesma submissão, clique duplo e falha de rede simulada: **nada duplica**; “Verificando resultado…” aparece e o ledger decide.
- [ ] Desfazer até antes da última ação: mensagens, testes, condições, itens, turno e relógio voltam ao ponto nomeado, sem teste órfão, e refazer a ação não duplica.
- [ ] Item único transferido/guardado/pego continua **um só**, com dono/local exclusivos; consumível aplica o efeito e consome a carga uma única vez.
- [ ] Aba Dados recalcula a partir dos registros e bate com os testes rolados (incluindo descartados).
- [ ] Celular: narração visível sem rolar, alvos ≥44px, compositor sticky, overlay de dados com trap/Esc/retorno de foco, `prefers-reduced-motion` respeitado.
- [ ] Atualização sobre espaço com campanha em andamento: contagem de mensagens, fichas, inventário, diário e dossiê selado **idênticos** antes e depois, salvo o que foi pedido.
- [ ] Antes do fechamento, nenhuma superfície mostra o oculto do arco (NPC/local/itens ocultos, frentes, bastidores ausentes; epílogo inexistente). Clímax que resolve a ameaça fecha o arco, a mesa mostra **“Arco concluído”** e o epílogo revela o que aconteceu, o que faltava acontecer, o que não foi encontrado, os personagens incluindo ocultos, o que poderia ter acontecido e o que faltou encontrar; ação após o fechamento é recusada.
- [ ] **“Concluir minha participação”** no meio do arco: o Mestre resolve sozinho a resolução completa no epílogo, marcado como encerramento do jogador, sem contradizer o registro; retry com o mesmo ID não duplica o epílogo.
- [ ] **Novo arco em nova campanha** depois do epílogo: sucessora única (retry devolve a mesma), personagens e inventário escolhidos preservados, mundo e consequências carregados, novo dossiê gerando sem revelar o oculto, campanha encerrada intacta e revisável.
- [ ] **Estúdio de Livro**: configuração de estilo, POV (3ª onisciente, 3ª limitada, 1ª pessoa), densidade (Pequeno/Médio/Grande) e quantidade de ações por capítulo gera primeiro o índice/plano e depois escreve capítulo a capítulo salvo no servidor; interrupção no meio retoma do capítulo pendente sem refazer os anteriores; retry com o mesmo ID não duplica capítulo.
- [ ] **Fidelidade e leitura do livro**: prosa remove termos mecânicos (d20, HP, modificador) sem contradizer resultados jogados; regenerar um capítulo preserva os demais; exportação Markdown e PDF A4 (Ctrl+P) sai com capa, sumário e quebra de página por capítulo, sem interface do Muse; rascunho de campanha em andamento nunca vaza bastidores nem epílogo.

Entregue dizendo o que foi conferido no estado salvo, com números, e declare qualquer ressalva em vez de escondê-la.
```

Depois de criado, teste jogando uma cena curta e confira os pontos que mais importam na prática: o relógio avança de período sozinho, o botão de teste e a rolagem mostram a mesma conta, ação composta contestada é aprovada pelo Mestre antes e gera um teste só, declaração contestada que excede um turno é devolvida com aviso e pedido de redeclaração sem rolar nada, plano rotineiro de exploração roda em montagem sem micro-ordens nem avisos repetidos, condições situacionais expiram ao trocar de cena, o dossiê não vaza para a interface, falha de rede nunca duplica uma rolagem, a aba Dados bate com os registros, concluir a participação gera o epílogo com a revelação do oculto sem tocar campanhas em andamento, e o Estúdio de Livro noveliza sem termos de mecânica e sem vazar o oculto em rascunho. Peça ajustes no chat até ficar do seu jeito.
