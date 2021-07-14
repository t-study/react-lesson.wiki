# ReactJS | Setting up Development Environment

## # Install Softwares
### Node.js for NPM
1. Download [Node.js](https://nodejs.org/en/download/) & Install
2. Test on Command Prompt
```shell
/> npm -v
6.14.13
```

### Git Client
1. Download [Git CLI](https://git-scm.com/downloads) & Install
2. Test on Command Prompt
```shell
/> git --version
git version 2.32.0.windows.2
```

### Visual Studio Code
#### Code editor
1. Download [Visual Studio Code](https://code.visualstudio.com/Download) & Install
2. Run

#### VSCode Extensions

### Tools
* [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
 Chrome extension for React. Adds React debugging tools to the Chrome Developer Tools


## # Create project using create-react-app
1. Create react project
```shell
/react-workspace/> npx create-react-app react-lesson
```
2. Run
```shell
/react-workspace/> cd react-lesson
/react-lesson/> npm start

Compiled successfully!
You can now view react-lesson in the browser.
  Local:            http://localhost:3000
  On Your Network:  http://192.168.10.101:3000
```

## # Working with Git
1. Initializing Git with branch
```shell
/react-lesson/> git init -b {YourBranchName}

Initialized empty Git repository in D:/react-workspace/react-lesson/.git/
```
2. Connect with the repository
 Get repository uri from GitHub: https://github.com/t-study/react-lesson.git
Connect to the repository
```shell
# add remote url
/react-lesson/> git remote add origin https://github.com/t-study/react-lesson.git

# check remote url
/react-lesson/> git remote -v
origin  https://github.com/t-study/react-lesson.git (fetch)
origin  https://github.com/t-study/react-lesson.git (push)

# add user info
/react-lesson/> git config --global user.email "{YourEmail}"
/react-lesson/> git config --global user.name "{YourName}"

# check user.email
/react-lesson/> git config user.email
```

3. Add files and commit, push
```shell
/react-lesson/> git add --all
/react-lesson/> git commit -m "Initial commit"
/react-lesson/> git push origin {YourBranchName}
```
