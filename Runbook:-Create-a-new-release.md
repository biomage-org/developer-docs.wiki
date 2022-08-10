# Create a new release

## Overview

The releases are created by using Github's Release method. Whenever a new release is created, the CI script picks it up and deploys it into [IAC releases folder](https://github.com/hms-dbmi-cellenics/releases/tree/master/production). The flow to make a releases is to first test everything in `develop` (https://ui-default.scp-staging.biomage.net/) and check the integration tests. Once the testing is finished, just tag all the repos to be released. In the end, apply any available migrations. The `testing` repository should also be released with the rest of the repositories as new tests might depend on UI changes or UI / api changes might require test changes and only the last tagged changes of the `testing` repo are run during production runs.

1. Make sure the integration tests **for the master branch** pass.
    1. Run the integration tests manually by:
    2. Go to https://github.com/biomage-ltd/testing/actions/workflows/run-e2e.yaml
    3. Trigger the workflow setting the branch to `master` and the environment to `staging`.
2. Test the `develop` environment (https://ui-default.scp-staging.biomage.net/) manually following [this document](https://docs.google.com/document/d/1i06fYeseTdjOhex-MVsdno8ReMbvksMBjIVIiZLWoWI/edit?usp=sharing)
3. If everything is OK proceed to release 
4. Next steps should be done for each repo **testing included**. UI repo is used as example.
5. Go to https://github.com/biomage-ltd/ui/releases
6. Click draft new release.
7. Decide a new release number following [semantic versioning](https://semver.org/)
8. Set both the `tag version` and `title` to the new release number.
9. Add a short description of the new release.
10. Publish the release. It will trigger a github workflow to deploy them into IAC. 
12. Go to https://github.com/biomage-ltd/ui/actions and check that every github workflow finishes correctly.
13. Check that the new release is available in https://github.com/hms-dbmi-cellenics/tree/master/production
14. For the UI / API go to Lens & check that the pods are updated to the last release.