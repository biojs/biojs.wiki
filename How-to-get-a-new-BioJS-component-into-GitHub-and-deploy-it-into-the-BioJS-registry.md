## How to get a new BioJS component into GitHub

We recommend you to fork and make a pull request:

1. [Fork the BioJS repository in GitHub] (https://github.com/biojs/biojs)
2. [Create a component] (https://github.com/biojs/biojs/wiki/Documentation#tutorials) or make changes
3. [Make a pull request for revision of you changes] (https://help.github.com/articles/creating-a-pull-request)

Optionally you could request to be a contributor and create a branch inside the BioJS repository: 

1. Create a branch from the master https://github.com/biojs/biojs
2. [Create a component] (https://github.com/biojs/biojs/wiki/Documentation#tutorials) or make changes in the new branch
3. Test and verify everything is fine before merging with the master

If you are new to GitHub, here nice short practical introduction of 15 minutes: http://try.github.io/levels/1/challenges/1


## How to get a component deployed in the registry

### Deploy your own registry

You could have a BioJS registry deployed in your own web server.

To quickly build the registry web application from the source code, execute the command below. The web application will be available in "target/registry". Remember to make the BioJS files accessible through a web server like "Apache HTTP Server".

`mvn clean compile jsdoctk:jsdoc`

Find more information about how to deploy your own BioJS registry in the [BioJS tutorials](https://github.com/biojs/biojs/wiki/Documentation#tutorials).


### Request to deploy your component at the EMBL-EBI registry

At the EMBL-EBI we manage a BioJS registry. We are happy to deploy your component after your we make sure your it is functional and and works fine. You can send an e-mail to the [BioJS mailing list] (https://github.com/biojs/biojs/blob/master/biojs@googlegroups.com) and someone from the EMBL-EBI will pick your request or contact us though the [EMBL-EBI support form](http://www.ebi.ac.uk/support/).