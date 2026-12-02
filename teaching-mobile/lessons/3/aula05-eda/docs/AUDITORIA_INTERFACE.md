# M1 — Scanner de Barreiras

**Regra:** durante os primeiros 60 segundos, não altere o código. Use o app.

| # | Barreira observada | Evidência concreta | Quem pode ser prejudicado? | Prioridade |
|---|---|---|---|---|
| 1 | O filtro não apresentava retorno visual claro durante o toque. | O registro do teste cruzado informa ausência de feedback visual de pressionamento; a versão corrigida passou a usar o estado pressed. | Pessoas que precisam perceber claramente que a ação foi acionada, inclusive em telas sensíveis ao toque. | alta |
| 2 | A ação não estava descrita com semântica acessível suficiente. | A correção adicionou accessibilityRole, accessibilityLabel e accessibilityState ao Pressable. | Pessoas que usam leitor de tela ou recursos de acessibilidade. | alta |
| 3 | O alvo de toque precisava de dimensão mínima mais confortável. | A correção documentada adotou altura mínima de 48 dp no controle. | Pessoas com dificuldade de precisão motora ou que usam telas pequenas. | média |
| 4 | **Pendente de observação presencial.** | Ainda é necessário registrar a barreira encontrada pela dupla visitante durante os 60 segundos. | A identificar após o teste. | pendente |

## Duas barreiras que vamos corrigir primeiro

1. Feedback visual e estado perceptível do filtro durante o toque.
2. Nome, papel e estado acessíveis para o controle acionável.

## Perguntas de apoio

- **O que parece acionável?** O controle “Somente atenção”, apresentado como botão.
- **O toque dá uma resposta perceptível?** Na versão corrigida, sim: o estilo muda durante o pressionamento e quando o filtro está ativo.
- **Algum estado importante depende só de cor?** Não: o texto informa se o filtro está em atenção ou todos e quantos itens aparecem.
- **O conteúdo está apertado ou sem hierarquia?** O cabeçalho, a introdução, o aviso e os cartões são separados em blocos, com espaçamento e largura máxima.
- **A ação teria um nome compreensível para um leitor de tela?** Sim, com os rótulos acessíveis definidos para o botão.
- **O alvo de toque parece pequeno?** A versão corrigida define altura mínima de 48 dp.

## Confirmação presencial

Pendente: realizar o teste cego de 60 segundos com uma dupla visitante e registrar a barreira que ela realmente encontrar.
