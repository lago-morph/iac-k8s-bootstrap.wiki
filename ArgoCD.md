```mermaid
flowchart LR
  
  subgraph ns-argocd[ArgoCD Namespace] TD
    proj-admin[Project Admin]
    proj-team-alpha[Project Team Alpha]
    repo-bootstrap[Repository Bootstrap]
  end
  subgraph ns-admin-config[admin-config Namespace]
    repo-admin[Repository Admin]
    applicationset-keycloak[ApplicationSet Keycloak]
  end
  subgraph ns-admin-keycloak[team-alpha-nginx Namespace]
    k8s-nginx[NGNIX Deployment]
  end
  subgraph ns-team-alpha-config[Team Alpha Config Namespace]
    repo-team-alpha[Repository Team Alpha]
    applicationset-nginx[ApplicationSet NGINX]
  end
  subgraph ns-team-alpha-nginx[team-alpha-nginx Namespace]
    k8s-nginx[NGNIX Deployment]
  end
  subgraph github[GitHub]
    git-iac-k8s-bootstrap[Git iac-k8s-bootstrap]
    git-iac-k8s-admin[Git iac-k8s-admin]
    git-iac-k8s-team-alpha[Git iac-k8s-team-alpha]
  end
```