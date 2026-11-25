---
name: t2s-documentacao-tecnica
description: Cria, revisa e atualiza documentação de tarefas T2S em Markdown, com Análise, Solução e evidências de Testes. Use quando o usuário pedir para documentar uma tarefa ou entrega, atualizar Tarefa-*.md, preparar o texto de uma tarefa para Google Docs ou seguir o padrão da Tarefa-43648 (formato Google Docs), mesmo sem citar esta skill. Preserva a estrutura aprovada e as seções manuais. Não se aplica à criação isolada de README, how-tos, guias, referências, planos internos ou à publicação no Google Docs.
---

# Documentação de tarefas T2S

Produza documentação de entrega útil para outros desenvolvedores: o que era necessário, como a solução atende à necessidade e quais evidências realmente existem. O texto deve continuar compreensível quando copiado para o Google Docs, sem acesso ao chat ou ao workspace de origem.

Leia `references/padrao-tarefa.md` para as responsabilidades das seções e exemplos. O padrão é editorial: nomes de projetos, tecnologia, versões, portas e comandos dependem da tarefa atual.

## 1. Inspecionar e planejar

1. Siga as instruções globais e do repositório, inclusive o AGENTS.md e seus gates de aprovação. Esta skill acrescenta preferências documentais, não substitui essas instruções nem concede permissão para commits, publicação ou ações externas.
2. Inspecione o estado do Git, o documento existente e somente as fontes pertinentes: solicitação, critérios confirmados, READMEs, contratos, código/configuração e evidências. Preserve trabalho preexistente; pergunte se houver sobreposição.
3. Identifique a finalidade, o público, o destino e as seções manuais. Não peça novamente dados já fornecidos. Consulte registros antigos como contexto, sem tratá-los como contrato técnico atual.
4. Apresente o plano antes de escrever, no nível exigido pelas instruções aplicáveis. Inclua seções e subtópicos envolvidos, fontes a conferir, arquivos e verificações. Separe alterações editoriais de mudanças estruturais que precisam de aprovação.
5. Faça perguntas direcionadas quando faltar uma decisão material. Ao reconstruir a Análise a partir da implementação, identifique requisitos inferidos como hipóteses e peça confirmação quando afetarem o significado da entrega; comportamento existente não prova intenção de negócio.

## 2. Preservar a estrutura aprovada

A hierarquia representa decisões do desenvolvedor e frequentemente o formato de publicação. Não a reorganize apenas por preferência editorial.

| Operação | Tratamento |
| --- | --- |
| Criar, excluir, renomear, mover ou mudar o nível de **H1** | Apresente a mudança exata e aguarde aprovação explícita antes de aplicá-la. |
| Criar entradas H2 datadas ou H2 de casos de teste dentro de um H1 existente | Pode fazer sem aprovação adicional quando previsto no plano. Renomear ou excluir um H2 existente continua exigindo aprovação, como qualquer heading existente. |
| Renomear qualquer heading existente, inclusive H3+ | Peça aprovação explícita. |
| Criar subtópicos H3+ ou rótulos em negrito dentro de uma seção existente | Pode fazer sem aprovação adicional quando previsto no plano inicial e coerente com a seção mãe. |
| Outras reorganizações de H3+ | Descreva no plano e siga as aprovações aplicáveis; não altere a estrutura superior nem nomes de headings sem aprovação. |
| Criar documento novo | Proponha como padrão o esqueleto do formato Google Docs de `references/padrao-tarefa.md` (título, Solicitação, Análise, Solução, Testes, Homologação e Produção, todos H1) e aguarde sua aprovação antes de escrever o documento. |

Uma solicitação genérica como “melhore a organização” não é aprovação de uma mudança estrutural específica. Se o usuário já autorizou expressamente a mudança exata, não peça a mesma aprovação de novo. Quando a mudança surgir depois do plano, apresente a revisão e aguarde a decisão necessária. Não simule uma seção principal com negrito ou H3 para contornar esse gate.

Use a estrutura existente. O formato Google Docs tem título da tarefa, Solicitação, Análise, Solução, Testes, Homologação e Produção, todos como H1; documentos antigos podem ter outra hierarquia, como Solicitação, Análise, Solução e Apêndices em H2. Isso não obriga a acrescentar todas essas seções a outro documento. Análise e Solução podem estar reunidas se essa for a estrutura aprovada, mantendo ambas as responsabilidades no conteúdo.

No formato Google Docs, preserve o estilo do export: headings em negrito (`# **...**`) e escapes como `\[`, `\]`, `\+`, `\<`, `\>` e `\-`. Não normalize o Markdown. Solicitação e Análise são organizadas em entradas H2 datadas (`## **\[24 de nov. de 2026\] <assunto>**`): um fato novo, como resposta do cliente ou nova decisão, vira uma nova entrada datada, em vez de reescrever a anterior. As convenções completas estão em `references/padrao-tarefa.md`.

## 3. Escrever o estado da entrega

- **Solicitação:** preserve o sentido e a autoria do pedido. Não acrescente requisitos reconstruídos como se fizessem parte da solicitação original.
- **Análise:** explicite necessidades, restrições, interfaces e critérios de aceite confirmados. Registre os critérios em `### **Critérios de Aceite**`, dentro da entrada H2 que registra a decisão. Explique o problema a resolver, sem diário da investigação nem justificativas retrospectivas apresentadas como fatos.
- **Solução:** descreva o resultado final, decisões relevantes, funcionamento e uso necessário para compreender a entrega. Conecte a solução às necessidades da Análise. Inclua detalhes operacionais pertinentes; não reduza o texto a uma lista de arquivos alterados.
- **Testes:** registre somente evidência disponível, distinguindo teste executado, inspeção estática, confirmação manual do desenvolvedor e validação pendente. Respeite qualquer pedido específico de preservar esta seção. Organize a suíte com um H2 por caso de teste, no formato de `references/padrao-tarefa.md`. Use a menor quantidade de casos que cubra os critérios de aceite; não crie casos de regressão por padrão: proponha-os no plano e deixe o desenvolvedor decidir. "Esperado" traz valores concretos sempre que possível (por exemplo, `HOURS = 1`), calculados a partir da regra da Análise. "Resultado" e "Status" seguem a precisão de evidência: `Não executado`, `Executado`, `Aprovado`, `Reprovado` ou `Inspeção estática`. Sem evidência, use "Resultado: -" e "Status: Não executado". Nunca preencha "Aprovado" por inferência.
- **Linha `**Por**:` e texto-guia `::`:** a linha `**Por**:` fica logo abaixo do H1 de Análise, Solução, Testes, Homologação e Produção; na Análise e na Solução o nome é um link vazio (`[Nome]()`), como vem do Google Docs. Linhas iniciadas por `::` são texto-guia do template: ao preencher uma seção, substitua o texto-guia pelo conteúdo.
- **Homologação e Produção:** preserve integralmente o conteúdo existente, inclusive placeholders, notas e texto-guia `::`, salvo autorização explícita para alterar essas seções. Não preencha resultados por inferência. Em documento novo, mantenha apenas os campos manuais previstos no esqueleto aprovado, sem inventar evidências.
- **Apêndices:** use se existentes ou aprovados. Links e anexos complementam, mas não substituem a explicação necessária no corpo.
- **Imagens:** o export do Google Docs gera imagens como referências sem definição (`![][image3]`), que marcam a posição das imagens para quando o texto voltar ao Drive. Preserve as existentes exatamente como estão: sem alt text, sem renumerar, sem remover e sem criar definições `[imageN]: ...`. Para novas evidências esperadas (prints de tela, arquivos gerados, logs), insira um placeholder no mesmo estilo, `![<alt>][imageN]`, numerado a partir do maior `imageN` já existente no documento (+1), sem reutilizar números. O alt text descreve a tela ou o arquivo, o recorte e os valores que devem aparecer; não use textos genéricos como "print" ou "imagem". Um placeholder não é evidência: o Status do caso continua "Não executado" até que o print real exista.

Mantenha planos, checkpoints, tentativas, commits e histórico da implementação nos registros internos definidos pelo projeto. Procedimentos operacionais de uso da entrega podem ter passos; o que não pertence ao documento final é a cronologia do trabalho do agente.

## 4. Conferir conteúdo e legibilidade

- Confira afirmações contra as fontes atuais antes de documentar contratos. Em divergências, relate a evidência e pergunte pela decisão pertinente em vez de escolher silenciosamente uma regra de negócio.
- Explique pré-requisitos, configuração, modos de uso, acessos, atualização, efeitos e limitações quando fizerem parte da entrega. Não acrescente uma checklist Docker a tarefas de outra natureza.
- Em comandos, informe repositório/diretório, pré-condições, placeholders e efeito esperado. Respeite a sintaxe do shell indicado. Ofereça variantes de plataforma quando exigidas pelo contexto; não invente suporte.
- Não execute comandos operacionais apenas para escrever exemplos. Documentar um deploy, uma migração ou uma integração não autoriza executá-los. Use as permissões e o plano aplicáveis.
- Documentação de um repositório deve ser útil a quem clonou só aquele repositório. Explicite relações externas por URL, sem depender implicitamente de workspace pai. Quando a tarefa abranger vários repositórios, identifique o dono e o contexto de cada operação.
- Escreva em português técnico direto, com detalhe proporcional à complexidade. Use tabelas para comparações/contratos, listas para requisitos e parágrafos para explicações. Não imponha quantidade de itens ou extensão iguais ao exemplo.
- Evite repetição dentro do documento. Referências não devem obrigar o leitor a abrir arquivos ou o chat para entender a solução; use URLs explícitas para recursos externos quando disponíveis.
- Ao escrever Análise ou Solução, considere que o leitor não tem acesso ao workspace, aos scripts nem a ferramentas internas (como `server-tools`); ele conhece apenas os repositórios/projetos da entrega. É proibido mencionar arquivos específicos do workspace de trabalho, como `contexto-inicial`, `PLAN` ou `screenshots`. Reformule pela origem da informação: em vez de "conforme o arquivo `contexto-inicial.md`", escreva "conforme o pedido do cliente"; em vez de "conforme `PLAN.md`", escreva "conforme a análise".
- Não exponha credenciais nem dados sensíveis em texto, exemplos ou evidências.

## 5. Verificar e entregar

1. Compare o inventário e a ordem de headings antes/depois; confira que qualquer alteração protegida tem aprovação explícita. Revise manualmente a hierarquia, ignorando `#` dentro de blocos de código.
2. Confira a preservação de Homologação e Produção, de outras partes marcadas como manuais e dos `![][imageN]` existentes.
3. Confira se a Análise distingue necessidade confirmada de inferência e se a Solução explica como a entrega a atende.
4. Revise comandos, caminhos, links, termos, versões e coerência com as fontes. Diferencie verificação documental de execução funcional. Build concluído, cópia de artefato ou processo ativo não comprovam homologação.
5. Revise o diff e cumpra as verificações do plano. Não acrescente afirmações de sucesso sem evidência; informe falhas e verificações não executadas com seu impacto.
6. No resumo ao desenvolvedor, diga o que foi atualizado, quais fontes e verificações sustentam o conteúdo e quais decisões/evidências faltam. Faça commits somente conforme autorização e política aplicáveis. Não publique nem altere arquivos Google sem pedido e permissões específicos.
