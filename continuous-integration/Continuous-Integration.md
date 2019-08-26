PEOF uses [CircleCI](https://circleci.com) as the integration server. By convention 
in CircleCI the CI/CD the pipeline is defined by the *config.yml* file placed 
under the *.circleci* folder.
See [CircleCI pipeline configuration](https://circleci.com/docs/2.0/configuration-reference/#version-1) 
for reference. 


In order to be used as a primary container on CircleCI, a custom Docker image must have the following tools installed:
* git
* ssh
* tar
* gzip
* ca-certificates


![plant UML diagram](https://github.com/paulvitic/peof/wiki/continuous-integration/ci_cd_activity.svg)

## Heroku

To setup continuous deployment on a sub-tree of the repository

1. Add and application to Heroku, e.g. **staging-framework-ui** 
1. Add remote to your local git repo using the url of the Heroku remote app repo e.g. \
```git remote add staging-framework-ui https://git.heroku.com/staging-framework-ui.git```
1. Push changes of local repo sub-tree to Heroku remote repo, e.g. \
```git subtree push --prefix framework-ui staging-framework-ui master```  

You can additionally control the deployment by creating 
[**Procfile**](https://devcenter.heroku.com/articles/procfile) at the
root of your sub-tree, but more reading is required to learn the Heroku
Procfile specification.

Note: If using babel-node to start Node, then you will have to add the following
config param to your Heroku app:\
```NPM_CONFIG_PRODUCTION=false``` 