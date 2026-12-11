# Humanização de Texto

## O que é

Reescreve textos com cara de IA para soarem humanos: tons configuráveis, upload de .txt, chunking de textos longos, contador de clichês e histórico salvo das humanizações.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Humanização de Texto", rodando tudo dentro do Muse: a IA que reescreve é a do Muse (sem Ollama/LM Studio nem endpoint local) e cada humanização concluída fica salva no histórico do espaço.

Interface:
- Limpa, minimalista, focada em produtividade (estilo editorial/Notion ou Linear), com dark mode.
- Duas colunas no desktop, empilhado no celular.
- Esquerda (entrada): textarea ampla, zona de arrastar-e-soltar e botão de upload de arquivos .txt (o conteúdo preenche a área e o nome original do arquivo é guardado). Controles de tom: Natural/Cotidiano, Profissional/Direto, Acadêmico Fluido e Narrativo.
- Direita (saída): texto humanizado aparecendo conforme gera, botões "Copiar Texto" (com feedback visual) e "Baixar .TXT" mantendo o nome original com o sufixo _humanizado.txt.
- Contadores de palavras e caracteres em tempo real nas duas colunas, contador de clichês de IA detectados no texto de entrada e barra de progresso durante o processamento.

Textos longos:
- Acima de 1.500 palavras, dividir automaticamente por quebras de parágrafo em partes menores e humanizar parte a parte, concatenando o resultado, com progresso ("parte X de Y"), botão Parar e retomada de onde parou.

Regras da reescrita (system prompt rigoroso):
- Eliminar vocabulário clichê de IA: proibir "no cenário atual", "em suma", "além disso", "crucial", "desvendar", "mergulhar fundo", "tapeçaria", "testemunho de", "robusto", "abrangente", "em constante evolução" e conectivos robóticos no início de cada parágrafo.
- Variar a cadência (burstiness): alternar frases curtas e diretas com frases mais longas; evitar estruturas repetitivas.
- Direto ao ponto: nada de "Aqui está o texto..." nem conclusões moralistas; entregar só o texto reescrito.
- Preservar significado, dados e quebras de parágrafo; mudar escolha de palavras e estrutura para soar como um humano nativo, com pequenas imperfeições naturais.

Histórico: lista das humanizações já feitas, com reabrir no editor, excluir e limpar registros.
```

Depois de criado, teste o espaço e peça ajustes no chat (visual, campos, regras) até ficar do seu jeito.
