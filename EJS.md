# What is EJS?

EJS stands for Express JavaScript. It is a templating language/engine that allows us to generate HTML markup with JavaScript. We install it as a dependency just like the others we've learned about.

## Setting up
### In server.js:
Use `app.set('view engine', 'ejs')`

## Inserting values into views
### In server.js:
`app.get('/', function(request, response) {
response.render('index', {key: value});
});`
### In index.ejs:
EJS tag looks like: `<% key %>` 

## Loops & Arrays
We can add data obtained by looping over arrays in server.js to our index.ejs using the same EJS tags, within which we will place our loops. See [here](https://scotch.io/tutorials/use-ejs-to-template-your-node-application) for usage.
