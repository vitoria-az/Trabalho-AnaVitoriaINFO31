# Missão 04 — Registro de evidências

## Projeto
Painel EDA — aula 05.

## Resumo
O Painel EDA apresenta indicadores simulados de permanência estudantil e permite filtrar os indicadores que precisam de atenção. A interface não possui formulário de cadastro de título/descrição nem fluxo de registro de sugestões.

## Casos de teste T01–T16
**Resultado declarado: Não executado** para todos os casos abaixo. Os cenários da ficha se referem a formulário de cadastro, validação de campos, registro de sugestões, cartões de interesse, persistência após recarga e build no ambiente preparado. Esses fluxos não foram executados nesta aplicação durante a atividade. Não foram declarados como aprovados.

- T01: título e descrição vazios
- T02: campos com espaços
- T03: limites de caracteres do título
- T04: limites de caracteres da descrição
- T05: espaços externos/internos
- T06: inversão de campo inválido/válido
- T07: correção após erro e nova submissão
- T08: submissão por clique e Enter
- T09: Enter em textarea
- T10: limpar durante preenchimento ou após erro/sucesso
- T11: novo registro após limpeza
- T12: registrar sugestões diferentes
- T13: cartões de interesse antes/depois do registro
- T14: navegação, rotação, mensagem e foco
- T15: recarregar aplicativo e verificar persistência
- T16: build no ambiente preparado

## Referências consultadas
- Tela principal: `teaching-mobile/lessons/3/aula05-eda/app/index.tsx`
- Domínio/dados: `teaching-mobile/lessons/3/aula05-eda/src/dominio.ts`
- Testes existentes: `teaching-mobile/lessons/3/aula05-eda/tests/dominio.test.mjs`

## Observação de entrega
Este arquivo é um registro textual, não substitui a execução dos testes nem o envio da ficha exportada pelo canal indicado pelo professor. Não inclui identificação pessoal.
