O [Node.js](https://nodejs.org/en/) foi criado pelo pesquisador e engenheiro de software Ryan Dahl, no ano de 2009. A inspiração de Dahl surgiu ao observar a barra de progresso de upload de arquivos no Flickr (website de hospedagem e compartilhamento de fotos), e notar que o navegador não sabia o quanto do arquivo tinha sido, de fato, carregado, sendo necessário consultar o servidor web.  
O código-fonte do Node.js segue o modelo open source (código aberto) e é mantido atualmente pelo projeto [OpenJS](https://openjsf.org/) como parte da instituição [The Linux Foundation](https://pt-br.facebook.com/login/).

## Características e classificação

## Funcionalidades de alta expressividade

#### 1. Arrow Function, Partial Function e Currying

#### 2. Callbacks, Promises e Async/Await
**Callbacks** são funções contendo trecho de códigos executáveis que são passadas como argumento para outras funções, cujas chamadas ocorrem quando um evento é finalizado. Embora tenha destaque no Node.js por ser executado de forma assíncrona, esse mecanismo também está presente no contexto de programação síncrona. A diferença fundamental entre os dois modelos de execução é que na programação síncrona, as linhas de código são executadas sequencialmente, linha após linha, portanto, ao utilizar um callback que realiza uma tarefa computacionalmente custosa, existe uma perda relacionada ao tempo de execução do programa. Um exemplo desse tipo de atraso são as operações de I/O como leitura e escrita de arquivos no disco. Nesse caso, quando um callback é executado de forma síncrona, o programa aguarda o fim do bloqueio por I/O para executar a linha subsequente no código, até que a resposta da função de callback seja retornada. Uma solução para o caso apresentado, seria executar o programa separado por threads (programação multi-thread). Já na programação assíncrona em Node.js, esse bloqueio da thread principal não existe, pois as operação menos custosas são priorizadas, enquanto são resolvidas as operações de I/O por exemplo, que estariam bloqueadas no modelo síncrono. A grande desvantagem do uso das funções de callback de forma assíncrona se deve ao fato de que, quando encadeadas, trazem grande complexibilidade de leitura, entendimento e manutenção dos código. Além disso, pelo fato de serem assíncronas, o programador pode perder o controle do que está sendo executado. Esse efeito é conhecido como “callback hell”. Para minimizar o problema do callback hell, surgiram as Promises que serão abordadas a seguir. Abaixo está um exemplo de callback escrito em Node.js.

```javascript
const fs = require('fs')

console.log("Retorno 1")

function callback(err, contents) {
    console.log(err, String(contents))
}

fs.readFile('./entrada.txt', callback)

console.log("Retorno 2")

console.log("Retorno 3")
```

Nesse exemplo, como a função de callback é chamada entre as linhas ```javascript console.log("Retorno 1")``` e ```javascript console.log("Retorno 2")```, é de se esperar que o programa resolva primeiramente a leitura do arquivo e então siga a execução sequencial. Contudo, é possível reparar que a saída apresentada no terminal, imprime o conteúdo do arquivo por último. Isso significa que o node não bloqueou a execução principal, mas deu prioridade a execução das operações menos custosas (imprimir o conteúdo na tela demora menos do que carregar um arquivo do disco). Dessa forma o programa não precisou aguardar uma resposta à uma requisição mais demorada, para seguir executando as demais linhas de código.

## Referências
