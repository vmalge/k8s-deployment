pipeline {
    agent { label 'built-in' }

    stages {
        stage('Deploy') {
            steps {
                    sh '''
                        echo "Checking kubeconfig..."
                        kubectl --kubeconfig="$KUBECONFIG" config get-contexts
                        kubectl apply -f deployment.yml
                        kubectl rollout status deployment/my-deployment --timeout=120s
                        kubectl get pods
                    '''
                }
            }
    }
}
