# Provide the token and credentials

<!-- sources: charts/draventis/templates/secret.yaml, charts/draventis/templates/externalsecret.yaml,
     charts/draventis/templates/cronjob.yaml, charts/draventis/values.yaml -->

draventis reads the DefectDojo token, and any scan credentials, from environment variables.
The chart fills those variables from one Kubernetes Secret through `envFrom`. It's named
`<release>-draventis-secrets`, or `<release>-secrets` when the release name already contains
`draventis` (so `draventis-secrets` for a release called `draventis`). Every key
in that Secret becomes an environment variable with the same name. You choose who creates the
Secret: the chart, from values, or External Secrets Operator (ESO), from your secret store.

## Option 1: a plain Secret from values (the default)

Works on any cluster. Pass the values on the command line, never in a committed file:

```bash
helm upgrade --install draventis ./charts/draventis -n security -f my-values.yaml \
  --set secret.defectDojoToken="$DEFECTDOJO_TOKEN" \
  --set secret.env.ZAP_USER="$SCAN_USER" \
  --set secret.env.ZAP_PASS="$SCAN_PASS"
```

`secret.defectDojoToken` becomes the key `DEFECTDOJO_TOKEN`. Each `secret.env.<KEY>` becomes
`<KEY>`.

## Option 2: External Secrets Operator

You need ESO v0.10 or later (the chart uses the `external-secrets.io/v1` API) and a
`SecretStore` or `ClusterSecretStore`. Name each `secretKey` exactly as the variable draventis
reads, because that key is the variable name inside the pod:

```yaml
externalSecret:
  enabled: true
  secretStoreRef:
    name: cluster-secret-store
    kind: ClusterSecretStore
  refreshInterval: 1h
  data:
    - secretKey: DEFECTDOJO_TOKEN   # a variable name, not a real token
      remoteRef:
        key: path/to/defectdojo-token
    - secretKey: ZAP_USER
      remoteRef:
        key: path/to/scan-user
    - secretKey: ZAP_PASS
      remoteRef:
        key: path/to/scan-pass
```

With `externalSecret.enabled: true` the chart doesn't render the plain Secret and ignores
`secret.*`. Leaving `secretStoreRef.name` empty fails the render with
`externalSecret.secretStoreRef.name is required when externalSecret.enabled`.

## Verify

```bash
kubectl -n security get secret draventis-secrets -o jsonpath='{.data}' | tr ',' '\n' | cut -d: -f1
```

You should see `"DEFECTDOJO_TOKEN"` among the keys. With ESO, also check
`kubectl -n security get externalsecret draventis-secrets` reports it as synced.

A run without the token still scans, then logs
`WARNING: DEFECTDOJO_TOKEN is empty; skipping upload of ...` for each report.

## Rotate the token

Update the value (re-run `helm upgrade` with the new `--set`, or change it in your store and
wait for `refreshInterval`). Each run reads the Secret when its pod starts, so the next run
uses the new token. Nothing needs restarting.

## Related

- [Environment variables](../configuration.md#environment-variables) lists everything
  draventis reads.
- [Security](../security.md) explains why credentials never go in `targets.yaml`.
