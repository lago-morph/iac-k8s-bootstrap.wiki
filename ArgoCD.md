```mermaid
flowchart LR
  classDef bootstrapClass fill:#ffa
  classDef adminClass fill:#8df
  classDef adminForTeamAlphaClass fill:#bfb
  classDef teamAlphaClass fill:#fcc

  subgraph Legend
    bootstrap[Created during bootstrap]:::bootstrapClass
    admin[Created by admins for platform services]:::adminClass
    admin-for-team-alpha[Created by admins for teams]:::adminForTeamAlphaClass
    team-alpha[Created by members of team alpha]:::teamAlphaClass
  end
```
`ApplicationSet` is used instead of `Application` because I can pass arguments (e.g., domain name) to them through k8s annotations and use those arguments when creating the `Application`.

```mermaid
flowchart RL
  classDef bootstrapClass fill:#ffa
  classDef adminClass fill:#8df
  classDef adminForTeamAlphaClass fill:#bfb
  classDef teamAlphaClass fill:#fcc

  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin["`_Project_ admin
                  _**deploy to**_ admin-*
                  _**created by bootstrap**_`"]:::bootstrapClass
      application-admin["`_Application_ admin
                  _**scans**_ iac-k8s-admin/config
                  _**created by bootstrap**_`"]:::bootstrapClass
      repo-admin["`_Repository_ admin
                  _**access**_ to iac-k8s-admin
                  _**created by bootstrap**_`"]:::bootstrapClass
    end
    subgraph ns-admin-wildcard[_NS group_ admin-*]
      
      subgraph ns-admin-config[_Namespace_ admin-config]
        subgraph dir-admin-config[_dir_ config]
            applicationset-keycloak["`_ApplicationSet_ keycloak
                                _**scans**_ iac-k8s-admin/keycloak
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            applicationset-monitoring["`_ApplicationSet_ monitoring
                                _**scans**_ iac-k8s-admin/monitoring
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            applicationset-argo-workflows["`_ApplicationSet_ argo-workflows
                                _**scans**_ iac-k8s-admin/argo-workflows
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            proj-team-alpha["`_Project_ team-alpha`"]:::adminForTeamAlphaClass
            application-team-alpha["`_Application_ team-alpha`"]:::adminForTeamAlphaClass
            repo-team-alpha["`_Repository_ team-alpha`"]:::adminForTeamAlphaClass
        end
      end
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]:::adminClass
      end
      subgraph ns-admin-monitoring[_Namespace_ admin-monitoring]
        k8s-prometheus[_Deployment_ prometheus]:::adminClass
        k8s-grafana[_Deployment_ grafana]:::adminClass
      end
      subgraph ns-admin-argo-workflows[_Namespace_ admin-argo-workflows]
        k8s-argo-workflows[_Deployment_ argo-workflows]:::adminClass
      end
    end
  end
  applicationset-keycloak--- |manages lifecycle of|k8s-keycloak
  applicationset-monitoring--- |manages lifecycle of|k8s-prometheus
  applicationset-monitoring--- |manages lifecycle of|k8s-grafana
  applicationset-argo-workflows--- |manages lifecycle of|k8s-argo-workflows
  application-admin--- |manages lifecycle of|dir-admin-config
  application-admin--- |member of|proj-admin
  proj-admin--- |can access|repo-admin
```
```mermaid
flowchart RL
  classDef bootstrapClass fill:#ffa
  classDef adminClass fill:#8df
  classDef adminForTeamAlphaClass fill:#bfb
  classDef teamAlphaClass fill:#fcc

  subgraph cluster[K8s Cluster]
     
      subgraph ns-admin-config[_Namespace_ admin-config]
        subgraph dir-admin-config[_dir_ config]
               applicationset-keycloak["`_ApplicationSet_ keycloak`"]:::adminClass
            applicationset-monitoring["`_ApplicationSet_ monitoring`"]:::adminClass
            applicationset-argo-workflows["`_ApplicationSet_ argo-workflows`"]:::adminClass
            proj-team-alpha["`_Project_ team-alpha
                  _**deploy to**_ team-alpha-*
                  _**in**_ iac-k8s-admin/config`"]:::adminForTeamAlphaClass
            application-team-alpha["`_Application_ team-alpha
                    _**scans**_ iac-k8s-team-alpha/config
                  _**in**_ iac-k8s-admin/config`"]:::adminForTeamAlphaClass
            repo-team-alpha["`_Repository_ team-alpha
                  _**access**_ to iac-k8s-team-alpha
                  _**in**_ iac-k8s-admin/config`"]:::adminForTeamAlphaClass
        end
      end
    subgraph ns-team-alpha-wildcard[_NS group_ team-alpha-*]
      subgraph ns-team-alpha-config[_Namespace_ team-alpha-config]
        applicationset-nginx["`_ApplicationSet_ nginx
                                _**scans**_ iac-k8s-team-alpha/nginx
                                _**in**_ iac-k8s-team-alpha/config`"]:::teamAlphaClass
      end
      subgraph ns-team-alpha-nginx[_Namespace_ team-alpha-nginx]
        k8s-nginx[_Deployment_ nginx]:::teamAlphaClass
      end
    end
  end
  proj-team-alpha--- |can access|repo-team-alpha
  application-team-alpha--- |member of|proj-team-alpha
  application-team-alpha--- |manages lifecycle of|applicationset-nginx
  applicationset-nginx--- |manages lifecycle of|k8s-nginx
```
