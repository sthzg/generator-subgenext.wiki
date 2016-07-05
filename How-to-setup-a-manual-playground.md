This page shows how to setup a playground for working with `generator-subgenext`. Please keep in mind, that this is only a POC branch and things are rough around the edges (e.g. working with locally installed packages only at the moment).

Make sure you have Node>=6 and the latest Yeoman Cli installed. 

### Installing generator-subgenex

Checkout the `proof-of-concept` branch into a directory of your choice and `npm link` it so that the generator is globally available.

```sh
▶ git clone git@github.com:sthzg/generator-subgenext.git
▶ cd generator-subgenext
▶ npm link
```

Running `$ yo` should list `Subgenext` in the list of available generators now.

### Setting up a playground

Let's start by installing a dummy generator and a dummy sub generator

```sh
# create a directory and cd into it
▶ cd my-playground && cd $_

# install our dummy host generator (normally this would be your angular. react, electron, whatever gen)
▶ npm i generator-yoburger --save-dev

# run locally installed generator to create some files
▶ yo ./node_modules/generator-yoburger

# next we install an external subgen for the yoburger generator
▶ npm i -D contrib-subgen-yoburger-bbq
```

Due to the way the early prototype resolves installed packages, we need to add the host generator as a dependency into `package.json`. This is accomplished by the *--save-dev* flag. Your `devDependencies` section in *package.json* should look like so:

```
"devDependencies": {
  // ...
  "generator-yoburger": ">=0.0.1"
}
```

### Testing things out

```sh
# change back into the directory you've created above
▶ cd my-playground

# list installed external subgens
▶ yo subgenext
Found 1 sub generator
(1) contrib-subgen-yoburger-bbq		(not activated)

# activate the bbq subgen
▶ yo subgenext:activate bbq
   create node_modules/generator-yoburger/extgens/bbq/index.js

# check that this actually runs
▶ yo yoburger:bbq
Let's BBQ

# that's too much fun, deactivate it
▶ yo subgenext:deactivate bbq
```

