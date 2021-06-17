This project will auto-deploy to npm using the action defined in [`.github/workflows/cd.yml`](https://github.com/twilio-infra-as-code/plugin-twilio-infra/blob/main/.github/workflows/cd.yml)

This pipeline makes use of https://github.com/cycjimmy/semantic-release-action, which, in turn, is based on https://github.com/semantic-release/semantic-release. 

The action is triggered every time a push is made on `main` branch (e.g. as result of a PR merge). The action scans the commit(s) and looks for the following keywords in the commit message: 

* `fix`: will create a new patch release
* `feat`: will create a new minor release 
* `breaking`: will create a new major release 
(A full list of keywords can be found [here](https://github.com/semantic-release/commit-analyzer/blob/master/lib/default-release-rules.js)) 

The commit message should follow [Angular Commit Message Conventions](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#-commit-message-format), so for example a minor release commit for the `utils` module will look like the following: 

```
feat(utils): This is my new awesome feature!

Remember, with great power come great responsibility
```

If the commit isn't supposed to trigger a release, then other keyword (such as `chore`, or `doc`) can be used. 

This action also include the @semantic-release/changelog which automatically create a changelog that is added as description for the release on the repo. 