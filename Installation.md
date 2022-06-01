
1. Upload charts/opa-control and charts/policies to have access to `helm` and `opa` commands
2. `opa build policies` to create policy bundle
3. `helm package opa-control` to create chart bundle
4. `helm s3 push opa-control-<version>.tgz ets` to push chart to repo
5. Setup zfs on fs01 and move the policy bundle there
6. Create directory /opt/kubeops/releases/opa-control and put opa-control/values.yaml here, name it dsmlp.yaml
7. Add entry to /opt/kubeops/helmfile.yaml
    ```
    - name: opa-control
      namespace: opa
      chart: ets/opa-control
      installed: false
      version: <version>
      values:
      - releases/opa-control/{{ .Environment.Name }}.yaml
    ```
7. Edit dsmlp.yaml:
    1. Update vs.host
    2. Update tls.crt and tls.key with corresponding hostname
    3. Update bundle.deployment.volume.app.nfs to the new zfs info
    4. Get global.CA from /opt/opa-policies/artifacts/ca.crt, encode into base64 before putting into values.yaml
    5. Get opa_base.cert and key from /opt/opa-policies/artifacts/server.crt and server.key
    6. Update opa_base.extraEnv with awsed url and api key
8. cd /opt/kubeops/, run `helmfile -e dsmlp -l name=opa-control sync`
