## **1. Validate Kustomize structure**

From your repository root:

```
kubectl kustomize apps/stagging
```

This checks:

- `kustomization.yaml` syntax.
- Whether referenced files exist.
- Whether resources can be combined.
- Basic YAML/Kustomize processing.

If it outputs YAML without errors, the build succeeds.

## **2. Validate Kubernetes schemas**

Use:

```
kubectl apply --dry-run=server -k apps/stagging
```

Recommended

This sends the rendered manifests to your Kubernetes API server for validation without actually applying them.

It checks:

- Valid Kubernetes API versions.
- Valid resource specifications.
- Required fields.
- Namespace and resource constraints.
- Admission policies.

Unlike local Kustomize validation, this requires a running cluster.

## **3. Validate against Kubernetes schemas**

You can also use `kubeconform` to validate manifests against Kubernetes API schemas without applying them.

Install on Omarchy:

```
sudo pacman -S kubeconform
```

Then:

```
kubectl kustomize apps/stagging | kubeconform -strict -summary
```

This catches issues such as:

- Incorrect fields.
- Invalid resource specifications.
- Wrong data types.
- Unsupported API schemas.

Note: SOPS adds metadata to encrypted Secrets. For schema validation, use the SOPS-aware Flux schema validator below, or exclude the SOPS metadata when validating with other tools.

## **4. Validate with Flux itself**

Flux has a schema validation plugin.

```
flux plugin install schema
```

Then run:

```
flux schema validate apps/stagging --verbose
```

It builds the Kustomize directory and validates the resulting Kubernetes resources against schemas. It also supports SOPS metadata handling.

[image](https://www.google.com/s2/favicons?domain=https://v2-10.docs.fluxcd.io\&sz=32)

Flux+1



## **5. My recommended daily workflow**

For your current repository, use this sequence:

1. **Build Kustomize**
   ```
   kubectl kustomize apps/stagging
   ```
   Checks build and resource references.
2. **Validate schemas**
   ```
   flux schema validate apps/stagging
   ```
   Checks resource fields and types.
3. **Validate against the actual cluster**
   ```
   kubectl apply --dry-run=server -k apps/stagging
   ```
   Checks API server acceptance without applying.
4. **Commit and push**
   ```
   git add apps/stagging/
   git commit -m "Update homelab manifests"
   git push
   ```
5. **Reconcile Flux**
   ```
   flux reconcile kustomization apps \
     -n flux-system --with-source
   ```
6. **Check deployment**
   ```
   flux get kustomizations -A
   kubectl get pods -A
   ```

## **One important detail about your SOPS Secret**

Your local command:

```
kubectl kustomize apps/stagging
```

does not decrypt the SOPS Secret.

For local decryption testing, use:

```
SOPS_AGE_KEY_FILE=./age.agekey \
sops -d apps/stagging/cloudflared/tunnel-token.enc.yaml
```

Don't pipe decrypted output into Git or save it inside your repository.

Flux performs SOPS decryption during reconciliation.

> [!NOTE]
> **My suggestion:** Eventually add these validation commands to a GitHub Actions workflow. That way, every push or pull request gets checked automatically before you deploy it to your homelab.

See also: [Flux manifest validation guidance](https://fluxcd.io/flux/faq/?utm_source=chatgpt.com).