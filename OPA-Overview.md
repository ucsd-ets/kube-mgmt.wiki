## OPA
Open Policy Agent (OPA) is an open source policy engine that we use to enforce rules on the pods deployed on dsmlp. The general dataflow is as follows, in this diagram, note it's possible for policies to "mutate" requests to make them valid.
![](https://github.com/ucsd-ets/kube-mgmt/blob/master/wiki-files/OPA.png)

## Helm Subcharts
The OPA helm chart is split into a parent chart, opa-control, and 3 subcharts: bundle server, opa base, and opa addons. Bundle server is a small nginx deployment/service that uses a nfs mount on fs01 to serve a policy bundle to the opa base deployment. Opa base is all original files from the open-policy-agent/kube-mgt repo, however there are some edits to these files. Opa addons includes an extra webhook config for mutation, and other files needed for opa to run on dsmlp. Opa-control manages the virtual server and IP Policy to whitelist access to the opa deployment. Values for all subcharts is held in the parent values.yaml which is used for the helmfile as well.

## Resources

[OPA](https://www.openpolicyagent.org/docs/latest/)

[OPA Bundle Server](https://www.openpolicyagent.org/docs/latest/management-bundles/)

[Webhooks](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

[IP Policy](https://docs.nginx.com/nginx-ingress-controller/configuration/policy-resource/)



