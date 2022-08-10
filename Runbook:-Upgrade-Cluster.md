# How to upgrade EKS cluster version

Guide: https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html

**Requirements**: The Kubernetes minor version of the managed and Fargate nodes in your cluster must be the same as the version of your control plane's current version before you update your control plane to a new Kubernetes version. 
* The control plane version can be checked only in [aws/eks](https://eu-west-1.console.aws.amazon.com/eks/). 
* The fargate nodes version can be checked in `Lens -> Nodes`.

## Complete Cluster Upgrade  

Check if the new EKS version has any deprecations, feature removals, or anything that requires changes to be made before migration. For example, version 1.22 deprecated many APIS (https://kubernetes.io/docs/reference/using-api/deprecation-guide/#v1-22). If there are now deprecations, or any yaml migrations, proceed to "Basic Cluster Upgrade". **Note** even if old APIs are not being deprecated it's recommended to upgrade dependencies that will be deprecated in the future as soon as possible to avoid running into breaking changes when upgrading.

**Recommendation** perform the cluster upgrade in a time where it's not being heavily used. The upgrade process drains old cluster nodes in order to remove them once the updated ones are up and running. If a node is under heavy usage the drain might fail and the upgrade will timeout leading into FAQ 1.

Follos these steps to update EKS/APIs.
1. Go over all the yaml cloud formation files in (at least):
  * `iac/cf`
  * `iac/infra`
  * `iac/charts`
  * `worker/chart-infra`
  * `pipeline/chart-infra`
2. Update any deprecated resources. There are a number of CLI utilities that can help with this (by making automatic migrations, linting resulting files, or making dry-runs with `eksctl`/`kubectl`)
3. Update manifests already in cluster with `mapkubeapis` ([link](https://helm.sh/docs/topics/kubernetes_apis/#updating-api-versions-of-a-release-manifest)) **
4. Modify the infrastructure deployment script to only deploy changes to staging. At the time of writing (2022/04/21), this is done by:
  * Change the **TWO** occurrences of `environment: ['staging', 'production']` into `environment: ['production']` in [deploy-infra.yaml](https://github.com/hms-dbmi-cellenics/iac/blob/master/.github/workflows/deploy-infra.yaml) so the scripts runs only for staging.
  * You can either commit that temporarily to the master brunch and run it from there, or commit it to a new branch and then select which branch to run the workflow from in the "run workflow" section.
5. Perform the steps in "Basic Cluster upgrade"
6. After having upgraded the staging cluster, re-deploy the staging cluster to make sure the script works and all resources have been correctly updated. **Note** make sure you change any script if necessary to avoid re-deploying production. At the time of writing (2022/04/21), re-deploying the cluster is done running the [Deploy Infrastructure workflow](https://github.com/hms-dbmi-cellenics/iac/actions/workflows/deploy-infra.yaml) with `Deploy and configure`.
7. If everything looks good, repeat the steps for production (remember to re-enable production that was removed in step 4).

** This step is required because, even if we update the yaml files, Helm releases manifests (with the version, etc...) are stored in the cluster as `Secret` or `ConfigMap`s. When helm, through the pod `helm-operator`, receives the command to update a release, it computes the `diff` between older and newer versions. The problem is that once you update the yaml to the new version, `helm-operator` no longer knows how to parse the old release stored in the cluster because the schema has changed (due to how the `go` language is designed) so it fails. Use `mapkubeapis` to update the versions of any Helm release before the migration. You'll have to do it for everything that's installed with `helm` and also `api`, `ui`, `pipeline`, `worker`; e.g. `helm mapkubeapis api --namespace api-default`

## Basic Cluster Upgrade

** NOTE ** these steps should only be used if the new version does not introduce any breaking changes. Always follow the steps in "Complete Cluster Upgrade".

These steps should be done for each cluster (i.e. staging & production). In this guide we will assume:
* Cluster: `staging`
* New version`1.22`.

1. Go to aws/eks dashboard.
2. Click update cluster button in `biomage-staging cluster` and wait for it to finish (the button is only visible when new updates are available).
3. Run `eksctl upgrade nodegroup --name=nodegroup-post-scaling-x86-v2 --cluster=biomage-staging --kubernetes-version=1.22`.
   a. You can get the nodegroup name with: `aws eks list-nodegroups --cluster-name=biomage-staging`
   b. The kubernetes version should be the one you just upgraded to.
4. At this point, all the cluster nodes should be upgraded to the new version but the fargate nodes probably will not. Fargate nodes will be updated automatically when they are empty. However, pods using them will prevent that from happening. In staging, you can just delete nodes but **do not delete them in production** because it will cause user pipelines / workers to fail suddenly.



## FAQs

1. What happens if "Basic Cluster Upgrade" Step 3. fails and only some of the nodes are upgraded to the new version?
  * This is the possible worst scenario and, according to aws, it can't happen. However, it happened. In this situation, the cloudformation stack will be in a rollback state. However, it won't be able to roll back because upgrading the cluster nodes is an **irreversible** process. This means that the infrastructure will be stuck in an inconsistent state with no way out. The only solution is to re-deploy the whole cluster. This is why `Prerequisites` are designed to make sure that the script to deploy the infrastructure works in staging before risking the upgrade to production.

