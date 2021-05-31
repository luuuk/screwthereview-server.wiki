Welcome to the Screw the Review Developer Guide! This guide is intended for developers that would like to contribute to the server code base for our application. This server deploys to Heroku at hidden-mesa-04199.herokuapp.com and has no frontend - it is designed to be interacted with as an API. This guide will show you two options for utilizing the server. For more information about the Screw the Review app, client code, and the Wiki pages for the front-end, please visit the repository at <https://github.com/mackenzieleach/screwthereview>. 

&nbsp;

## Client Repository
**Screw the Review Client:**  Screw the Review has a client with repository code hosted at <https://github.com/mackenzieleach/screwthereview>. After completing this guide, you can follow the developer guide for the client code located at <https://github.com/mackenzieleach/screwthereview/wiki/Screw-the-Review:-Developer-Guide> to set up a local development environment for that repository if you'd like to contribute to the client codebase.

&nbsp;

## Source Code
To obtain the source code for this repository:
1. **Create a GitHub Account:** If you do not have a GitHub Account, you will need to create one to be able to clone the repository. Navigate to <https://github.com/> and create an account. You will want to save your username and password as these will be needed later in cloning a repository. 
1. **Clone the Repository:** You will need to clone the repository to your local machine. Open the command line and change to the directory you would like the repository code to be placed in. Once in the directory, run the command `git clone https://github.com/luuuk/screwthereview-server.git`. If this is your first time cloning a repository from GitHub, you will be prompted to enter your username and password before proceeding.


&nbsp; 

## Repository Structure
This section provides more details about each component of the server repository. For more information about the client repository, please visit the developer guide located at <https://github.com/mackenzieleach/screwthereview/wiki/Screw-the-Review:-Developer-Guide>.   
  - **.github/workflows**: This folder contains the YAML scripts that run GitHub Actions for this repository. 
  - **__tests__:** This directly contains all of the testing files for this application written with the Jest testing framework.  
  - **src:** This directory contains the code for the server. The file `app.js` contains the main logic for the server endpoint that is used by the client code. 
  - **.env:** This file is a template indicating where a developer can add their own Yelp Fusion API key for development. It is ignored by git  - you should not push your private API key to our public repo!
  - **.eslintrc.json:** This file configures the Eslint linter to enforce the [Airbnb JavaScript Style Guide]((https://github.com/airbnb/javascript))
  - **package.json**: This file specifies all of the dependencies that are required and allows them to be automatically built when the website is deployed without manual installation scripts. The commands you can use to start, test, and build the application from the CLI are defined within this file. 
  - **yarn.lock:** This file is auto-generated as dependencies are added and should not be edited.

&nbsp; 

## Building & Running the Software
This section will walk through two options for interacting with the server endpoint:

&nbsp; 

### Option 1: API Call to Deployed Server
This option is best for those wanting to understand data returned by the server without setting up a local development environment. You will want to use the second option if you'd like to contribute to the code base. To use this option, make a GET request to the endpoint on Heroku,  <hidden-mesa-04199.herokuapp.com>. The parameters for this API Call are:

&nbsp;  

**Name** | **Type** | **Status**
------------ | ------------------------|------------
location | String | Required
categories | String[]| Optional   
radius | String (X mi) | Optional
keywords | String | Optional
price | int (1 - 4) | Optional

&nbsp; 

For this option, we recommend using Postman to make and explore the data returned by the API call. For more information on using Postman, please visit <https://www.postman.com/>.

An example call using the curl command would be: 

`curl --location --request GET 'localhost:5000/' \
--header 'location: seattle'`

&nbsp; 

### Option 2: Local Development
If you would like to spin up the server locally, you can follow the steps below. This is the best option for developers interested in contributing to the code base or for those that would like to explore the code in-depth.

&nbsp;

#### Step 1: Heroku CLI: 
To access the server locally, you will need to install the Heroku Command Line Interface (CLI). 
- To install on Mac, use the command `brew tap heroku/brew && brew install heroku`. 
- To install on Windows, visit the [Heroku CLI Page](https://devcenter.heroku.com/articles/heroku-cli), select the appropriate installer for your machine, and follow the installation prompts. 

&nbsp;

#### Step 2: Yelp Fusion API Key
You will also need to obtain a Yelp Fusion API key to develop locally. 
- Navigate to <https://www.yelp.com/developers/documentation/v3> and select `Create App` from the menu on the left under `General`. You will be prompted to create an account or log in to your existing Yelp Account. 
- Fill out the requested information about Screw the Review and submit the application.
- On the left-hand side menu, you will now see the `Manage App` option. Select this and move down the page to the `Yelp Developer Beta Program`. You will need to follow the steps to enroll in the program.
- At the top of the `Manage App` page, you will now see your Yelp Fusion API key. 
- Open the .env file and replace `<YOU_API_KEY>` with your Yelp API key. Heroku will read this and use it for testing local requests on the server.  

&nbsp; 

#### Step 3: Local Development
1. **Install Git for GitBash:** To eliminate issues with OS dependent commands, we recommend using GitBash to follow this guide. You can follow the instructions to download Git at <https://git-scm.com/downloads>, which will install the GitBash terminal. 
1. **Install Yarn via NPM:** Running the command `npm install yarn` will add the yarn package manager that is used in this project to install all dependencies.
2. **Install Dependencies:** Running `yarn install` will install all dependencies listed in the package.json file that will be needed for development. If you are using Mac, you will need to run the command `brew install yarn`. For information about yarn's command-line interface, visit their documentation: <https://classic.yarnpkg.com/en/docs/cli/>.
3. **Check out a New Branch:** You will need to check out a new branch by using the command `git checkout -b <branch-name>`. On this branch, you can edit, commit and push changes to the server code. You will need to run the command `git push -set-upstream origin branch-name` the first time you push changes to your new branch.
4. **Airbnb Style Guide:** This repository adheres to the [Airbnb Style Guide](https://github.com/airbnb/javascript) for JavaScript. It is recommended to use [Eslint](https://eslint.org/) to automatically enforce this style guide as you code. You can follow the steps in [Eslint's User Guide](https://eslint.org/docs/user-guide/getting-started) to set up your environment and select the Airbnb Style guide.
5. **View Local Changes:** To view your local changes, you can run `heroku local` to start a local development server. This job will start a server at `localhost:5000` which you can test using Postman, CURL via CLI, or your browser console.
6. **Pull Requests:** To create a pull request for your branch, navigate to the repository at <https://github.com/luuuk/screwthereview-server> and visit the pull request tab. The pull request must have a descriptive title, detailed changes to the code, and include tests for the changes. The pull request will be reviewed by a repository maintainer. 

&nbsp; 

## Testing the Software
Yarn offers the ability to run Jest via the yarn command-line interface. The most common commands to run tests are listed below:  
- Run All Tests: `yarn test`
- Run Specific Test: `yarn test __tests__/my-test.js`

&nbsp;  

There are many options that you can run these tests with. The most common include
- `--debug`: prints debugging information about the Jest configuration.
- `--collectCoverage`: Test coverage information should be collected and reported in the output.
- `--help`: Shows help information about Jest and options
- `--verbose`: Displays individual tests results in the test suite.

&nbsp; 

For a full list of options and their descriptions, visit <https://jestjs.io/docs/cli#running-from-the-command-line>.

&nbsp; 

## Adding Tests
Adding tests with the Jest Testing Framework is a very simple process. The `__tests__` folder is where all tests are located and `yarn test` is configured to run all files in this folder. 
- To add a new class for testing, navigate to the `__tests__` folder and create a test file ending in `.test.js` with the name of the component you will be adding tests for.
- To add tests for an existing component, navigate to the `__tests__` folder and open the file for the component you would like to add tests for. You should follow the existing style in the file as you add new tests.

&nbsp; 

For more information on how to write tests with Jest, you can visit their documentation at <https://jestjs.io/docs/getting-started>.

&nbsp; 

## Building a Release
When a pull request into main is approved by a repository manager, Github Actions will run to test and auto-deploy the server to Heroku. You cannot manually kick off this process - it requires manager approval of the PR and is completely automated.

&nbsp; 

## Issues & Pull Requests
If you encounter a bug, you may create a [GitHub Issue](https://github.com/luuuk/screwthereview-server/issues) to report the bug. Your issue should include the following:
- **Describe the Bug:** Please provide a clear and concise description of the bug you encountered.
- **Reproduce the Bug:** What steps should be taken to reproduce the bug? ("Go to...", "Click on...", etc.)
- **Expected Behavior:** Please provide a clear and concise description of what behavior you expected.
- **Screenshots:** Please add any screenshots of the bug you encountered.
- **Desktop:** Include the OS, browser and version.
- **Smartphone:** Include the device, OS, browser and version.
- **Additional Context:** Any other additional context for the bug?

&nbsp; 

This repository also welcomes pull requests for bug fixes. Prior to editing the code base to correct a bug, you should follow the steps above to create a [GitHub Issue](https://github.com/luuuk/screwthereview-server/issues). Click the green icon `New pull request` and set `compare:` to your branch. It must include a descriptive title and a description of the specific changes you made and how it resolved the bug. The [pull request](https://github.com/luuuk/screwthereview-server/pulls) will be reviewed by a repository maintainer and changes may be requested if needed. 

&nbsp; 