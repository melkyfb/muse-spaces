# Método de Pareto para Estudos

## O que é

Espaço de estudos pelo princípio de Pareto: a partir de um tema, texto colado ou documento enviado, a IA extrai os 20% essenciais que entregam 80% do resultado e monta uma lição completa, com geração em etapas retomável, quiz com feedback, flashcards com repetição e biblioteca de lições salvas.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Método de Pareto para Estudos", persistente e em português, para estudar qualquer tema pelos 20% essenciais que entregam 80% do resultado. Princípio central: a lição ensina o núcleo que destrava o uso prático e declara explicitamente o que fica para depois — não é um resumo do tema inteiro, é a seleção do que importa primeiro.

Estrutura em 4 abas: Novo Estudo, Lição Atual, Prática Ativa e Biblioteca. Índice lateral recolhível no desktop; no celular, abas empilhadas e seções recolhíveis, sem overflow.

Novo Estudo:
- Três fontes de entrada: tema livre digitado, texto colado ou upload de documento (PDF, TXT, MD, DOCX) com extração de texto.
- Seletor de profundidade: Iniciante, Intermediário ou Avançado, calibrando vocabulário, pré-requisitos assumidos e densidade dos exemplos.
- A IA extrai os 20% essenciais da fonte e complementa com conhecimento externo atualizado quando a fonte é curta ou o tema é livre.

Geração em etapas (obrigatório):
- A lição é gerada em 6 etapas sequenciais salvas uma a uma no servidor, com barra de progresso mostrando a etapa atual: 1) os 20% vitais e por quê, 2) conceitos essenciais com exemplos práticos, 3) erros comuns e armadilhas, 4) o que deixar para depois (os 80%), 5) mídia e referências reais, 6) prática ativa (quiz, flashcards e checklist).
- Retry automático em falha de etapa e retomada de geração interrompida a partir da última etapa salva, sem refazer o que já foi gerado.
- Etapa travada por mais de 7 minutos é tratada como interrompida e retomável: banner de interrupção com botão Retomar direto, sem bloquear o botão das outras lições; lição em geração mostra "Gerando agora" com tempo decorrido e Ver progresso; watchdog de 8 minutos por chamada com retry automático sem duplicar a execução da etapa.

Lição Atual:
- Markdown renderizado com a estrutura: os 20% vitais e por que eles são os 20%, conceitos essenciais com exemplos práticos, erros comuns e armadilhas, o que deixar para depois, e referências reais.
- Mídia e referências só reais, encontradas por busca web: imagens ilustrativas, diagramas SVG/Mermaid, links de documentação oficial e vídeos reais do YouTube em cards com player embutido. Nunca inventar link, vídeo ou citação; se não houver fonte confiável, avisar claramente em vez de preencher com algo plausível.
- Blocos de código em fonte mono (JetBrains Mono), com linguagem indicada, destaque de sintaxe e botão copiar.
- Checklist de prática interativo com progresso salvo.
- "Explicar melhor este trecho" por bloco ou seção, abrindo painel lateral ou expansível sem perder a posição de leitura.

Prática Ativa (ligada à lição selecionada):
- Quiz com feedback imediato, explicação detalhada ao errar e registro de pontuação por tentativa.
- Botão "Gerar novas questões sobre meus erros", focado nos conceitos que o usuário errou.
- Flashcards clicáveis com animação de virar frente/verso, status Dominei/Revisar por cartão e filtro de pendentes de revisão.

Biblioteca:
- Busca e filtros por profundidade e status (Rascunho, Em andamento, Concluída).
- Progresso de leitura, histórico de quiz e "Continuar de onde parei" por lição.

Persistência e exportação:
- Servidor guarda fontes, lições, etapas geradas, progresso de leitura, checklist, histórico de quiz, status dos flashcards e tema visual.
- Exportar lição em PDF A4 via impressão (escondendo a interface do espaço) e baixar em .md.
- Backup JSON exportável/importável com validação, avisando que arquivos originais e ilustrações não entram no backup.

Visual e regras:
- Tema claro e escuro persistidos; escuro #0f1115, claro #ffffff, destaque #4f46e5; código em JetBrains Mono; responsivo.
- Tom didático, direto e pragmático: ensinar para usar, não para impressionar.
- Começar completamente vazio, sem lição de exemplo.
- Sem alert/confirm/prompt nativos; confirmações inline e avisos próprios.
```

Depois de criado, teste com um tema que você já domina e confira se os 20% escolhidos são os certos — é esse julgamento que separa o método de um resumo comum. Peça ajustes no chat até ficar do seu jeito. Os pontos que mais importam na prática: a geração nunca travar sem botão de retomar, nenhuma referência inventada e a seção "o que deixar para depois" ser honesta.
