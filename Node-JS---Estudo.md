## Introdução
NodeJS é um framework Javascript que permite a execução e manipulação de dados Javascript no lado servidor. Assim como no javascript puro, NodeJS também é todo baseado em eventos.

Esse framework é bastante rápido devido a engine que executa (Google Chrome V8 engine) e ao não bloqueio da execução do código (uso de eventos e callbacks).

NodeJS é um framework muito pequeno e grande parte disso se dá pelo fato dele não ter muitas funcionalidades em seu core. Entretanto, NodeJS é extremamente extensível, e possuindo muitas funcionalidades separadas em **módulos**. Os módulos nada mais é do que funcionalidades encapsuladas com um único propósito.

## Criando Servidor
Para criar um servidor, basicamente é preciso importar o módulo **HTTP** e chamar a função responsável por criar o servidor.
```
var http = require('http');
var server = http.createServer(function(req, res){...});
```
Essa função retorna um objeto servidor no qual é possível inicializá-lo para escutar uma porta especifica.
```
server.listen(3000);
```
Isso já é suficiente para termos um servidor NodeJS rodando.

## Importando módulo
Como visto anteriormente, um para importar um módulo basta chamar a função **require** passando o módulo a ser importado. Caso o módulo seja próprio do projeto, basta informar o path do módulo juntamente com o nome do arquivo.
```
require('nomde_do_module')
```
**PS**: Para importar um módulo próprio, a pasta deve ser reerenciada com base no caminho no qual se deseja importar o módulo. Outro ponto importante é que não precisa colocar a extensão **.js** ao importar o módulo.
EX: 
```
require('../pasta_fora_da_pasta_onde_esta_o_arquivo/pasta_do_modulo/nome_do_modulo');
```

## Criação de um módulo
Qualquer arquivo **.js** pode ser um módulo, basta ter métodos/funções para serem acessadas por arquivos externos.

Para exportar uma função basta usar o seguinte comando:
```
exports nome_da_funcao = nome_da_funcao
```

## NPM (Node Package Manager)
NPM é um framework para auxiliar a instalar novos módulos na aplicação.

NPM é bastante ativo na comunidade e eventualmente há novos módulos sendo criados e disponibilizados para download.

### Alguns comandos básicos com NPM:
- ```npm search postgresql```: pesquisando pelo módulo postgresql;
- ```npm install postgresql```: instalando o postgresql na pasta padrão do NodeJS (node_modules) na máquina;
- ```npm install postgresql --save```: instalando postgresql na pasta **node_modules** do projeto. Esse comando também incluirá a dependência do módulo no arquivo **package.json**, responsável por configurar as dependências do projeto;

## Express
Express é um framework baseado em um conjunto de **middlewares**, onde é possível montar aplicações usando apenas o essencial. Cada pedaço desses **middlewares** podem se comunicar entre si e serem chamados de forma encadeada, pois todos seguem o mesmo padrão de configuração.

Para utilizar o Express, é preciso importá-lo como dependência do projeto. Isso pode ser feito através do seguinte comando:
```
npm install express --save
```
Ao utilizar Express, a forma de subir o servidor muda. O próprio Express tem uma função específica para criar o servidor.
```
var app = require('express');
app.listen(3000);
```

Como os **middleware** do Express são criados para se comunicar entre si, eles utilizam o mesmo padrão de parâmetros recebidos nas funções, que servem para receber dados para execução e/ou executar algo após a conclusão de um processamento, por exemplo. São eles:
- **err**: erros retornados da função
- **req**: request da requisição
- **res**: response da requisição
- **next**: função de callback

**PS**: Esse framework é bastante utilizado para auxiliar o controle de rotas com NodeJS.

## Templates
É possível usar templates para injetar os códigos HTML que se deseja exibir nas páginas. Os templates podem ser criados usando linguagens como: JSP, EJS, Jade, HAML, etc.

### EJS (Embedded JavaScript)
Assim como o Express, o EJS não vem por padrão no NodeJS. Com isso, é preciso importá-lo para poder utilizar.

Com o EJS, é possível incluir o código HTML em um arquivo separado e passar os valores a serem exibidos através de parâmetros.

O envio desses dados podem ser realizados através do seguinte comando:

```res.render("arquivo.ejs", {foo: req.params.foo});```: envio do parâmetro *foo* para o arquivo *arquivo.ejs*;


```<p> Exibindo parâmetro passado: <%= foo %> </p>```: conteúdo HTML com a marcação que irá receber a informação do parâmetro passado;