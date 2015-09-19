
## Yeoman?
> Yeoman(yo) is scaffolding tool for modern web application. Yo use _Grunt_ & _Bower_ tool.	

- __yo__ handles the scaffolding of the application
- _Grunt_ handle the automation of task
- _Bower_ is package manager for handling the dependencies.

### Installation

```bash
$ npm install -g yo

# verify yo is install properly
$ yo --version

# yo cli help 
$ yo --help


```	

### Installing Generator
_Yo_ works by using _generator_ to scoffold web application. You can install the _generator_ using NPM. Yo generator name start with _generator-_.

```bash
$ npm install -g generator-webapp

$ npm install -g generator-angular

$ npm install -g generator-knockout

#if you need help of install generator 
$ yo webapp --help    
#this will display help for generator-webapp

```

Generator can use grunt or gulp or any other build system.

Once generator is isntalled, create the directory for you application & run yo for project setup

```bash
$ mkdir myapp
$ cd myapp
$ yo angular
```


## Bower ??
> Bower is package manager for the web which allow you to easily manage dependencies for you application. This includes assets such as JavaScript, images and CSS.

Managing packages using Bower can be done using the commandline.

#### Installation
```bash
$ npm install -g bower
```

#### Usage
```bash
#bower cli help
$ bower --help

# Search for a dependency in the Bower registry.
$ bower search <dep>

# Install one or more dependencies.
$ bower install <dep> [..<depN>]

# List out the dependencies you have installed for a project.
$ bower list

# Update a dependency to the latest version available.
$ bower update <dep>

# install jquery
$ bower install jquery

```