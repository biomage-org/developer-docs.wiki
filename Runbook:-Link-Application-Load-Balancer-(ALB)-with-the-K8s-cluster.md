# How does this work?
Read more about how this works in the README in the iac repository.
In a nutshell, we delpoy:
- load balancer controller (in deploy-infra script)
- ingress (part of the nodejs charts)
- application load balancer, aka ALB (as part of cloudformation, in deploy-infra script)

The load balancer controller looks at the annotations of the ingress and links the ingress to an ALB. Deciding the right ALB to link the ingress with is based on the annotations and their values. The load balancer controller either reuses an already existing ALB or creates its own one. 
Here is a doc of the annotations and their default values: https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.2/guide/ingress/annotations/

# Cases when the K8s cluster is using the wrong ALB
By *wrong*, we mean that:
- K8s cluster is not using the ALB created by the `infra/cf-load-balancer.yaml` via `deploy-infra script`

and in some cases, combined with:

- K8s cluster is not using the correct type of ALB (internal vs internet-facing)

### Fix

1. Make sure that the scheme annotation in all ingresses is the correct one (internal for private deployments, internet-facing for public deployments). The annotation name is: `alb.ingress.kubernetes.io/scheme`

For this change to take effect, kill the `aws-load-balancer-controller` pods for the relevant K8s cluster. Shortly after the new pods are started, you should see the ingress pointing to the ALB of the correct type. A new ALB may get created as part of this step. Now the CloudFoarmation stack is out of sync with the newly created ALB.

2. Go the Cloudformation tab in the AWS console of the relevant AWS account. Delete the `biomage-k8s-alb-<environment>` stack.

3. Go to the EC2 tab in the AWS console and select Load Balancers. Delete the ALB that the K8s ingresses are pointing to. *Do not* kill the `aws-load-balancer-controller` pods, or they will trigger the creation of a new ALB.

4. Run deploy-infra script in IAC for the affected environment.
