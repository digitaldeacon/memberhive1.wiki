# Deploy

We are using [hives](https://github.com/digitaldeacon/hives) to manage the instances on the server.

The deploy itself is done via travis-ci, when all test pass, then the master branch is pushed to the server farm and all hives are updated. This may take some minutes.

