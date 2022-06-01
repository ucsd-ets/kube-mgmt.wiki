## Update Opa Chart
1. When editing chart, use the opa-control/values.yaml to edit all subchart values. It contains sections for itself and each subchart. 
2. If multiple subcharts require access to the same value, use the `global` section and in the template.yaml files, use `.Values.global...` to access value.
3. If only making value edits, make the changes in /opt/kubeops/releases/opa-control/dsmlp.yaml and move to the last step. If also editing yaml files in the charts, continue to the next step.
3. Update version number in opa-control/Chart.yaml.
4. `scp -r` files to master and run the following there.
5. `helm package opa-control` to bundle the chart
6. `helm s3 push opa-control-<version>.tgz ets` to push the chart to the ets repository.
7. Update version number for opa-control in /opt/kubeops/helmfile.yaml
8. cd /opt/kubeops/, run `helmfile -e dsmlp -l name=opa-control sync`

## Update Policies
1. Edit .rego files in charts/policies
2. If opa is not locally installed, `scp -r` files to master and run the following command there.
3. Run `opa build chart/policies` to create the bundle.tar.gz file
4. `scp -r` bundle.tar.gz file to its-dsmlp-fs01.ucsd.edu
5. ssh into its-dsmlp-fs01.ucsd.edu
6. Move bundle.tar.gz to /export/apps/opa-bundles and overwrite existing
7. Policies should update in under a minute.
8. To check if policy updated, run `kubectl logs bundle-deployment -n opa`. If there is a recent request with a 200 response then policies are updated.

## IP Whitelist
1. Add/edit list at opa-control/values.yaml ipPolicy.whitelist

## Necessary Edits to Base OPA
1. Removed 'v1' from webhooks.admissionReviewVersions in webhookconfiguration.yaml and extrawebhookconfiguration.yaml
2. Explicitly set namespace for all resources
3. Move opa-cert secret from webhookconfiguration.yaml to secrets.yaml since there are multiple webhooks and only one secret needed.
4. All certs and keys need to be base64 encrypted before putting them into the chart.