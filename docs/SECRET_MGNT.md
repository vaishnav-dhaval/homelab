## **1. Install SOPS and age on Omarchy**

On your Arch-based Omarchy system:

```
sudo pacman -S sops age
```

- [SOPS](https://github.com/getsops/sops?utm_source=chatgpt.com) encrypts your Kubernetes Secret YAML.
- [age](https://github.com/FiloSottile/age?utm_source=chatgpt.com) provides the encryption key.

Generate your age key:

```
age-keygen -o age.agekey
```

Protect the private key file:

```
chmod 600 age.agekey
```

Get your public key:

```
age-keygen -y age.agekey
```

It will output something like:

```
age1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

This is your **public encryption key**. It's safe to use in your repository or encryption commands.

Your `age.agekey` file contains the private key. Never commit it to GitHub.

Keep a secure backup of this private key. If you lose it, you won't be able to decrypt your encrypted secrets.

## **2. Give Flux the private age key**

Flux needs the private key inside your Kubernetes cluster so its Kustomize controller can decrypt the SOPS files.

Since you're already using Flux in the `flux-system` namespace, create the key Secret there.

Run this from the directory containing `age.agekey`:

```
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=./age.agekey
```

This creates a Kubernetes Secret named `sops-age`.

This step is done manually only once. You don't commit this Secret to GitHub.

Flux supports this approach directly using SOPS and age.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://fluxcd.io\&sz=32)

Flux+1



## **3. Configure Flux to decrypt SOPS files**

In your homelab repository, you previously had this Flux Kustomization:

```
clusters/stagging/apps.yaml
```

It manages the path:

```
./apps/stagging
```

Open `clusters/stagging/apps.yaml` and add the `decryption` configuration under `spec`.

For example:

```
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  interval: 1m
  path: ./apps/stagging
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system

  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

Keep your existing settings such as `timeout`, `retryInterval`, and other fields. You only need to add:

```
decryption:
  provider: sops
  secretRef:
    name: sops-age
```

This tells Flux:

> Whenever you encounter a SOPS-encrypted resource in this Kustomization, decrypt it using the `sops-age` Secret in the `flux-system` namespace.

Official documentation: [Flux SOPS decryption configuration](https://fluxcd.io/flux/components/kustomize/kustomizations/?utm_source=chatgpt.com#decryption).

## **4. Create and encrypt your Cloudflare Tunnel Secret**

Create a local Secret manifest. You can use a temporary file outside your Git repository:

```
nano /tmp/tunnel-token.yaml
```

Add:

```
apiVersion: v1
kind: Secret
metadata:
  name: tunnel-token
  namespace: cloudflared
type: Opaque
stringData:
  token: YOUR_CLOUDFLARE_TUNNEL_TOKEN
```

Replace the placeholder with your actual Cloudflare Tunnel token.

Important: The Secret must be in the same namespace as your `cloudflared` Deployment. Here, I used `cloudflared` as an example namespace.

Now encrypt the file.

Set your public age key:

```
export AGE_PUBLIC_KEY="age1your_public_key_here"
```

Encrypt:

```
sops --encrypt \
  --age "$AGE_PUBLIC_KEY" \
  --encrypted-regex '^(data|stringData)$' \
  /tmp/tunnel-token.yaml \
  > apps/stagging/cloudflared/tunnel-token.enc.yaml
```

The output file will look similar to this:

```
apiVersion: v1
kind: Secret
metadata:
  name: tunnel-token
  namespace: cloudflared
type: Opaque
stringData:
  token: ENC[AES256_GCM,data:...,iv:...,tag:...,type:str]
sops:
  age:
    - recipient: age1...
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        ...
        -----END AGE ENCRYPTED FILE-----
  encrypted_regex: ^(data|stringData)$
  version: 3.x.x
```

The actual encrypted file will contain more metadata.

The important part is that the token is no longer readable in GitHub.

You can remove the temporary plaintext file after encryption:

```
rm /tmp/tunnel-token.yaml
```

## **5. Add the encrypted Secret to Kustomize**

Inside your `apps/stagging/cloudflared/` directory, create or update `kustomization.yaml`:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - tunnel-token.enc.yaml
  - deployment.yaml
  - service.yaml
```

Include only the resources that actually exist in your directory.

Your cloudflared Deployment should reference the Secret like Cloudflare's guide:

```
env:
  - name: TUNNEL_TOKEN
    valueFrom:
      secretKeyRef:
        name: tunnel-token
        key: token
```

Cloudflare's official Kubernetes guide uses this same `secretKeyRef` approach to pass the token to `cloudflared`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.cloudflare.com\&sz=32)

Cloudflare One docs+1



## **6. Commit and let Flux deploy**

Before committing, check that you are only committing the encrypted file:

```
git status
```

Then:

```
git add clusters/stagging/apps.yaml
git add apps/stagging/cloudflared/
git commit -m "Add Cloudflare tunnel with encrypted secret"
git push
```

Force Flux to reconcile:

```
flux reconcile kustomization apps \
  --namespace=flux-system \
  --with-source
```

Check the status:

```
flux get kustomizations
```

Then check your Secret and Pod:

```
kubectl get secret tunnel-token -n cloudflared
kubectl get pods -n cloudflared
```

If the Secret is successfully decrypted and applied, Kubernetes will create the normal Secret object, and the Pod can consume it.

## **One important security detail**

SOPS protects your secret **in Git**, but once decrypted, the token exists as a Kubernetes Secret in your cluster.

Kubernetes Secrets are base64-encoded by default, not automatically encrypted at rest. For a homelab, SOPS + age is a good starting point, but you should also consider Kubernetes etcd encryption at rest and restrict access to Secrets using RBAC.

For your current Flux homelab, SOPS + age is a clean solution: you keep your public GitHub repo, retain GitOps, and avoid adding another secret-management controller.&#x20;