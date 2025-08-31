# 2025-08-30

## External DNS addon

I get the following error message when installing this:
```
IAM permissions are required for "external-dns" addon; the recommended way to provide IAM permissions for "external-dns" addon is via pod identity associations; after addon creation is completed, add all recommended policies to the config file, under `addon.PodIdentityAssociations`, and run `eksctl update addon`
2025-08-30 22:41:05 [ℹ]  creating addon: external-dns
Error: addon status transitioned to "DEGRADED"
```

So I think this means I need to install the pod identity association addon first?

## EKS cluster with eksctl

```
cat << EOF > cluster.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: basic-cluster
  region: us-east-1

nodeGroups:
  - name: ng-1
    instanceType: t3.medium
    desiredCapacity: 4
    volumeSize: 80
    iam:
      withAddonPolicies:
        ebs: true
        efs: true

autoModeConfig:
    enabled: true
    nodePools: []

addons:
  - name: "metrics-server"
  - name: "eks-pod-identity-agent"
  - name: "vpc-cni"
  - name: "external-dns"
  - name: "kube-proxy"
  - name: "coredns"
  - name: "aws-efs-csi-driver"
EOF
```

```
eksctl create cluster -f cluster.yaml
```

## Creating TLS cert from AWS command line

```
# The temporary environment has a DNS zone assigned to it.  
DNS_ZONE=$(aws route53 list-hosted-zones)
ZONE_ID=$(echo $DNS_ZONE | jq -r .HostedZones[0].Id)
# DNS name ends with a ".", so we need to get rid of that
DNS_NAME=$(echo $DNS_ZONE | jq -r .HostedZones[0].Name | sed -e "s/\.$//")

# Request the certificate, and convert the response into an ARN
REQUEST_OUTPUT=$(aws acm request-certificate --domain-name $DNS_NAME --validation-method DNS)
CERT_ARN=$(echo $REQUEST_OUTPUT | jq -r .CertificateArn)

# We still need to verify.  Grab the information needed to do that
DESCRIBE_OUTPUT=$(aws acm describe-certificate --certificate-arn $CERT_ARN)
RR_NAME=$(echo $DESCRIBE_OUTPUT | jq -r .Certificate.DomainValidationOptions[0].ResourceRecord.Name)
RR_TYPE=$(echo $DESCRIBE_OUTPUT | jq -r .Certificate.DomainValidationOptions[0].ResourceRecord.Type)
RR_VALUE=$(echo $DESCRIBE_OUTPUT | jq -r .Certificate.DomainValidationOptions[0].ResourceRecord.Value)

cat << EOF > changes.json
    {
        "Changes": [
            {
                "Action": "CREATE",
                "ResourceRecordSet": {
                    "Name": "$RR_NAME",
                    "Type": "$RR_TYPE",
                    "TTL": 300,
                    "ResourceRecords": [
                        {
                            "Value": "$RR_VALUE"
                        }
                    ]
                }
            }
        ]
    }
EOF

aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://changes.json

# Check to see if it has been validated (this can take 30 seconds to 15 minutes depending on your luck)
aws acm get-certificate --certificate-arn $CERT_ARN
```