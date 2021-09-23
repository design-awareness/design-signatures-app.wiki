# Install node

Download and install the current version of node from the [official website](https://nodejs.org/en/) or install using a package manager (e.g., `brew install node`).

# Install VS Code

You can install VS Code from the [official website](https://code.visualstudio.com/). (Or use [VSCodium](https://vscodium.com/), a project that provides pre-built binaries of VS Code without Microsoft telemetry/branding.)

Alternatively, use a package manager (e.g., `brew cask install visual-studio-code`)

# Clone the design awareness app repository

```sh
$ git clone https://github.com/design-awareness/design-signatures-app
Cloning into 'design-signatures-app'...
```

Launch VSCode and open your new `design-signatures-app` directory. You may be prompted to install recommended extensions. Select **install**. If not, open the extensions sidebar, search for `@recommended`, and install the recommended extensions.

# Install dependencies

In VSCode, go to Terminal → New Terminal to open a terminal.

```
$ npm ci
```

If it's the first time doing this, it will probably take a while.

# Run the development server

In VSCode's terminal, run the command:
```
$ npm run dev
```

(Alternatively, choose "dev" from the "npm scripts" panel in the Explorer sidebar.

If the build is successful, open a new browser tab to <http://localhost:5000/> to preview the app.

You should see a URL you can use to preview the app on other devices on the same network:
```
  Your application is ready~! 🚀

  - Local:      http://0.0.0.0:5000
  - Network:    http://192.168.1.128:5000
```

In this example, you can go to http://192.168.1.128:5000/ on your phone to preview the app.

Press Control-C in the terminal to stop the server.


---

# Git Workflow

How to launch a new feature with a pull request!

0. Before doing any work, make sure you're on `main` and up to date:
   
       git switch main && git pull

       # or, if you don't have `git switch`:
       git checkout main && git pull

1. Create a new branch locally (with `git switch -c`) to do development on. Choose a branch name that describes the feature you're working on, e.g., `new-project-card`

       git switch -c <BRANCH_NAME>

       # or, if you don't have `git switch`:
       git checkout -b <BRANCH_NAME>

2. Make your changes and commit as usual! If you're changing multiple things, consider breaking your change into multiple commits (ideally, one commit per "thing" changed).

3. Push the branch. The first time, you'll need to set the upstream branch with

        git push -u origin <BRANCH_NAME>

   but if you don't remember, you can just do `git push` and git will tell you what to do.

4. Github will give you a link you can use to create a pull request in the terminal, or you can go to the repo online and you should see a button at the top prompting you to create a pull request from the new branch. You can still make a pull request if your work is still in progress, just be sure create a "draft pull request" instead.

5. After a minute or two, Netlify will give you a link to the deploy preview in your PR. This is the link to share with others to view your changes in the app. This link will automatically update if you push additional commits to your branch!

6. Once you're ready, mark your PR ready for review. It will be reviewed and, hopefully, merged! 🚀