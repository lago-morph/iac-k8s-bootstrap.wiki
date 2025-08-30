I have some objectives with this project:

- Initial setup with:
  - Minimum cloud-provider-specific knowledge
  - Can be easily adapted to other clouds
  - HTTPS access from public internet to registered domain name

The idea is to get the cluster and networking plumbing handled, so it is transparent going forward.

Some other decisions:

- Secrets store provider for ESO is Kubernetes - allows proper use of ESO without messing around with Vault (add Vault later maybe?)
- Use Keycloak for identity management, everything else set up to refer to that

Bootstrap sequence:

- Create cluster (EKS auto mode for example)
- Create TLS key (using pre-defined DNS zone)
- Install External DNS (if necessary)
- Install ArgoCD (root token access only)
  - Create infrastructure ApplicationSet, Project, Repository (public, no auth), put all in ArgoCD Helm chart extra templates

Then:

- Install ESO
- Install Keycloak
- Keycloak client for ArgoCD

Then:

- Keycloak OIDC for ArgoCD
- Project
