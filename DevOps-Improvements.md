# Overview

The current deployments ([API](https://github.com/SanctuaryRefugeeHealth/sanctuary-patient-api?tab=readme-ov-file#deploy) and [App](https://github.com/SanctuaryRefugeeHealth/sanctuary-patient-app?tab=readme-ov-file#deployment)) are heavily customized to a specific domain and AWS setup. There are a number of existing challenges:

* Cannot manage more than one instance
* Changes cannot be validated (outside of `localhost`) before deploying to production
* Individual permissions and access controls need to me managed so users can run the deploy
* There are no options to `rollback` a deployment
* DB migrations are managed manually


## Ideal Solution

The ideal solution would:

* Allow for the deployment of many different systems treating all deployments alike (PR-based, `staging`,`production`)
* Provide for changes to be validated in a production-like environment
* Be triggered through tooling or actions that manage permissions and access rather than from developer laptops
* Provide `rollback` support in case changes are breaking
* Manage DB schema in a controlled manner (ideally also with rollbacks)