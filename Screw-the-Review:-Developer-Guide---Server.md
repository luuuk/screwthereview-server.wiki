Welcome to the Screw the Review Developer Guide! This guide is indented for developers that would like to contribute to the server code base for our application. This server deploys to Heroku at hidden-mesa-04199.herokuapp.com and has no frontend. This guide will show you two options for utilizing the server. For more information about Screw the Review, the client code and the Wiki pages for that repository, please visit the repository at <https://github.com/mackenzieleach/screwthereview>. 

&nbsp;

## Client Repository
**Screw the Review Client:**  Screw the Review has a client with repository code hosted at <https://github.com/mackenzieleach/screwthereview>. After completing this guide, you can follow the developer guide for the client code located at <https://github.com/mackenzieleach/screwthereview/wiki/Screw-the-Review:-Developer-Guide> to set up a local development environment for that repository. 

&nbsp;

## Source Code
To obtain the source code for this repository:
1. **Create a GitHub Account:** If you do not have a GitHub Account, you will need to create one to be able to clone the repository. Navigate to <https://github.com/> and create an account. You will want to save your username and password as these will be needed later in cloning a repository. 
1. **Clone the Repository:** You will need to clone the repository to your local machine. Open the command line and change to the directory you would like the repository code to be placed in. Once in the directory, run the command `git clone https://github.com/luuuk/screwthereview-server.git`. If this is your first time cloning a repository from GitHub, you will be prompted to enter your username and password before proceeding. 

&nbsp; 

## Repository Structure
This section provides more details about each component of the server repository. For more information about the client repository, please visit the developer guide located at <https://github.com/mackenzieleach/screwthereview/wiki/Screw-the-Review:-Developer-Guide>.   
  - **.github/workflows**: This folder contains the YAML scripts that run this GitHub Actions for this repository. 
  - **__tests__:** This directly contains all of the testing files for this application written with the Jest testing framework.  
  - **src:** This directory contains the main code for the server. The file `app.js` contains the main logic for the server endpoint that is used by the client code. 
  - **.env:** This file is a template indicating where a developer can add their own Yelp Fusion API key for development. 
  - **.eslintrc.json:** This file configures the Eslint linter to enforce the [Airbnb JavaScript Style Guide]((https://github.com/airbnb/javascript))
  - **package.json**: This file specifies all of the dependencies that are required and allows them to be automatically built when the server is deployed without manual installation scripts. 
  - **yarn.lock:** This file is auto-generated as dependencies are added and should not be edited.

&nbsp; 

## Building & Running the Software

&nbsp; 

## Testing the Software

&nbsp; 

## Adding Tests

&nbsp; 

## Building a Release

&nbsp; 

## Issues & Pull Requests
If you encounter a bug, you may create a [GitHub Issue](https://github.com/luuuk/screwthereview-server/issues) to report the bug. Your issue should include a descriptive title, the exact steps you took to encounter the bug, what operating system and browser you are using, and any applicable screenshots of the bug. 

&nbsp; 

This repository also welcomes pull requests for bug fixes. Prior to editing the code base to correct a bug, you should follow the steps above to create a [GitHub Issue](https://github.com/luuuk/screwthereview-server/issues). Click the green icon `New pull request` and set `compare:` to your branch. It must include a descriptive title and a description of the specific changes you made and how it resolved the bug. The [pull request](https://github.com/luuuk/screwthereview-server/pulls) will be reviewed by a repository maintainer and changes may be requested if needed. 

&nbsp; 

