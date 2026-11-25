# Padrão editorial de documentação de tarefas

## Responsabilidades, não um template obrigatório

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

Convenções do formato:

- Os headings usam negrito (`# **...**`) e o escape do export do Google Docs (`\[`, `\]`, `\+`, `\<`, `\>`, `\-`). Preserve esse estilo ao escrever no documento; não normalize o Markdown.
- Solicitação e Análise são organizadas em **entradas H2 datadas** (`[24 de nov. de 2026]`). Um fato novo (resposta do cliente, nova decisão) vira uma nova entrada H2 datada, em vez de reescrever a anterior.
- A linha `**Por**:` vem logo abaixo do H1 de Análise, Solução, Testes, Homologação e Produção. Na Análise e na Solução o nome é um link vazio (`[Nome]()`), como vem do Google Docs.
- As linhas iniciadas por `::` são texto-guia do template. Ao preencher uma seção, substitua o texto-guia pelo conteúdo. Em Homologação e Produção, mantenha-o enquanto essas seções não forem autorizadas.
- Critérios de aceite ficam em `### **Critérios de Aceite**`, dentro da entrada H2 que registra a decisão.

Preserve a estrutura do documento real: ela prevalece sobre este esqueleto, inclusive em documentos antigos com outra hierarquia. Não mude o nível de headings por estética, não acrescente Apêndices por padrão e não renomeie Análise para outro termo sem aprovação. Para um documento novo, proponha a estrutura adequada e obtenha aprovação antes de criá-lo.

## Análise: o que precisa ser verdade

Descreva o contexto e a necessidade com critérios observáveis. Por exemplo, em uma tarefa cujo requisito confirmado é configuração por ambiente:

> A entrega precisa permitir configurar o destino da aplicação sem recompilar o artefato. Variáveis obrigatórias ausentes devem impedir a inicialização com mensagem que identifique a regra violada sem revelar o valor.

Se a única fonte for código que implementa esse comportamento, não atribua essa intenção ao solicitante. Escreva a inferência no diálogo de planejamento, peça confirmação se material e não a promova a critério confirmado por conta própria.

Use lista numerada quando ajudar a relacionar necessidades e solução, mas não imponha uma quantidade fixa de requisitos.

## Solução: como a entrega atende à necessidade

Explique a organização final, as decisões e seu efeito para o desenvolvedor. Para o requisito confirmado acima, se sustentado pelos arquivos atuais:

> A aplicação recebe a configuração pelas variáveis do processo. A validação ocorre antes da criação do contexto e interrompe a inicialização quando falta um campo obrigatório. Alterações na configuração do container exigem recriação; reiniciar o processo com o ambiente antigo não atualiza esses valores.

Esse texto descreve estado e funcionamento. “Primeiro alteramos o arquivo, depois tentamos duas abordagens e fizemos um commit” é histórico interno e deve ficar fora da tarefa.

Para entregas operacionais, inclua o necessário para compreender e usar a solução: requisitos, artefatos, configuração, modos, comandos, acessos e atualização. Para outras entregas, selecione os aspectos pertinentes. Não invente comandos, defaults ou garantias.

## Testes: precisão de evidência

| Fonte disponível | Formulação adequada | Conclusão indevida |
| --- | --- | --- |
| Leitura de script/configuração | “Inspeção estática confirmou que o comando está definido; execução não realizada.” | “Fluxo testado e aprovado.” |
| Log real de build com sucesso | “Build executado com sucesso, conforme o registro disponível.” | “Funcionalidade homologada.” |
| Desenvolvedor relata teste manual | “Validação manual informada pelo desenvolvedor: …” | Atribuir a execução ao agente ou inventar log/print. |
| Ausência de evidência | “Validação funcional pendente; não foi fornecida evidência de execução.” | Preencher sucesso para completar a seção. |

Comando, ambiente e resultado só devem ser descritos como executados quando constarem da evidência. Não insira dados fictícios em prints ou logs. Homologação e Produção continuam reservadas ao preenchimento manual, salvo autorização explícita para alterá-las.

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

- Quantidade de casos: a menor que cubra os critérios de aceite. Não crie casos de regressão por padrão; proponha-os no plano e deixe o desenvolvedor decidir.
- "Esperado" traz valores concretos sempre que possível (por exemplo, `HOURS = 1`), calculados a partir da regra da Análise.
- "Resultado" e "Status" seguem a tabela de precisão de evidência acima: `Não executado`, `Executado`, `Aprovado`, `Reprovado` ou `Inspeção estática`. Sem evidência, use "Resultado: -" e "Status: Não executado". Nunca preencha "Aprovado" por inferência.

## Placeholders de imagem

O export do Google Docs gera imagens como referências sem definição (`![][image3]`). Esses links "mortos" marcam a posição das imagens para quando o texto voltar ao Drive.

- **Imagens existentes:** preserve `![][imageN]` exatamente como estão, sem alt text, sem renumerar e sem remover. Não tente resolvê-las nem criar definições `[imageN]: ...`.
- **Novas evidências esperadas** (prints de tela, arquivos gerados, logs): insira um placeholder no mesmo estilo, com alt text que descreva o que o print deve mostrar, para que o desenvolvedor saiba qual captura fazer:

  ```markdown
  ![Print do quadro Avarias do PTI no Portal, com a avaria criada mostrando Material Cost, Hora Homem 1 e Total Cost][image7]
  ```

- Numere a partir do maior `imageN` já existente no documento (+1), sem reutilizar números.
- O alt text descreve a tela ou o arquivo, o recorte e os valores que devem aparecer. Não use textos genéricos como "print" ou "imagem".
- Um placeholder não é evidência: o Status do caso continua "Não executado" até que o print real exista.

## Conteúdo autossuficiente

Explique o contrato relevante no corpo. “Veja o README” sozinho não documenta a solução para quem ler no Google Docs. Links podem aprofundar ou fornecer apêndices; não precisam repetir todo arquivo de origem.

Identifique o contexto de comandos:

````markdown
Na raiz do repositório responsável, com os pré-requisitos descritos acima:

```sh
<comando conferido nos arquivos atuais>
```
````

O trecho acima é uma ilustração de formatação, não um comando para copiar nem placeholder autorizado para deixar em uma entrega final. Dê valores ilustrativos claramente identificados quando necessários e nunca use credenciais reais.

## Aprovação estrutural na prática

- Plano prevê “acrescentar `### Atualização` dentro de `## Solução`”: pode aplicar após cumprir o fluxo de planejamento aplicável, sem nova aprovação específica dessa subdivisão.
- Durante a redação surge vontade de criar `# Operação`: proponha título e posição e espere aprovação antes de alterar o documento.
- Chega uma resposta do cliente e o plano prevê registrá-la: crie uma nova entrada `## **\[<data>\] <assunto>**` no H1 correspondente, sem aprovação adicional e sem reescrever a entrada anterior.
- Renomear `### Atualização` para `### Manutenção`: exige aprovação, pois o nome de um heading existente está protegido.
- Documento novo sem estrutura fornecida: apresente o esqueleto H1 do formato Google Docs para aprovação, em vez de escrever o documento inteiro para revisão posterior.
- Usuário já aprovou explicitamente “renomeie `# Análise` para `# Análise e Solução` e remova `# Solução`”: essa decisão estrutural já está autorizada; cumpra as demais exigências de planejamento sem repetir a pergunta.
