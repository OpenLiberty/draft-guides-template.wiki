Follow the steps in order:

1- Request to add the repository that will be tested to the `Admin` group of OL (https://github.com/orgs/OpenLiberty/teams/static-guide-development/repositories) by contacting Open Liberty administrator(s). 
                
2- Synchronize Travis-CI with Github repositories:
* Go to www.travis-ci.org and sign in with GitHub credentials 
* Go to your profile by clicking on your `username` on the top right 
* Click on `Sync account` at the top right
* Search for the repository and flick the switch to be `ON`
* Click on the repository name (i.e. the link) and click on `settings` under `More options` at the top right.
* Under `Environment Variables`, add `JFROG_TOKEN` and `X-JFrog-Art-Api:AKCp5aUF1ju3658vkZX2EYxj76aM8dNgimZW5Pq19ypatpnHWvgL3o1oxUKvDbQinNurcQAnj`in the `name` and `value` fields respectively. Then click on `Add` button at the right. This environment variable contains the api token for accessing the jfrog artifactory link via the request made by the `.travis.yml` file.

3- Set up a cron job:
* Go to: https://hyc-travisapi-jenkins.swg-devops.com/ and log in with your intranet id.
* Click on the job called `runTravisBuild` from the list shown at right of the screen.
* Click on `Configure` from the left column and scroll down to `Build` section
* Add the slug id of the repo in this format `ownerName%2FrepoName` in the array called `repoNames` of the script (e.g. OpenLiberty%2Fguide-cors). This script is configured to trigger a travis build on the first day of each month. 

4- Prevent pull requests to be merged if Travis-CI tests failed:
* Go to the repository on Github.
* Click on `settings` tap at the top right then click on `branches` at the left column. 
* Under `Protected branches`, choose `master` as the branch.  
* Check mark `Protect this branch` and `Require status checks to pass before merging`
* Click on `Save changes`

# Viewing the tests logs
* You can see the logs by joining `#was-lib-guides-alerts` channel in slack. You will see a message from Travis-ci about a failure occurred during testing your repository. It will give you a link to see the results.