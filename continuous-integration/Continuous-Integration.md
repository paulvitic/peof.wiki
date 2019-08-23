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