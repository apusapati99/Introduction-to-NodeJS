## Introduction to Node JS

- Introduction to Node JS
  ### Node JS is an JavaScript Environment that executes the JavaScript code outside a browser.
- Why Node Js
  ### Cross Platform(Windows, MAC, Linux), Huge number of third party packages, Open Source, Huge Community.
- Running JS Outside Browser
  - Node REPL
    ### Node REPL is an interactive shell that processes the Node JS expressions.
  - Node CLI
    ### We can write javascript code into a separate file and run the code using Node Js CLI(Command Line Interface).
- Modules
  ### In NodeJs each JavaScript file is treated as separate Module.These are known as Common JS / Node JS Modules.
  - Common JS Modules
    - Default Exports
      - module.exports
        ### module.exports is an object that is included in every JavaScript file in the NodeJs Application by default.
    - Named Exports
      - exports
    - Importing Modules
      - requires()
        ### The require function in the Node JS application is used to import external modules, libraries and file. Their functionality can reused, enabling modular, maintainable and organized code.
  - Common JS Modules
    - Default Exports
      - module.exports
        ### module.exports is the default exports in Common JS modules. We can have only one default export per module.
    - Named Exports
      ### on module.exports object we have multiple set of properties. we can have multiple named exports per module.
      - exports
    - Importing Modules
      - requires()
  - Modern JS Modules
    - ES6 Modules
      ### in 2015, a new version of JavaScript(ES6) introduced modules officially. These are known as ES6 Module(ECMA Script Modules).
      ### Every ES6 modules in Node JS should be named with .mjs extension.
      ### The export and import keywords are introduced for exporting and importing one or more members in the module.
      - Exports
        - Default Exports
        - Named Exports
