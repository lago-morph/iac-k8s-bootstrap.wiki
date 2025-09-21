```mermaid
flowchart TD
  
  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin["`_Project_ admin
                  _**created by bootstrap**_`"]
      application-admin["`_Application_ admin
                  _**scans**_ iac-k8s-admin/config
                  _**created by bootstrap**_`"]
      repo-admin["`_Repository_ admin
                  _**access**_ to iac-k8s-admin
                  _**created by bootstrap**_`"]
    end
    subgraph ns-admin-wildcard[_NS group_ admin-*]
      
      subgraph ns-admin-config[_Namespace_ admin-config]
        subgraph dir-admin-config[_dir_ config]
          subgraph dir-admin-config-applicationset[_dir_ config/applicationset]
            applicationset-keycloak["`_ApplicationSet_ keycloak
                                _**scans**_ iac-k8s-admin/keycloak
                                _**in**_ iac-k8s-admin/config`"]
            applicationset-monitoring["`_ApplicationSet_ monitoring
                                _**scans**_ iac-k8s-admin/monitoring
                                _**in**_ iac-k8s-admin/config`"]
            applicationset-argo-workflows["`_ApplicationSet_ argo-workflows
                                _**scans**_ iac-k8s-admin/argo-workflows
                                _**in**_ iac-k8s-admin/config`"]
          end
          subgraph dir-admin-config-teams[_dir_ config/teams]
   
            proj-team-alpha["`_Project_ team-alpha
                  _**in**_ iac-k8s-admin/config`"]
            application-team-alpha["`_Application_ team-alpha
                    _**scans**_ iac-k8s-team-alpha/config
                  _**in**_ iac-k8s-admin/config`"]
            repo-team-alpha["`_Repository_ team-alpha
                  _**access**_ to iac-k8s-team-alpha
                  _**in**_ iac-k8s-admin/config`"]
          end
        end
      end
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]
      end
      subgraph ns-admin-monitoring[_Namespace_ admin-monitoring]
        k8s-prometheus[_Deployment_ prometheus]
        k8s-grafana[_Deployment_ grafana]
      end
      subgraph ns-admin-argo-workflows[_Namespace_ admin-argo-workflows]
        k8s-argo-workflows[_Deployment_ argo-workflows]
      end
    end
    subgraph ns-team-alpha-wildcard[_NS group_ team-alpha-*]
      subgraph ns-team-alpha-config[_Namespace_ team-alpha-config]
        applicationset-nginx["`_ApplicationSet_ nginx
                                _**scans**_ iac-k8s-team-alpha/nginx
                                _**in**_ iac-k8s-team-alpha/config`"]
      end
      subgraph ns-team-alpha-nginx[_Namespace_ team-alpha-nginx]
        k8s-nginx[_Deployment_ nginx]
      end
    end
  end
  applicationset-keycloak--- |manages lifecycle of|k8s-keycloak
  applicationset-monitoring--- |manages lifecycle of|k8s-prometheus
  applicationset-monitoring--- |manages lifecycle of|k8s-grafana
  applicationset-argo-workflows--- |manages lifecycle of|k8s-argo-workflows
  application-admin--- |manages lifecycle of|applicationset-keycloak
  application-admin--- |manages lifecycle of|applicationset-monitoring
  application-admin--- |manages lifecycle of|applicationset-argo-workflows
  application-admin--- |manages lifecycle of|proj-team-alpha
  application-admin--- |manages lifecycle of|repo-team-alpha
  application-admin--- |manages lifecycle of|application-team-alpha
  application-admin--- |member of|proj-admin
  proj-admin--- |can access|repo-admin
  proj-team-alpha--- |can access|repo-team-alpha
  application-team-alpha--- |member of|proj-team-alpha
  application-team-alpha--- |manages lifecycle of|applicationset-nginx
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
