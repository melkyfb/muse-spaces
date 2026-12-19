# Cálculo de Investimento

## O que é

Calculadora de orçamento pessoal, reserva de emergência e independência financeira em arquivo único: sliders de alocação, metas com juros compostos, controle de despesas por categoria, backup em JSON e relatório em PDF.

## Como recriar com o Muse

Copie o prompt abaixo e cole no seu assistente Muse:

```text
Crie um espaço chamado "Cálculo de Investimento": uma calculadora de orçamento pessoal, reserva de emergência e independência financeira.

Entradas:
- Salário líquido mensal (R$, com máscara monetária, padrão R$ 5.000,00).
- Rentabilidade mensal estimada (% a.m., padrão 0,85%).
- Patrimônio atual já investido (R$, padrão 0), abatido do prazo das metas.

Sliders editáveis em tempo real:
- Gastos fixos (padrão 50%), lazer (30%) e investimentos/aportes (20%), com badge da soma: acima de 100% destaca o déficit em vermelho; abaixo, mostra o saldo livre não alocado.
- Multiplicador da reserva de emergência (padrão 6x o salário, de 1x a 24x).
- Multiplicador do salário passivo (padrão 87x, de 12x a 300x).

Cálculos:
- Tetos em R$ de fixos e lazer, aporte mensal, meta da reserva e meta do salário passivo.
- Prazo para cada meta sem juros (acumulação simples) e com juros compostos FV = PV*(1+i)^n + PMT*[((1+i)^n - 1)/i], em meses e anos.
- Renda passiva mensal estimada ao atingir a meta (meta x taxa mensal).

Despesas:
- Cadastro de linhas de despesa (descrição, valor, categoria Fixos ou Lazer), com editar e excluir.
- Por categoria: total gasto vs. teto, saldo restante ou excedido e barra de progresso verde (até 80% do teto), amarela (81–100%) e vermelha (acima de 100%).

Extras:
- Tema claro/escuro persistido, salvamento automático, exportar/importar JSON com validação e toasts (sem alert/confirm nativos).
- Exportar PDF como relatório limpo em A4 (fundo branco, texto escuro, sem botões/sliders).
- Valores em pt-BR/BRL com números tabulares; layout responsivo em 2 colunas no desktop e 1 no celular.
```

Depois de criado, teste o espaço e peça ajustes no chat (visual, campos, regras) até ficar do seu jeito.
