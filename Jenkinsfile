pipeline {
    agent { label 'built-in' }

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/vmalge/k8s-deployment.git'
            }
        }

        stage('Deploy') {
            steps {
                
                    sh '''
                        kubectl apply -f deployment.yml
                        kubectl rollout status deployment/my-deployment --timeout=120s
                        kubectl get pods
                    '''
                }
            
        }
    }
}
