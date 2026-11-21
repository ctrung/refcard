# Commands learned in Pro Angular 16 (2024)

```sh
npm install bootstrap@5.2.3
npm install --global @angular/cli@16.0.0    # ng is the angular development tools
npm install --save-dev json-server@0.17.3   # --save-dev : only for local development, not shipped for production

ng add @angular/material@16.0.0 --defaults  # ng add is like npm install but also run an installation script (create folders, edit files, etc...)
                                            # angular-material is a styling module, https://fonts.google.com/icons

ng new todo --routing false --style css --skip-git --skip-tests  # create a project

ng config projects.Primer.architect.build.options.styles '["src/styles.css", "node_modules/bootstrap/dist/css/bootstrap.min.css"]'      # linux shell command
ng config projects.Primer.architect.build.options.styles '[""src/styles.css"", ""node_modules/bootstrap/dist/css/bootstrap.min.css""]'  # windows powershell command

ng serve         # run the project
ng serve --open  # also open the browser

npm run json      # run the json script defined in package.json
>  "scripts": {
>    "ng": "ng",
>    "start": "ng serve",
>    "build": "ng build",
>    "watch": "ng build --watch --configuration development",
>    "test": "ng test",
>    "json": "json-server data.js -p 3500 -m authMiddleware.js"
>  },


```
