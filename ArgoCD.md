```mermaid
flowchart TD
  
  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[ArgoCD Namespace]
      proj-admin[Project Admin]
      proj-team-alpha[Project Team Alpha]
      repo-bootstrap[Repository Bootstrap]
    end
    subgraph ns-admin-wildcard[admin-* Namespace]
      subgraph ns-admin-keycloak[admin-keycloak Namespace]
        k8s-keycloak[Keycloak Deployment]
      end
      subgraph ns-admin-config[admin-config Namespace]
        repo-admin[Repository Admin]
        applicationset-keycloak[ApplicationSet Keycloak]
      end
    end
    subgraph ns-team-alpha-wildcard[team-alpha-* Namespace]
      subgraph ns-team-alpha-config[Team Alpha Config Namespace]
        repo-team-alpha[Repository Team Alpha]
        applicationset-nginx[ApplicationSet NGINX]
      end
      subgraph ns-team-alpha-nginx[team-alpha-nginx Namespace]
        k8s-nginx[NGNIX Deployment]
      end
    end
  end
  subgraph github[GitHub]
    git-iac-k8s-bootstrap[Git iac-k8s-bootstrap]
    git-iac-k8s-admin[Git iac-k8s-admin]
    git-iac-k8s-team-alpha[Git iac-k8s-team-alpha]
  end
  proj-admin--- |grants access to|ns-admin-wildcard
  proj-team-alpha--- |grants access to|ns-team-alpha-wildcard
  repo-bootstrap--- |credentials for|git-iac-k8s-bootstrap

```