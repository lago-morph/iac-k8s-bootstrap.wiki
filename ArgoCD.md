```mermaid
flowchart TD
  
  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin[_Project_ admin]
      proj-team-alpha[_Project_ team-alpha]
      repo-bootstrap[_Repository_ bootstrap]
    end
    subgraph ns-admin-wildcard[_Namespace group_ admin-*]
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]
      end
      subgraph ns-admin-config[_Namespace_ admin-config]
        repo-admin[_Repository_ admin]
        applicationset-keycloak[_ApplicationSet_ keycloak]
      end
    end
    subgraph ns-team-alpha-wildcard[_Namespace group_ team-alpha-*]
      subgraph ns-team-alpha-config[_Namespace_ team-alpha-config]
        repo-team-alpha[_Repository_ team-alpha]
        applicationset-nginx[_ApplicationSet_ nginx]
      end
      subgraph ns-team-alpha-nginx[_Namespace_ team-alpha-nginx]
        k8s-nginx[_Deployment_ nginx]
      end
    end
  end
  subgraph github[GitHub]
    git-iac-k8s-bootstrap[_Git_ iac-k8s-bootstrap]
    git-iac-k8s-admin[_Git_ iac-k8s-admin]
    git-iac-k8s-team-alpha[_Git_ iac-k8s-team-alpha]
  end
  proj-admin--- |grants access to|ns-admin-wildcard
  proj-team-alpha--- |grants access to|ns-team-alpha-wildcard
  repo-bootstrap--- |credentials for|git-iac-k8s-bootstrap

```