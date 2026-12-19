# Web App Security Audit

Espaço persistente e bilíngue (PT-BR / EN) para gerenciar múltiplas auditorias autorizadas e estritamente defensivas de segurança em aplicações web: escopo e autorização, checklist OWASP Top 10:2025 + ASVS 5.0.0, achados com CVSS v4.0/v3.1, triagem assistida por IA e relatórios com selo TLP 2.0.

## Como recriar com o Muse

```markdown
Crie um espaço chamado "Web App Security Audit", persistente e bilíngue (PT-BR / EN), para uso pessoal e consultoria na gestão de múltiplas auditorias autorizadas de segurança em aplicações web. Foco estritamente defensivo, técnico e orientado a evidência.

Bilíngue: alternador PT-BR/EN traduzindo interface em tempo real; achados e nota de isenção com edição lado a lado PT-BR vs. EN, botão "Adaptar com IA (PT-BR ↔ EN)" e flag "Dessincronizado" ao editar um idioma sem atualizar o outro. Campos estruturados (CVSS, CWE/CVE/ASVS, categoria, status, datas) são fonte única compartilhada. Rótulos TLP 2.0 sempre em inglês e maiúsculas (ex.: TLP:AMBER).

Navegação: 5 abas (Escopo, Checklist, Achados, Triagem IA, Relatórios) e barra de contexto fixa com seletor de auditoria ativa, badge ASVS (L1/L2/L3), selo TLP 2.0, alternador PT-BR/EN, contador de itens dessincronizados e tema claro/escuro persistido. Desktop em 2 colunas onde agrega; celular empilhado sem overflow horizontal.

Escopo: cadastro por auditoria (cliente, tipo white/gray-box ou revisão de configuração, ambiente permitido, URLs/APIs incluídos, exclusões, janela, stack, ASVS alvo), capítulos ASVS aplicáveis com justificativa de exclusão, TLP 2.0 obrigatório, nota de isenção editável PT-BR/EN e registro de autorização (responsável, data, contrato/NDA/ticket, checkbox obrigatório). Credenciais reais só no cofre seguro/formulário seguro do Muse; no escopo, apenas metadados (rótulo/papel da conta, escopo de uso).

Checklist: OWASP Top 10:2025 (A01 Broken Access Control incl. SSRF até A10 Mishandling of Exceptional Conditions) e ASVS 5.0.0 completo (345 requisitos, 17 capítulos V1–V17, L1=70, L2=253, L3=345), IDs v5.0.0-x.y.z, texto oficial sem invenção ("Não verificado" se indisponível). Status Não testado/Pass/Fail/N/A (justificativa obrigatória em N/A), notas e evidências sanitizadas, filtros combináveis, painel de cobertura separando avaliados/N/A/não testado e botão "Promover a achado" em itens Fail.

Achados: cadastro manual e importação JSON/SARIF/CSV com pré-visualização, mapeamento e dedupe. CVSS v4.0 com calculadora (Base/Threat/Environmental/Supplemental) e faixas oficiais; CVSS v3.1 importado com badge próprio, nunca convertido silenciosamente. CWE, CVE, CISA KEV só confirmado em fonte oficial com link/data (senão "Não verificado"), ASVS, categoria Top 10:2025, componente, evidência sanitizada, responsável, prazo, ciclo de vida com histórico de reteste e edição bilíngue lado a lado com "Copiar achado".

Triagem IA: entrada manual/local (colar ou upload TXT/MD/JSON/SARIF/CSV/YAML/XML/HTTP/código), análise defensiva de código, headers, CSP, CORS, cookies, IaC e dependências gerando rascunhos para revisão humana, nunca exploits/payloads. Detector local de segredos (JWT, Authorization/Bearer, chaves, connection strings, PEM, cookies) com aviso pré-envio e mascaramento com placeholders (<CLIENT_DOMAIN>, <REDACTED_TOKEN>). Pesquisa em fontes oficiais (OWASP, NVD, OSV, FIRST, MDN) com link e data/hora ou selo "Não verificado". Histórico pesquisável por auditoria.

Relatórios: saída PT-BR, EN ou dossiê bilíngue, modo sanitizado opcional, geração em 5 etapas salvas no servidor com progresso/retry/retomada (Resumo Executivo; Escopo/Metodologia/Cobertura/Limitações; Achados e Evidências; Plano de Remediação; consistência bilíngue). TLP 2.0 em cabeçalho/rodapé de cada página, nota de isenção e fontes com link/data. Exportações: PDF A4 branco, Markdown, CSV, copiar em 1 clique e backup JSON validado sem credenciais.

Regras: uso autorizado e defensivo; zero invenção de CVE/CVSS/KEV/CWE/ASVS/URLs; segredos nunca em campos comuns, logs, exports ou prompts; começar vazio de clientes/auditorias/achados fictícios; zero alert()/confirm()/prompt() nativos, usar toasts e confirmações inline.

Visual sóbrio de engenharia de segurança: escuro #0b0f14/#111827, claro #f8fafc/#ffffff, destaque azul/índigo, JetBrains Mono para CVSS/IDs/headers/código, números tabulares, PDF sempre branco corporativo.
```
