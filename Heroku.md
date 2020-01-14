# Deploy to Heroku: Step By Step

[https://howtonode.org/deploy-blog-to-heroku](Click for Detailed Examples of Each Step)

1. Create a JavaScript File
2. In your terminal, run `node [filename].js`
3. Login to Heroku from terminal. Run `heroku login`
4. Inside of your project's js file, declare the following:
`var http = require("http");
var fs = require("fs");
var path = require("path");
var mime = require("mime");`
5. Create a package.json file and fill it appropriately.
6. In your terminal, run `npm install`
7. Inside of your project's js file, write a function to send a 404 error when needed.
8. Write a sendpage function to write the header and send contents of the file.
9. Write a function to determine whether the page will run send404 or sendpage
10. Create and start the server.
11. Create HTML and CSS
12. Start your server. One more time, run `node [filename].js`
13. Navigate to your project folder in terminal.
14. Run `git.init` to initialize
15. Run `git add .` and `git commit -m "[message]"` just like we do to deploy to GitHub
16. Run `heroku create`
17. Run `git push heroku master`
18. Rename your server (it will be given a default name initially) by running `heroku apps:rename [name]`
19. Run `heroku open` to run the app in your browser
