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

1. Add and application to Heroku, e.g. framework-ui-staging
1. Add remote to your local git using the url of the Heroku app remote repo e.g. \
```git remote add framework-ui-staging https://git.heroku.com/framework-ui-staging.git```
1. Push changes of sub-tree to Heroku remote repo, e.g. \
```git subtree push --prefix framework-ui framework-ui-staging master```  

You can additionally control the deployment by creating **Procfile** at the
root of your sub-tree, but more reading is required to understand how this works.