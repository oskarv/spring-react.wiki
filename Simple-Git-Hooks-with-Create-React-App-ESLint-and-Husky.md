## General guide on setting ESLint and Husky in your react project

First step is configuring eslint for you project. Only precondition is having Node installed on your machine.

1) Install eslist globally by running "npm install -g eslint"  

2) Navigate to src/ directory, which is directory where package.json file is located.  

3) run "eslint --init" <br />
   Answer question about your eslint usage, framework you are using, code style etc <br />
   Set of questions is changing over time as eslint evolves so i'm not gonna post them here, since in a few months <br />
   they will probably be outdated. <br />
   You can play if safe and choose all defaults. <br />

4) Install eslint plugin for react "npm install -g eslint-plugin-react" <br />

5) Running init script created eslint config file in your src/ directory called .eslintrc.* ( * depending on config <br />
   format you choose when answering questions on step 3, i recommend json format ) <br />
   There are few customization we need to do in .eslintrc.* file  <br />
   1) In "env": section add _jest_ , not adding jest will make eslint error out on jest specific functions <br />
      like _describe_ and _it_: <br />
      "env": { <br />
         "browser": true, <br />
         "es6": true, <br />
         **"jest": true** <br />
       } <br />
   2) In "extends": section add "eslint:recommended" and "plugin:react/recommended" : <br />
        "extends": [ <br />
          "standard", <br />
          **"eslint:recommended",** <br />
          **"plugin:react/recommended"** <br />
        ], <br />
   3) Add any custom rules you want/need in "rules": section, here is [the list](https://eslint.org/docs/rules/) <br />
      off all eslint rules, bellow is an example off adding rule that semicolon is mandatory: <br />
      "rules": { <br />
        **"semi": [2, "always"]** <br />
      } <br />

6) Now you should be set and you can run eslint on your project. Navigate to src/ directory, open terminal <br />
   and run `eslint src/**/*.js` <br />
   You should see number of errors and warnings, fix them by running elsint fix script: `eslint --fix src/**/*.js` <br />
   This will fix almost all errors and warnings, if there are any left you have to manually fix them. <br />
   That should be really easy since eslint gives you exact line and descriptive/googleable error about whats wrong. <br />
   One example (and probably the only one) that you have to manually fix is serviceWorker.js file that <br />
   create-react-app creates, it will have few console related error that you can fix <br />
   by adding /* eslint-disable no-console */ on top of the serviceWorker.js file. <br />

7) You don't really want to always run linter manually from terminal, add npm scripts that run linter: <br />
   Open package.json file, in "scripts": section add new eslint scripts <br />
     "scripts": { <br />
       ... <br />
       "lint": "eslint src/**/*.js", <br />
       "lint:fix": "eslint --fix src/**/*.js" <br />
     }, <br />
   You can run these scripts with npm by running: **npm run lint** and **npm run lint:fix** <br />

### Git Hook with Husky

You should be all set on ESLint at this point, right now it's really easy to set up Git Hooks using Husky.  <br />

1) Install Husky: navigate to src/ directory, open terminal and run "npm install husky --save-dev" <br />

2) Add "husky": section in package.json <br />
```
  // package.json
  {
    "husky": {
      "hooks": {
        "pre-commit": "npm run lint",
        "pre-push": "npm run test"
      }
    }
  }
```

3) Now we have Git Hooks for commit and push actions. Every time you run `git commit` Husky will run "pre-commit" script so it will run "npm run lint", it will only let you commit your changes if validation passes. <br /> 
Same goes for `git push` Husky will run "pre-push" script that runs "npm run test" and lets you push only if all tests are passing.

4) **Optional** What if we want to run both test and lint scripts pre commit or pre push? <br>  
   We can do that by adding new script in package.json: <br />
```
  // package.json
  {
    "scripts": {
      ...
      "test:all": "set CI=true && react-scripts test && npm run lint",
    }
  }
```
Setting CI=true is for making sure jest runs tests only ones and not run them in watch mode, since watch mode does not make sense for git hooks. Syntax above is for windows, on mac it should be something like:  <br />
`"test:all": "CI=true react-scripts-ts test && npm run lint"`
Now all we need to do is pass new script in pre-commit or pre-push hook in package.json
```
  // package.json
  {
    "husky": {
      "hooks": {
        "pre-commit": "npm run lint",   // only lint on commit
        "pre-push": "npm run test:all"  // run new script on push
      }
    }
  }
```
