# ReactJS | Setting up Development Environment

## # Install Softwares
### Node.js for NPM
1. Download [Node.js](https://nodejs.org/en/download/) & Install
2. Test on Command Prompt
```bash
/> npm -v
6.14.13
```

### Git Client
1. Download [Git CLI](https://git-scm.com/downloads) & Install
2. Test on Command Prompt
```bash
/> git --version
git version 2.32.0.windows.2
```

### Visual Studio Code
#### Code editor
1. Download [Visual Studio Code](https://code.visualstudio.com/Download) & Install
2. Run

#### VSCode Extensions
*  ES7 React/Redux/GraphQL/React-Native snippets
*  Bracket Pair Colorizer
*  Auto Rename Tag
* Prettier - Code formatter


### Tools
* [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
 Chrome extension for React. Adds React debugging tools to the Chrome Developer Tools
* [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en) Chrome extension for Redux.
  * When creating store, you have to add the code below. `window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()`
```javascript
const store = createStore(reducers, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__());
```

## # Create project using create-react-app
1. Create react project
```bash
/react-workspace/> npx create-react-app react-lesson
```
2. Run
```bash
/react-workspace/> cd react-lesson
/react-lesson/> npm start

Compiled successfully!
You can now view react-lesson in the browser.
  Local:            http://localhost:3000
  On Your Network:  http://192.168.10.101:3000
```

## # Working with Git
1. Initializing Git with branch
```bash
/react-lesson/> git init -b {YourBranchName}

Initialized empty Git repository in D:/react-workspace/react-lesson/.git/
```
2. Connect with the repository
 Get repository uri from GitHub: https://github.com/t-study/react-lesson.git
```bash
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
```bash
/react-lesson/> git add --all
/react-lesson/> git commit -m "Initial commit"
# create branch
/react-lesson/> git checkout -b {YourBranchName}
/react-lesson/> git push origin {YourBranchName}
```

4. Add tag
```bash
/react-lesson/> git tag -a "(khwon)Lesson.12" -m "Lesson.12 Props"
/react-lesson/> git push origin --tags
```

5. Get project from Git

* clone: Clone a repository into a new directory
```bash
# clone project
/> git clone {repo_url}
# clone project into new folder
/> git clone {repo_url} {folder_name}
# clone with tag name, branch name
git clone --branch {tag_name} {repo_url}
```

* checkout: Switch branches or restore working tree files
```bash
/> git checkout {existing_branch}
/> git checkout tags/{tag} -b {existing_branch}
```

6. Tips
* Changing the latest Git commit message
```bash
/> git commit --amend -m "New message"
/> git push --force {repository-name} {branch-name}
```
