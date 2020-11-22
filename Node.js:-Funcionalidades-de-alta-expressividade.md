O [Node.js](https://nodejs.org/en/) foi criado pelo pesquisador e engenheiro de software Ryan Dahl, no ano de 2009. A inspiração de Dahl surgiu ao observar a barra de progresso de upload de arquivos no Flickr (website de hospedagem e compartilhamento de fotos), e notar que o navegador não sabia o quanto do arquivo tinha sido, de fato, carregado, sendo necessário consultar o servidor web.  
O código-fonte do Node.js segue o modelo open source (código aberto) e é mantido atualmente pelo projeto [OpenJS](https://openjsf.org/) como parte da instituição [The Linux Foundation](https://pt-br.facebook.com/login/).

## Características e classificação

## Funcionalidades de alta expressividade

#### 1. Arrow Function, Partial Function e Currying

#### 2. Callbacks, Promises e Async/Await
**Callbacks** são funções contendo trecho de códigos executáveis que são passadas como argumento para outras funções, cujas chamadas ocorrem quando um evento é finalizado. Embora tenha destaque no Node.js por ser executado de forma assíncrona, esse mecanismo também está presente no contexto de programação síncrona. A diferença fundamental entre os dois modelos de execução é que na programação síncrona, as linhas de código são executadas sequencialmente, linha após linha, portanto, ao utilizar um callback que realiza uma tarefa computacionalmente custosa, existe uma perda relacionada ao tempo de execução do programa. Um exemplo desse tipo de atraso são as operações de I/O como leitura e escrita de arquivos no disco. Nesse caso, quando um callback é executado de forma síncrona, o programa aguarda o fim do bloqueio por I/O para executar a linha subsequente no código, até que a resposta da função de callback seja retornada. Uma solução para o caso apresentado, seria executar o programa separado por threads (programação multi-thread). Já na programação assíncrona em Node.js, esse bloqueio da thread principal não existe, pois as operação menos custosas são priorizadas, enquanto são resolvidas as operações de I/O por exemplo, que estariam bloqueadas no modelo síncrono. A grande desvantagem do uso das funções de callback de forma assíncrona se deve ao fato de que, quando encadeadas, trazem grande complexibilidade de leitura, entendimento e manutenção dos código. Além disso, pelo fato de serem assíncronas, o programador pode perder o controle do que está sendo executado. Esse efeito é conhecido como *“callback hell”*. Para minimizar o problema do callback hell, surgiram as Promises que serão abordadas a seguir. Abaixo está um exemplo de callback escrito em Node.js.

```javascript

// Importa o módulo para manipulação de arquivos.
const fs = require('fs')

// Imprime a string na tela.
console.log("Retorno 1")

// Função de retorno que imprime na tela
// o conteúdo recebido como parâmetro.
function callback(err, contents) {
    console.log(err, String(contents))
}

// Lê o arquivo e chama a função de retorno.
fs.readFile('./entrada.txt', callback)

// Imprime a string na tela.
console.log("Retorno 2")

// Imprime a string na tela.
console.log("Retorno 3")

```

Nesse exemplo, como a função de callback é chamada entre as linhas `console.log("Retorno 1")` e `console.log("Retorno 2")`, é de se esperar que o programa resolva primeiramente a leitura do arquivo e então siga a execução sequencial. Contudo, é possível reparar que a saída apresentada no terminal, imprime o conteúdo do arquivo por último. Isso significa que o node não bloqueou a execução principal, mas deu prioridade a execução das operações menos custosas (imprimir o conteúdo na tela demora menos do que carregar um arquivo do disco). Dessa forma o programa não precisou aguardar uma resposta à uma requisição mais demorada, para seguir executando as demais linhas de código.  

As **Promises** são objetos JavaScript que representam um valor de retorno disponível no presente, no futuro ou nunca, podendo ser resolvida (com sucesso) ou rejeitada (com erro). A resolução e rejeição da promessa são métodos de callback implementados para tal objeto. Enquanto na implementação dos callbacks as funções serão chamadas de volta ao término de um evento, com o uso de promises, o programa retorna de imediato uma promessa de que um valor pode ser retornado ou não. Uma boa analogia para entender o conceito das promises são as filas de atendimento de estabelecimentos, onde você, ao invés de ser atendido diretamente, recebe uma senha (promessa) para ser chamado depois. A desvantagem  da implementação usando promises é similar a descrita nos callbacks, isto é, quando usadas de forma encadeada entre diversas funções, tornam o tratamento de erros e a legibilidade do código bastante complexa. Tratar essa complexidade, é o grande desafio na programação assíncrona e nesse contexto é que o Async/Await ganha destaque. Abaixo está um exemplo de promise desenvolvida em Node.js.

```javascript

const fs = require('fs')

console.log("Retorno 1")

const readFile = file => new Promise((resolve, reject) => {
  fs.readFile(file, (err, content)) => {
    if (err) {
      reject(err)
    } else {
      resolve(contents)
      }
  })
})

readFile('./entrada.txt').then(contents => {
  console.log(String(contents))
})

console.log("Retorno 2")

console.log("Retorno 3")

```

No exemplo acima, é instanciado o objeto Promise em uma arrow function que recebe como parâmetro o arquivo que se deseja ler. Ao instanciar essa promessa, também são declaradas as funções de callback resolve e reject. Quando a leitura do arquivo é executada no trecho `readFile(‘./entrada.txt’)`, caso ocorra uma exceção, a promessa é rejeitada retornando um erro. Caso contrário, a promessa será resolvida (then), devolvendo o conteúdo do arquivo carregado. Pela resultado da execução, podemos notar que assim como nos callbacks, a assincronia se mantém com o uso das promises.

**Async/Await** consiste em uma abstração sintática, de alto nível, das Promises (também chamada de “açúcar sintático”) que permite ao programa aguardar as chamadas realizadas aos métodos assíncronos. Dessa forma, as funções com o prefixo “async” são decoradas, e toda função “async” pode ser esperada (await). É importante destacar que ao utilizar os comandos async e await, todos os retornos são promises, pois a grande vantagem dessa abordagem é fazer com que um código executado de forma assíncrona pareça um código síncrono, tornado o programa mais legível, com a manutenção facilitada e próximo de uma abordagem mais tradicional de programação. Abaixo está um exemplo utilizando async/await em Node.js.

```javascript

const fs = require('fs')

console.log("Retorno 1")

const init = async() => {
    const contents = await readFile('./entrada.txt')
    console.log(String(contents))
}

console.log(init())

console.log("Retorno 2")

console.log("Retorno 3")

```
O resultado da execução do programa exemplo acima, é o mesmo quando executado utilizando callbacks e promises. No trecho `const init = async() => {...}`, é declarada uma função assíncrona anônima (async()), cuja execução retorna  o conteúdo do arquivo. Porém, a função aguarda (await) a leitura completa no disco para finalizar a execução do programa. Note que a linha de execução principal também não foi bloqueada nesse caso e o resultado permanece imprimindo o conteúdo do arquivo por último, por ser a operação computacionalmente mais custosa. Vale ressaltar que entre os comandos `console.log(“Retorno 1”)` e `console.log(“Retorno 2”)` existe `console.log(init())` que na saída do terminal é impresso como uma promessa pendente. Isso demonstra que Async/Await é uma abstração sintática em cima das promises, capaz de deixar o código mais legível, facilitando o entendimento das operações assíncronas.

###### ASYNC/AWAIT EM APLICAÇÕES REAIS...

## Referências
