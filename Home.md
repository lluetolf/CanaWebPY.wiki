# Intro
A private Python/Angular project to track the expenses of a sugar cane plantation.

# Setup
Win10 including WSL (Ubuntu 16.04.6 LTS)
**Windows**
* PyCharm
* VisualStudio Code
**Ubuntu**
* GIT ~2.23.0
* https://github.com/nodesource/distributions/blob/master/README.md#deb 
* npm install npm@latest -g
* Run: apt-get update && apt-get upgrade  
* https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
* sudo npm install -g @angular/cli@latest
* sudo npm install -g yarn


# Angular Setup
* ng new projectname
* install AngularMaterial and Angular CDK:
   * cd projectname
   * npm install --save @angular/material @angular/cdk @angular/animations 
   * npm install --save hammerjs
* Add shared module for all material
   * https://stackoverflow.com/questions/45166844/how-to-import-angular-material-in-project
   * npm install --save @angular/flex-layout