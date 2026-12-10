pipeline {
    agent { label 'built-in' }

    stages {
        stage('Deploy') {
            steps {
                    sh '''
                        kubectl apply -f deployment.yaml
                        kubectl rollout status deployment/my-deployment --timeout=120s
                        kubectl get pods
                    '''
                }
            }
    }
}
