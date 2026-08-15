# Security Policy

Do not commit credentials, API keys, cloud account identifiers, private endpoints, kubeconfig files, or production secret manifests.

Use Jenkins Credentials, Kubernetes Secrets, AWS IAM roles, or an external secret manager for sensitive values. If a secret is accidentally committed, revoke/rotate it immediately and remove it from Git history before publishing.
