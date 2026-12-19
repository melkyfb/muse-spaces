# Procurando Emprego

## O que é

Painel completo de busca de emprego: vagas remotas coletadas automaticamente, classificação por trilha de carreira, currículos por trilha, rastreador de candidaturas e gerador de currículo/carta por vaga com análise de compatibilidade.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Procurando Emprego", um painel para organizar minha busca de emprego remoto.

O que ele deve ter:
- Perfil verificado do candidato (experiência, tecnologias comprovadas, certificações com status exato — concluída, em andamento ou interrompida — e idiomas), usado como fonte única de verdade. Regra rígida: nunca inventar experiência, tecnologia, certificação, métrica ou empresa; só fatos comprováveis das minhas referências. Nada de dados sensíveis (documentos, endereço, telefone antigo) no espaço.
- Currículos separados por trilha de carreira (por exemplo: Full Stack, Analista de Sistemas, DevOps/Cloud, Segurança, DevSecOps), cada um com a senioridade real daquela trilha, em modelo tabular europeu sóbrio: cabeçalho azul-marinho escuro com nome e contatos em branco, coluna lateral cinza-azulada clara com habilidades/educação/idiomas e coluna principal com resumo e experiência.
- Coleta automática de vagas remotas de feeds públicos de vagas remotas (Jobicy, Remotive, Remote OK, We Work Remotely, Working Nomads, Himalayas), atualizada 2x ao dia, mais leitura somente-leitura do meu Gmail para vagas enviadas por e-mail nos últimos 30 dias (sem importar alertas automáticos de agregadores que eu não quero).
- Classificação de cada vaga na trilha certa, com o título da vaga pesando muito mais que a descrição, e cálculo de compatibilidade (%) com penalidade quando a vaga pede senioridade acima da minha naquela trilha.
- Vagas com mais de 30 dias marcadas como antigas e fora das listas principais; verificação diária de links mortos (404/410) marcando a vaga como encerrada. Vaga só conta como aberta se estiver aberta no site final de candidatura, não só no agregador.
- Adição manual de vaga por URL.
- Rastreador de candidaturas com estados (aplicada, em processo, em espera, encerrada), comentários de aprendizado ao encerrar e histórico.
- Gerador por vaga: a partir da descrição da vaga, gerar currículo e carta de apresentação adaptados, com análise de palavras-chave estilo ATS, sempre honestos e para minha revisão — nunca enviar candidatura automaticamente.
- Simulador de entrevistas embutido ou linkado.
- Visual limpo, minimalista e sóbrio (azul profundo/cinza ardósia ou preto OLED com azul claro de destaque).
```

Depois de criado, teste o espaço e peça ajustes no chat (visual, campos, regras) até ficar do seu jeito.
