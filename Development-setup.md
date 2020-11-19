# Install node

Download and install the current version of node from the [official website](https://nodejs.org/en/) or install using a package manager (e.g., `brew install node`).

# Install VS Code

You can install VS Code from the [official website](https://code.visualstudio.com/). (I use [VSCodium](https://vscodium.com/), a project that provides pre-built binaries of VS Code without Microsoft telemetry/branding.)

Alternatively, use a package manager (e.g., `brew cask install vscodium`)

# Clone the design awareness app repository

```sh
$ git clone https://github.com/design-awareness/design-awareness-app
Cloning into 'design-awareness-app'...
$ cd design-awareness-app
$ code .
```

When VSCode opens, you may be prompted to install recommended extensions. Select **install**.

# Install dependencies

In VSCode, go to Terminal → New Terminal to open a terminal.

```
$ npm install
```

If it's the first time doing this, it will probably take a while.

# Run the development server

In VSCode's terminal, run the command:
```
$ npm run dev
```

If the build is successful, open a new browser tab to <http://localhost:5000/> to preview the app.

You should see a URL you can use to preview the app on other devices on the same network:
```
  Your application is ready~! 🚀

  - Local:      http://0.0.0.0:5000
  - Network:    http://192.168.1.128:5000
```

In this example, you can go to http://192.168.1.128:5000/ on your phone to preview the app.

Press Control-C in the terminal to stop the server.

# Troubleshooting

If you encounter the following error:
```
Cannot find any of modules: sass,node-sass

Error: Node Sass does not yet support your current environment: [...]
```

Try rebuilding dependencies by running `npm rebuild` then reload the VSCode window.

If this doesn't work, open a terminal and type `which node`. Copy the result, then open the VSCode settings and search for `svelte.language-server.runtime`. Paste the path to node as the value, then reload the VSCode window. (You might have to run `npm rebuild` again after that if the build fails.)