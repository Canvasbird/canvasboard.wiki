## Cloning Canvasboard frontend

Prerequisites checklist:

- [ ] **Git**

Before cloning the project locally make sure git is installed in your local system. See more on how to install git.
<a href="https://git-scm.com/book/en/v2/Getting-Started-Installing-Git">See here<a/>



- [ ] **NodeJS and NPM**

Make sure NodeJS is installed (LTS preferred) provided in the official web page. <a href="https://nodejs.org/en/">See here<a/>

To verify NodeJS is installed, type the following command to check the node version
```bash
node -v
```
To verify NPM version is installed, type the following command to check the npm version
```bash
npm -v
```

- [ ] **Angular CLI**

Make sure angular CLI is installed globally.<a href="https://cli.angular.io/"> See here<a/>

Type the following command to install Angular CLI
```bash
npm install -g @angular/cli
```

Type the following command to check the Angular ng version
```bash
ng –version
```
### Cloning the repository
Step 1: Clone the repository at your desired workplace directory
```bash
git pull https://github.com/Canvasbird/canvasboard.git
```

Step 2: Change the directory to canvasboard
```bash
cd canvasboard
```

Step 3: Install all the required modules and dependencies. ( Make sure you are in the root directory )
```bash
npm install
```

Step 4: Once node modules are installed, Serve the application locally with polling value 2000
```bash
ng serve -o --poll=2000
```
Yayy!🌼 Your application is served locally in localhost:4200🚀