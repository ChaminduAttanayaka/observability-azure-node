pipeline {
  agent any

  parameters {
    string(name: 'AZURE_RESOURCE_GROUP', defaultValue: '', description: 'AKS resource group')
    string(name: 'AKS_CLUSTER_NAME', defaultValue: '', description: 'AKS cluster name')
    string(name: 'OBS_NAMESPACE', defaultValue: 'observability', description: 'Kubernetes namespace')
  }

  environment {
    KUBECONFIG = "${WORKSPACE}/azure-kubeconfig"
  }

  stages {
    stage('Authenticate to Azure') {
      steps {
        withCredentials([
          string(credentialsId: 'azure-client-id', variable: 'AZURE_CLIENT_ID'),
          string(credentialsId: 'azure-client-secret', variable: 'AZURE_CLIENT_SECRET'),
          string(credentialsId: 'azure-tenant-id', variable: 'AZURE_TENANT_ID'),
          string(credentialsId: 'azure-subscription-id', variable: 'AZURE_SUBSCRIPTION_ID')
        ]) {
          sh '''
            set -eu
            az login --service-principal \
              --username "$AZURE_CLIENT_ID" \
              --password "$AZURE_CLIENT_SECRET" \
              --tenant "$AZURE_TENANT_ID" >/dev/null
            az account set --subscription "$AZURE_SUBSCRIPTION_ID"
            az aks get-credentials \
              --resource-group "$AZURE_RESOURCE_GROUP" \
              --name "$AKS_CLUSTER_NAME" \
              --file "$KUBECONFIG" \
              --overwrite-existing
          '''
        }
      }
    }

    stage('Create Grafana Secret') {
      steps {
        withCredentials([
          usernamePassword(credentialsId: 'grafana-admin', usernameVariable: 'GRAFANA_ADMIN_USER', passwordVariable: 'GRAFANA_ADMIN_PASSWORD')
        ]) {
          sh '''
            set -eu
            kubectl create namespace "$OBS_NAMESPACE" --dry-run=client -o yaml | kubectl apply -f -
            kubectl create secret generic grafana-credentials \
              --namespace "$OBS_NAMESPACE" \
              --from-literal=admin-user="$GRAFANA_ADMIN_USER" \
              --from-literal=admin-password="$GRAFANA_ADMIN_PASSWORD" \
              --dry-run=client -o yaml | kubectl apply -f -
          '''
        }
      }
    }

    stage('Deploy Observability') {
      steps {
        sh '''
          set -eu

          helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
          helm repo add grafana https://grafana.github.io/helm-charts
          helm repo update

          helm upgrade --install grafana grafana/grafana \
            --namespace "$OBS_NAMESPACE" \
            -f values/grafana-values.yaml

          helm upgrade --install prometheus prometheus-community/prometheus \
            --namespace "$OBS_NAMESPACE" \
            -f values/prometheus-values.yaml
        '''
      }
    }

    stage('Verify') {
      steps {
        sh '''
          set -eu
          kubectl get nodes
          kubectl get pods,pvc -n "$OBS_NAMESPACE"
          helm list -n "$OBS_NAMESPACE"
        '''
      }
    }
  }

  post {
    always {
      sh 'rm -f "$KUBECONFIG" || true'
    }
  }
}
