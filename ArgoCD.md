```mermaid
flowchart TD
  
  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin[_Project_ admin]
      repo-bootstrap[_Repository_ bootstrap]
      application-admin[_Application_ admin]
    end
    subgraph ns-admin-wildcard[_NS group_ admin-*]
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]
      end
      subgraph ns-admin-config[_Namespace_ admin-config]
        repo-admin["`_Repository_ admin
                    **file** iac-k8s-bootstrap/config
                    **git** iac-k8s-admin`"]
        applicationset-keycloak[_ApplicationSet_ keycloak]
      end
    end
  end
  subgraph github[GitHub]
    git-iac-k8s-bootstrap[_Git_ iac-k8s-bootstrap]
    git-iac-k8s-admin[_Git_ iac-k8s-admin]
    git-iac-k8s-team-alpha[_Git_ iac-k8s-team-alpha]
  end
  proj-admin--- |can deploy in|ns-admin-wildcard
  repo-bootstrap--- |credentials for|git-iac-k8s-bootstrap
  repo-admin--- |credentials for|git-iac-k8s-admin
  applicationset-keycloak--- |manages lifecycle of|k8s-keycloak
  applicationset-keycloak--- |monitors|git-iac-k8s-admin
  application-admin--- |monitors|git-iac-k8s-admin
  application-admin--- |manages lifecycle of|applicationset-keycloak
```
```mermaid
flowchart TD
  
  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin[_Project_ admin]
      proj-team-alpha[_Project_ team-alpha]
      repo-bootstrap[_Repository_ bootstrap]
      application-admin[_Application_ admin]
    end
    subgraph ns-admin-wildcard[_NS group_ admin-*]
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]
      end
      subgraph ns-admin-config[_Namespace_ admin-config]
        repo-admin[_Repository_ admin]
        applicationset-keycloak[_ApplicationSet_ keycloak]
      end
    end
    subgraph ns-team-alpha-wildcard[_NS group_ team-alpha-*]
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
  proj-admin--- |can deploy in|ns-admin-wildcard
  proj-team-alpha--- |can deploy in|ns-team-alpha-wildcard
  repo-bootstrap--- |credentials for|git-iac-k8s-bootstrap
  repo-admin--- |credentials for|git-iac-k8s-admin
  repo-team-alpha--- |credentials for|git-iac-k8s-team-alpha
  applicationset-nginx--- |manages lifecycle of|k8s-nginx
  applicationset-nginx--- |monitors|git-iac-team-alpha
  applicationset-keycloak--- |manages lifecycle of|k8s-keycloak
  applicationset-keycloak--- |monitors|git-iac-k8s-admin
  application-admin--- |monitors|git-iac-k8s-admin
  application-admin--- |manages lifecycle of|applicationset-keycloak
```
