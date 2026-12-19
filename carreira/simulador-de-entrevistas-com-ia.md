# Simulador de Entrevistas com IA

## O que é

Simulador de entrevistas de emprego em visual de terminal retrô (Bash + chat anos 2000), com currículos salvos, entrevistas por vaga, comandos de barra e extração automática da stack da vaga.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Simulador de Entrevistas com IA".

Visual: terminal retrô estilo Bash + ICQ/IRC — fundo escuro (#0d1117), fonte JetBrains Mono, indicadores [ONLINE] e [DIGITANDO...], timestamps [HH:MM:SS], prompts "interviewer@company:~$" e "candidate@local:~$".

Funcionalidades:
- Cadastro de currículos (colar o texto do CV) e de entrevistas (empresa, vaga, descrição da vaga).
- Extração automática das tecnologias/stack a partir da descrição da vaga, com botão para regenerar e itens manuais preservados.
- Console de entrevista turno a turno: o entrevistador faz perguntas, eu respondo, e recebo feedback.
- Comandos de barra: /dica, /encerrar, /limpar, /reabrir, /status, /exportar, /backup e /ajuda.
- Persistência de verdade no servidor (currículos e entrevistas sobrevivem ao fechar o navegador e trocar de aparelho), com verificação de escrita e exportação/importação de backup em JSON.
- Estrutura de resposta incentivada: contexto → desafio → decisões → implementação → resultado observável; para vagas de infraestrutura/DevOps: contexto → o que mudou → validação/controle de risco → resultado → aprendizado.
- Honestidade: o simulador deve apontar lacunas reais em vez de me ensinar a inventar experiência.
```

Depois de criado, teste o espaço e peça ajustes no chat (visual, campos, regras) até ficar do seu jeito.
