Welcome to the devops-requests wiki!

## SonarCloud request:
- go to https://sonarcloud.io
- login with your Github account for admin access
- click on the `+` button on the top left corner
- click on `Analyze new project`
- the page will start to load all the repos from the organization, wait for a bit, then search up the repos in request
- go to each project (Sonarcloud setup one project per repo) -> Administration -> Permissions (not added a location to find then as the UI changes a lot)
- then search up the GitHub account for the requester
- enable all 4 permissions for the user to be admin
  - administer issues
  - administer security hotspots
  - administer
  - execute analysis
- all done!