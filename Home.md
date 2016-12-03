Como fazer uma API Rest do sucesso em NODE JS.
Inicialmente é necessário abrir o terminal de comando e inserir o seguinte comando:

`NPM INIT`

Criando assim seu package.json. Em seguida será inserido no package.json as bibliotecas que serão necessárias para a implementação da API Rest do sucesso. Então as bibliotecas utilizadas serão:

`"body-parser"`
`"express"`
`"method-override"`
`"mongoose"`


Para inserir essas bibliotecas no Package.json, será utilizado o seguinte comando:

`npm install  --save  “nome da biblioteca”`

Para deixar sua API Rest do sucesso bem estruturada, crie as seguintes pastas:

`controller`
 `models`
 `routes`
***

Na pasta models, será criada o modelo de uma collection do mongoose, que servirá para manipular os dados, chamado de exemplo.js.

> > > > > > var mongoose = require('mongoose');
> > > > > > var exemplo = new mongoose.Schema({
> > > > > >     exemplo:{type: String, required: true, unique: true}
> > > > > > });
> > > > > > mongoose.model('exemplo', exemplo);




