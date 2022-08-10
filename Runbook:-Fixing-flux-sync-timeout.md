### The issue
After running fluxctl sync, you get a timeout error like in the lines below:

```
Run fluxctl sync --k8s-fwd-ns flux --context arn:aws:eks:eu-west-1:***:cluster/biomage-staging
Synchronizing with ssh://git@github.com/hms-dbmi-cellenics/releases
Failed to complete sync job (ID "fce7e817-4ed1-b43b-6aaa-25b80cdfc04b")
Error: timeout
Run 'fluxctl sync --help' for usage.
Error: Process completed with exit code 1.
```

This command is run during deploy-staging environment workflow in iac, that gets triggered when we want to create a new staged environment. Here is an example of a staged environment workflow failing due to this error: https://github.com/hms-dbmi-cellenics/iac/runs/6324933004?check_suite_focus=true

### The cause of the issue
Taken from [this Github issue](https://github.com/fluxcd/flux/issues/3278):
```
I can briefly document the source of the issue for my cluster. When flux uninstalls a particular resource (in my case istio operator ) in a 
way uninstall fails due to finalizers on some resources not finishing, no further flux operations will succeed syncs additions removals. I had 
to look at all leftover resources in istio-system namespace (the namespace where installation and removal happened) see which ones shouldn't 
be there. It turns out kubectl cannot easily delete such resources either, you have to remove the finalizer by patching the resource first, 
then removing it after the patch. as soon as you remove all offending resources (those that flux tried to delete but failed) things will start 
working again.

In general the silent flux sync fail seem to happen due to cluster not in the state flux wants it to be due to a dangling resource. it doesn't 
say which one, however, so you've got to do your own debugging work. hopefully the new version will provide precise reason and offending 
resource when it fails.
```
It appears that the sync timeout for us is caused by not properly deleting old ingresses or load balancer resources.

### How to fix it

1. Go to 503-for-pending-subscriptions under “Ingresses“ in Lens. 
2. Click the pencil icon on the top right side to edit the ingress definition.
3. Search for `finalizers` and you should see something like this in the ingress definition:
```
  finalizers:
    - group.ingress.k8s.aws/staging
```
4. Delete the key `finalizers`, including its values, and then save your changes.
This step is key to make sure that all deletions afterwards can finish successfully.
5. Delete the `503-for-pending-subscriptions` ingress resource.
6. In Lens, go to deployments, find “aws-load-balancer-controller“. Delete it.
7. Go to iac, in Github actions. Trigger “Deploy Biomage Infrastructure“. Be careful to trigger the workflow only for the environment where the problem occurs in (staging or production). Trigger this workflow using the configure option.
8. Wait for the triggered workflow to finish completion. After the workflow is finished, run the fluxctl command on your terminal. 
It should run successfully without any more timeout errors.