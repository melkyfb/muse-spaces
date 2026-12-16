# LinkedIn Refactor Pro

## O que é

Espaço pessoal para profissionais de tecnologia auditarem, refatorarem e versionarem o próprio perfil do LinkedIn em múltiplos idiomas, ancorado exclusivamente nas referências e provas de experiência enviadas pelo usuário: biblioteca de evidências como fonte única da verdade, diagnóstico com Score Recruiter, refatoração cirúrgica seção por seção com contadores oficiais, radar de vaga com matriz de keywords e lacunas reais, e presets de mensagens para recrutadores e posts técnicos.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "LinkedIn Refactor Pro", persistente e voltado para uso pessoal de profissionais de tecnologia, para auditar, refatorar e versionar o próprio perfil do LinkedIn em múltiplos idiomas, sempre ancorado exclusivamente nas referências e provas de experiência enviadas pelo usuário.

Idioma da interface e perfis multi-idioma:
- A interface acompanha automaticamente o idioma definido no sistema do usuário dentro do Muse (por exemplo, Português ou Inglês), adaptando menus, rótulos, botões e feedbacks, com troca manual disponível.
- Independentemente do idioma da interface, o usuário cria e mantém múltiplas versões de idioma do próprio perfil dentro da mesma trilha (ex.: Perfil Principal em PT-BR + Perfil Secundário em Inglês, com opção de adicionar outros idiomas).

Navegação e layout:
- 5 abas limpas no topo: Diagnóstico, Refatorador, Radar de Vaga, Recrutadores & Posts e Biblioteca & Provas.
- Barra de contexto fixa logo abaixo do topo com seletores rápidos: Trilha Tech ativa (ex.: Full Stack, DevOps/Cloud, Segurança, Dados — editável pelo usuário), Idiomas do perfil ativos e Tom de Voz (Técnico Direto, Sênior / Estratégico ou Conversacional sem "LinkedInês").
- Desktop em 2 colunas nas áreas de comparação (Antes vs. Depois ou Idioma A vs. Idioma B lado a lado); celular empilhado em colunas únicas com abas fluidas e sem overflow horizontal.

Biblioteca & Provas (Fonte Única da Verdade):
- Subir e gerenciar a base pessoal de evidências: PDF exportado do próprio LinkedIn ("Salvar como PDF"), currículos (PDF, DOCX, TXT e MD) com extração de texto, e texto colado de projetos, entregas e conquistas.
- Importação opcional por URL do LinkedIn usando o navegador automatizado do Muse em modo somente leitura: campo aceita URL completa ou só o usuário (salvo e pré-preenchido), botão "Importar pelo navegador" abre o perfil e importa headline, Sobre, experiências, skills, destaques, formação e certificações como versão + documento de prova; botão "Importar minha conta logada", link "Abrir no LinkedIn", status ao vivo com atualização automática, cancelar, tentar de novo e histórico. Se o LinkedIn bloquear, exigir login ou retornar dados incompletos, exibir aviso claro explicando o desbloqueio (pedir ao Muse no chat "abra o LinkedIn no navegador", entrar uma vez e tocar em Tentar de novo) e acionar fallback imediato para upload de PDF ou texto colado, sem travar o fluxo.
- Gerenciar versões salvas do perfil por trilha tech e por idioma, com data de atualização, duplicação de versão, edição e exclusão.

Diagnóstico & Score Recruiter:
- Auditar honestamente o perfil atual (PDF, texto colado ou URL quando disponível) gerando Score Recruiter de 0 a 100 por critério: clareza de posicionamento, SEO/palavras-chave na Headline, densidade técnica do Sobre, impacto observável nas Experiências, ordenação de Skills e força dos Destaques.
- Listar problemas concretos e prioridades de correção antes de refatorar, sem elogios genéricos.

Refatorador por Seção (Multi-idioma):
- Refatoração cirúrgica seção por seção — Headline, Sobre, Experiências (uma a uma), Skills/SEO e Destaques/Projetos — com botão para regenerar apenas um bloco ou experiência específica, para evitar timeout e textos robóticos.
- Adaptação real de mercado entre idiomas em vez de tradução literal: equivalência de cargo/senioridade, termos buscados no LinkedIn Recruiter e sinalização de atuação remota global/fuso horário na versão em Inglês.
- Visualização Antes vs. Depois e alternância ou modo lado a lado entre idiomas (ex.: PT-BR vs. EN).
- Contador oficial de caracteres do LinkedIn em tempo real, com destaque visual ao se aproximar ou ultrapassar o limite: 220 na Headline, 2.600 no Sobre e 2.000 por Experiência.
- Edição direta no texto gerado e copiar por bloco em 1 clique com feedback visual.

Radar de Vaga (Keyword Gap):
- Campo para colar a descrição de uma vaga-alvo em qualquer idioma.
- Comparar a vaga com a versão ativa do perfil e com a Base de Provas: matriz de Keywords Presentes vs. Ausentes, indicando exatamente em qual seção (Headline, Sobre, Experiência específica ou Skills) encaixar apenas os termos que o usuário realmente comprova dominar. Requisitos da vaga que não existem na Base de Provas são sinalizados separadamente como lacunas reais, nunca sugerindo mentir.

Recrutadores & Posts:
- Presets rápidos ancorados nas provas reais e no tom de voz selecionado: Abordagem fria a recrutador/tech lead, Resposta a recrutador, Follow-up de processo seletivo e Post técnico curto (estudo de caso de projeto, arquitetura ou lição aprendida).
- Escolher o idioma da mensagem/post, editar diretamente, copiar em 1 clique e salvar no histórico.

Regras de ouro e travas de segurança:
- Trava rígida anti-alucinação: nunca inventar métricas, números, percentuais, cargos, empresas, certificações ou tecnologias que não constem na Base de Provas. Experiência sem impacto mensurável comprovado recebe marcador explícito no texto — ex.: [inserir métrica real: latência, custo, usuários ou tempo] — sugerindo qual dado real preencher.
- Zero "LinkedInês" clichê: proibir chavões vazios ("apaixonado por desafios", "profissional dinâmico", "fora da caixa", "jornada incrível", excesso de emojis ou autoelogio genérico).
- Começar completamente vazio, sem perfil, documentos, diagnósticos ou mensagens fictícias pré-carregadas.
- Zero alert(), confirm() ou prompt() nativos: toasts próprios de feedback e confirmações inline para exclusões e limpeza de dados.

Persistência, exportação e backup:
- Persistência completa no servidor: documentos/provas, diagnósticos, versões por trilha e idioma, análises de vagas, mensagens/posts e preferência de tema.
- Copiar em 1 clique por seção/bloco e download individual em Markdown (.md) por versão e idioma.
- PDF limpo em A4 (fundo branco, texto escuro, sem abas/botões/interface do Muse; compatível com Ctrl+P) como guia pronto para atualizar o LinkedIn.
- Backup completo em JSON exportável/importável com validação de estrutura.

Visual (inspirado no tema do LinkedIn):
- Tema claro/escuro persistido. Claro (padrão): fundo #f4f2ee, cartões #ffffff com bordas #e0dfdc, texto #191919, azul LinkedIn #0a66c2 para ações e destaques, verde #057642 para indicadores positivos/score. Escuro: fundo #000000, cartões #1d2226 com bordas #38434f, texto #ffffff / #d1d5db, azul claro #70b5f9 para destaques.
- Sans-serif limpa de alta legibilidade para textos de perfil; JetBrains Mono para contadores de caracteres, stacks técnicas e tags de SEO, com números tabulares (tabular-nums).
```

Depois de criado, comece pela Biblioteca & Provas: suba o PDF exportado do seu LinkedIn e seus currículos, rode o Diagnóstico e só então refatore seção por seção. Confira na prática se nenhum número aparece sem estar nas suas provas e se as lacunas do Radar de Vaga batem com a realidade. Peça ajustes no chat até ficar do seu jeito.
