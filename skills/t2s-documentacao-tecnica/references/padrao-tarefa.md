# Padrão editorial de documentação de tarefas

Este documento é a referência de formato, estilo e exemplos em português para a documentação de tarefas T2S. Ele define o padrão editorial para documentos novos e as convenções de preenchimento; em documentos existentes, a estrutura aprovada do documento real sempre prevalece.

## Esqueleto do formato Google Docs (documentos novos)

O formato atual é o exportado do Google Docs (exemplo: Tarefa-43648). Todas as seções principais são H1:

```markdown
# **<Título da tarefa>**

# **Solicitação**

## **\[<dd> de <mmm>. de <aaaa>\] <Assunto da entrada>**

<texto, imagens>

# **Análise**

**Por**: [<Nome do desenvolvedor>]()

## **\[<dd> de <mmm>. de <aaaa>\] <Assunto da entrada>**

### **<Subtópico>**

### **Critérios de Aceite**

# **Solução**

**Por**: [<Nome do desenvolvedor>]()  
:: Descreva a solução que foi elaborada. Use, na medida do possível, prints de telas (incluindo janelas e rodapés para mostrar SO, navegador, versão, etc) que evidenciem o que foi feito. Links também são muito úteis.

# **Testes**

**Por**: \<Nome do desenvolvedor\>  
:: Evidencie a realização de testes no ambiente de desenvolvimento e/ou de testes com prints e dados resultantes.

# **Homologação**

**Por**: \<Nome do desenvolvedor\>  
:: Evidencie a realização de testes no ambiente de homologação.

# **Produção**

**Por**: \<Nome do desenvolvedor\>  
:: Informe informações da publicação e evidencie a execução em ambiente de produção.
```

### Convenções do formato Google Docs

- **Headings e escapes:** os headings usam negrito (`# **...**`) e o escape do export do Google Docs (`\[`, `\]`, `\+`, `\<`, `\>`, `\-`). Preserve esse estilo ao escrever no documento; não normalize o Markdown.
- **Entradas H2 datadas:** `Solicitação` e `Análise` são organizadas em entradas H2 datadas (`## **\[24 de nov. de 2026\] <Assunto>**`). Um fato novo (resposta do cliente, nova decisão) vira uma nova entrada H2 datada, em vez de reescrever a anterior.
- **Linha `**Por**:`:** fica logo abaixo do H1 de `Análise`, `Solução`, `Testes`, `Homologação` e `Produção`. Em `Análise` e `Solução`, o nome é um link vazio (`[Nome]()`), como vem do Google Docs.
- **Texto-guia `::`:** linhas iniciadas por `::` são texto-guia do template. Ao preencher uma seção, substitua o texto-guia pelo conteúdo. Em `Homologação` e `Produção`, mantenha-o intacto enquanto essas seções não forem autorizadas.
- **Critérios de aceite:** registre em `### **Critérios de Aceite**`, dentro da entrada H2 que registra a decisão.

## Tom, registro e restrições de estilo

- Escreva em **português técnico direto**, objetivo e proporcional à complexidade da entrega.
- Use tabelas para comparações e contratos, listas para requisitos e parágrafos para explicações. Não imponha quantidade fixa de itens ou extensão igual aos exemplos.
- **Proibições de redação:**
  - Não inclua diário de trabalho nem cronologia do agente (evite construções como *"Primeiro alteramos o arquivo, depois tentamos duas abordagens e fizemos um commit"*).
  - Não mencione arquivos internos do workspace, planos ou ferramentas internas. Reformule pela origem da informação: em vez de *"conforme o arquivo `contexto-inicial.md`"*, escreva *"conforme o pedido do cliente"*; em vez de *"conforme `PLAN.md`"*, escreva *"conforme a análise"*.
  - Não substitua a explicação por *"Veja o README"* isolado; explique o contrato relevante no corpo para que o texto seja autossuficiente no Google Docs. Links podem complementar, mas não substituem o conteúdo essencial.
  - Não use textos genéricos como *"print"* ou *"imagem"* no alt text de placeholders.

## Exemplos de referência

### Análise: o que precisa ser verdade

Descreva o contexto e a necessidade com critérios observáveis:

> A entrega precisa permitir configurar o destino da aplicação sem recompilar o artefato. Variáveis obrigatórias ausentes devem impedir a inicialização com mensagem que identifique a regra violada sem revelar o valor.

Se a única fonte for o código que implementa esse comportamento, não atribua essa intenção ao solicitante: registre a inferência como hipótese no diálogo de planejamento e peça confirmação antes de promovê-la a critério confirmado.

### Solução: como a entrega atende à necessidade

Explique o resultado final, as decisões relevantes e seu efeito operacional para o desenvolvedor:

> A aplicação recebe a configuração pelas variáveis do processo. A validação ocorre antes da criação do contexto e interrompe a inicialização quando falta um campo obrigatório. Alterações na configuração do container exigem recriação; reiniciar o processo com o ambiente antigo não atualiza esses valores.

Para entregas operacionais, inclua o necessário para compreender e usar a solução (requisitos, artefatos, configuração, modos, comandos, acessos e atualização). Para outras entregas, selecione apenas os aspectos pertinentes. Não invente comandos, defaults ou garantias.

## Testes: precisão de evidência e formato da suíte

| Fonte disponível | Formulação adequada | Conclusão indevida |
| --- | --- | --- |
| Leitura de script/configuração | “Inspeção estática confirmou que o comando está definido; execução não realizada.” | “Fluxo testado e aprovado.” |
| Log real de build com sucesso | “Build executado com sucesso, conforme o registro disponível.” | “Funcionalidade homologada.” |
| Desenvolvedor relata teste manual | “Validação manual informada pelo desenvolvedor: …” | Atribuir a execução ao agente ou inventar log/print. |
| Ausência de evidência | “Validação funcional pendente; não foi fornecida evidência de execução.” | Preencher sucesso para completar a seção. |

Comando, ambiente e resultado só devem ser descritos como executados quando constarem da evidência. Não insira dados fictícios em prints ou logs.

### Formato da suíte

Cada caso de teste é um H2 dentro de `# **Testes**`, com quatro rótulos em negrito:

```markdown
## **Caso <n>: <ação testada>**

**Fluxo:**

1. <passo>

**Esperado:**

* <valor ou comportamento observável>

![<alt descritivo do print esperado>][image<N>]

**Resultado:** \-  
**Status:** Não executado
```

- **Quantidade de casos:** a menor que cubra os critérios de aceite. Não crie casos de regressão por padrão; proponha-os no plano e deixe o desenvolvedor decidir.
- **Esperado:** traga valores concretos sempre que possível (por exemplo, `HOURS = 1`), calculados a partir da regra da Análise.
- **Resultado e Status:** siga a tabela de precisão de evidência acima. Valores permitidos de `Status`: `Não executado`, `Executado`, `Aprovado`, `Reprovado` ou `Inspeção estática`. Sem evidência, use `**Resultado:** \-` e `**Status:** Não executado`. Nunca preencha `Aprovado` por inferência.

## Placeholders de imagem

O export do Google Docs gera imagens como referências sem definição (`![][image3]`), que marcam a posição das imagens para quando o texto voltar ao Drive.

- **Imagens existentes:** preserve `![][imageN]` exatamente como estão — sem alt text, sem renumerar, sem remover e sem criar definições `[imageN]: ...`.
- **Novas evidências esperadas** (prints de tela, arquivos gerados, logs): insira um placeholder no mesmo estilo, com alt text que descreva a tela ou arquivo, o recorte e os valores esperados:

  ```markdown
  ![Print do quadro Avarias do PTI no Portal, com a avaria criada mostrando Material Cost, Hora Homem 1 e Total Cost][image7]
  ```

- Numere a partir do maior `imageN` já existente no documento (+1), sem reutilizar números.
- Um placeholder não é evidência: o `Status` do caso continua `Não executado` até que o print real exista.

## Comandos contextualizados

Informe sempre o repositório/diretório e as pré-condições antes de apresentar comandos:

````markdown
Na raiz do repositório responsável, com os pré-requisitos descritos acima:

```sh
<comando conferido nos arquivos atuais>
```
````

O trecho acima é uma ilustração de formatação, não um comando para copiar nem placeholder autorizado para deixar em uma entrega final. Use valores ilustrativos claramente identificados quando necessário e nunca inclua credenciais reais.
