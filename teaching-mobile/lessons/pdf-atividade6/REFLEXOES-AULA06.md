# Aula 06 — Reflexões para complementar o relatório

**Equipe:** Farmadoras na Programação  
**Integrantes:** Nicolly Cinthian, Nayara Matos e Ana Vitoria  
**Atividade:** Navegação e formulários — Permanência e Evasão Escolar  
**Data registrada no relatório:** 07/10/2026

> O relatório PDF registra “Reflexão não registrada” nas quatro etapas. Abaixo estão respostas de referência elaboradas a partir das decisões técnicas que aparecem no próprio relatório. A equipe deve revisar o texto e confirmar que ele representa o que realmente aprendeu antes de entregar como reflexão pessoal.

## 1. Transformar telas em rotas

Uma rota permite que cada tela tenha um endereço e uma responsabilidade. No projeto, a lista fica em app/acoes/index.tsx, o detalhe usa o parâmetro dinâmico app/acoes/[id].tsx e o formulário fica em app/acoes/nova.tsx. O componente Stack organiza essas telas e permite navegar entre elas.

## 2. Abrir, encontrar e voltar

router.push(destino) abre uma nova tela e preserva a anterior no histórico. Para encontrar o registro correto, usamos o ID da rota e procuramos o item com find. Um ID inexistente deve apresentar “Registro não encontrado”. Para voltar, verificamos se existe histórico: usamos back() quando possível e, caso contrário, replace(lista) para retornar à lista.

## 3. Controlar e validar o formulário

Os campos precisam estar ligados ao estado: value={titulo} e onChangeText={setTitulo} mantêm o texto digitado atualizado. Antes de registrar, removemos espaços nas pontas com trim() e validamos o conteúdo. O título precisa ter pelo menos três caracteres e o resumo pelo menos dez. Assim, campos vazios ou preenchidos apenas com espaços não são aceitos.

## 4. Registrar e conferir o resultado

A validação deve acontecer antes de criar o registro. Quando os dados são válidos, o item é adicionado à coleção compartilhada, os textos são armazenados sem espaços nas pontas e a aplicação abre o detalhe do novo registro com router.replace(detalheCriado). Também é necessário bloquear uma segunda submissão enquanto a primeira está sendo processada, para evitar registros duplicados com dois toques.

## Revisão da equipe

- Confirmar que as respostas representam o aprendizado real de cada integrante.
- Ajustar o texto conforme a participação individual.
- O relatório original informa que a pontuação foi obtida em um simulador HTML/JavaScript; este documento não comprova a execução do aplicativo Expo nativo.
