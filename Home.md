# Objective

The objective is to create a cloud-hosted experimentation environment to learn about Kubernetes at a professional level.  The local development environment is very light - just enough to store some secrets and to get a cloud environment up and running.

# Structure

## Preparation

- Save information about cloud account
- Install cloud provider CLI
- Generate personal SSH key
- Generate self-signed certificate authority (CA) data
- Set local environment variables to point at the things above
  - AWS_AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_DEFAULT_REGION
  - SSH_KEY_DIR (path where there are two files, <keyname> and <keyname>.pub)
  - SSH_KEY_FILE (filename of ssh private key - assumed that public key is ${SSH_KEY_FILE}.pub)
  - CA_DIR (directory with ca.crt and ca.key - should be separated, not in one file with .pem)
- Modify browser to trust self-signed CA

## Bootstrap


- clone public git repo
- `make bootstrap`
  - 
