In order to add a new user to the cluster admins list so he can use Lens follow the next steps:

1. Go to the infra folder in iac: https://github.com/biomage-ltd/iac/tree/master/infra
2. If you want to update Staging, then open the [cluster_admins_staging file](https://github.com/biomage-ltd/iac/blob/master/infra/cluster_admins_staging). If you want to update production, go to the [cluster_admins_production file](https://github.com/biomage-ltd/iac/blob/master/infra/cluster_admins_production)
3. Add the AWS username of the user that needs access to the file opened as part of the previous step.
4. Commit your changes to a new branch, then raise a PR.
5. Upon approval, merge your PR to master. Upon merge, a github action will be triggered automatically and will update the relevant cluster, adding the new user in.