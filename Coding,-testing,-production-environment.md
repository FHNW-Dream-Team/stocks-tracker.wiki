Every developer can choose how he wants to code. Successful IDE's have been Visual Studio Code, as well as IntelliJ and WebStorm.

Once a developer has created his change, in a dedicated `feature/x` branch, he can issue a pull request. The CI/CD will check the code for issues (whether is runs and if tests pass). The reviewer checks the changes and if they are ok, the reviewer may merge the PR.

As the update reaches the develop branch, the CI/CD will be automatically triggered again, however, if an update is pushed to `master` or `develop`, the CI/CD will actually create a Docker image and upload the container to Docker Hub.

The production server checks for updates in the image, and if one is available, it will be downloaded and the server will be restarted with the new image to run.