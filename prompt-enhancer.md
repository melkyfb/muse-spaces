# Prompt Enhancer

## O que é

Estúdio para melhorar prompts com IA de verdade: você digita uma ideia simples, escolhe tipo de saída e modelo de destino, e a IA reescreve o prompt em 3 variantes, com favoritos salvos.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Prompt Enhancer", um estúdio para criar prompts melhores para IAs, com a melhoria feita por IA de verdade no servidor (não concatenação de templates genéricos).

Visual: dark mode sofisticado estilo Linear/Vercel/Raycast — slate-950, zinc-900, bordas sutis border-white/10, glassmorphism, acentos roxo/índigo e ciano, ícones Lucide. Layout em duas colunas no desktop (configuração à esquerda, workspace à direita), empilhado no celular.

Configuração (painel esquerdo):
- Tipo de saída: Texto/Copywriting, Código, Imagem, Artigo/SEO, Documento/PDF, Vídeo, GIF.
- Modelo de destino agrupado: LLMs (Gemini, ChatGPT/GPT-4o, Claude, Grok, DeepSeek), imagem (Nano Banana, DALL-E, Midjourney, Flux) e vídeo/GIF (Sora, Runway, Kling, Muse.ai), com dicas específicas por modelo e adaptação automática das opções (imagem/vídeo mostram proporção e câmera; texto/código mostram tom e formato).
- Persona (incl. Automático), tom/estilo, nível de detalhamento, idioma do prompt gerado (PT-BR ou Inglês), público, formato, criatividade.
- Chips de modificadores: para imagem/vídeo/GIF (8k, fotorrealista, iluminação volumétrica, cyberpunk, Pixar/3D, câmera lenta, loop perfeito, proporções 16:9/9:16/1:1/4:5); para texto/código/artigo/PDF (chain-of-thought, few-shot, Markdown/tabelas, SEO, sem alucinações, código limpo e comentado).
- Painéis específicos por tipo: estilo/iluminação/proporção/prompt negativo, linguagem de código, SEO, seções de PDF, câmera de vídeo, loop de GIF.

Workspace (direita):
- Textarea do prompt básico com placeholder dinâmico, botões Limpar e Exemplo Aleatório, e botão principal "Melhorar Prompt" com animação de carregamento.
- A IA reescreve a ideia levando em conta todas as configurações e devolve 3 variantes: Completo, Conciso e Estruturado (com tags XML para Claude e parâmetros --ar/--v para Midjourney).
- Contadores de caracteres, palavras e tokens estimados, medidor de otimização, copiar com feedback "Copiado!", baixar .txt.
- Favoritos salvos no servidor (persistem entre aberturas), em gaveta lateral, com exclusão e limpeza confirmadas inline, sem alert/confirm nativos.
```

Depois de criado, teste o espaço e peça ajustes no chat (visual, campos, regras) até ficar do seu jeito.
