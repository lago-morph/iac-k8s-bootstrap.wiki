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
`ApplicationSet` is used to pass arguments (e.g., domain name) using k8s annotations and then use those arguments when creating the `Application`.

```mermaid
flowchart RL
  classDef bootstrapClass fill:#ffa
  classDef adminClass fill:#8df
  classDef adminGenClass fill:#dff
  classDef adminForTeamAlphaClass fill:#bfb
  classDef teamAlphaClass fill:#fcc

  subgraph cluster[K8s Cluster]
    subgraph ns-argocd[_Namespace_ argocd]
      proj-admin["`_Project_ admin
                  _**can deploy to**_ admin-*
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
        subgraph dir-admin-config[_dir_ iac-k8s-admin/config]
            applicationset-keycloak["`_ApplicationSet_ keycloak
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            applicationset-monitoring["`_ApplicationSet_ monitoring
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            applicationset-argo-workflows["`_ApplicationSet_ argo-workflows
                                _**in**_ iac-k8s-admin/config`"]:::adminClass
            proj-team-alpha["`_Project_ team-alpha`"]:::adminForTeamAlphaClass
            application-team-alpha["`_Application_ team-alpha`"]:::adminForTeamAlphaClass
            repo-team-alpha["`_Repository_ team-alpha`"]:::adminForTeamAlphaClass
        end
            application-keycloak["`_Application_ keycloak
                                _**scans**_ iac-k8s-admin/keycloak`"]:::adminGenClass
            application-monitoring["`_Application_ monitoring
                                _**scans**_ iac-k8s-admin/monitoring`"]:::adminGenClass
            application-argo-workflows["`_Application_ argo-workflows
                                _**scans**_ iac-k8s-admin/argo-workflows`"]:::adminGenClass

      end
      subgraph ns-admin-keycloak[_Namespace_ admin-keycloak]
        k8s-keycloak[_Deployment_ Keycloak]:::adminGenClass
      end
      subgraph ns-admin-monitoring[_Namespace_ admin-monitoring]
        k8s-prometheus[_Deployment_ prometheus]:::adminGenClass
        k8s-grafana[_Deployment_ grafana]:::adminGenClass
      end
      subgraph ns-admin-argo-workflows[_Namespace_ admin-argo-workflows]
        k8s-argo-workflows[_Deployment_ argo-workflows]:::adminGenClass
      end
    end
  end
  applicationset-keycloak--- |generates|application-keycloak
  applicationset-monitoring--- |generates|application-monitoring
  applicationset-argo-workflows--- |generates|application-argo-workflows 
  application-keycloak--- |member of|proj-admin
  application-monitoring--- |member of|proj-admin
  application-argo-workflows--- |member of|proj-admin
  application-keycloak--- |manages lifecycle of|k8s-keycloak
  application-monitoring--- |manages lifecycle of|k8s-prometheus
  application-monitoring--- |manages lifecycle of|k8s-grafana
  application-argo-workflows--- |manages lifecycle of|k8s-argo-workflows
  application-admin--- |manages lifecycle of|dir-admin-config
  application-admin--- |member of|proj-admin
  proj-admin--- |can access|repo-admin
```
```mermaid
flowchart RL
  classDef bootstrapClass fill:#ffa
  classDef adminClass fill:#8df
  classDef adminForTeamAlphaClass fill:#bfb
  classDef adminForTeamAlphaGenClass fill:#dfd
  classDef teamAlphaClass fill:#fcc
  classDef teamAlphaGenClass fill:#fee

  subgraph cluster[K8s Cluster]
     
      subgraph ns-admin-config[_Namespace_ admin-config]
        subgraph dir-admin-config[_dir_ iac-k8s-admin/config]
            applicationset-keycloak["`_ApplicationSet_ keycloak`"]:::adminClass
            applicationset-monitoring["`_ApplicationSet_ monitoring`"]:::adminClass
            applicationset-argo-workflows["`_ApplicationSet_ argo-workflows`"]:::adminClass
            proj-team-alpha["`_Project_ team-alpha
                  _**can deploy to**_ team-alpha-*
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
        subgraph dir-team-alpha-config[_dir_ iac-k8s-team-alpha/config]
          applicationset-nginx["`_ApplicationSet_ nginx
                                  _**in**_ iac-k8s-team-alpha/config`"]:::teamAlphaClass
          applicationset-wordpress["`_ApplicationSet_ wordpress
                                  _**in**_ iac-k8s-team-alpha/config`"]:::teamAlphaClass
        end
        application-nginx["`_Application_ nginx
                                  _**scans**_ iac-k8s-team-alpha/nginx`"]:::teamAlphaGenClass
        application-wordpress["`_Application_ wordpress
                                  _**scans**_ iac-k8s-team-alpha/wordpress`"]:::teamAlphaGenClass
      end
      subgraph ns-team-alpha-nginx[_Namespace_ team-alpha-nginx]
        k8s-nginx[_Deployment_ nginx]:::teamAlphaGenClass
      end
      subgraph ns-team-alpha-wordpress[_Namespace_ team-alpha-wordpress]
        k8s-wordpress[_Deployment_ wordpress]:::teamAlphaGenClass
      end
    end
  end
  proj-team-alpha--- |can access|repo-team-alpha
  application-team-alpha--- |member of|proj-team-alpha
  application-team-alpha--- |manages lifecycle of|dir-team-alpha-config
  applicationset-nginx--- |generates|application-nginx
  application-nginx--- |manages lifecycle of|k8s-nginx
  applicationset-wordpress--- |generates|application-wordpress
  application-wordpress--- |manages lifecycle of|k8s-wordpress
  application-nginx--- |member of|proj-team-alpha
  application-wordpress--- |member of|proj-team-alpha
```
