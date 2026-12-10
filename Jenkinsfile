pipeline {
    agent { label 'built-in' }

    stage('Deploy') {
            steps {
                    sh '''
                         echo "Checking kubeconfig..."
                          kubectl --kubeconfig="$KUBECONFIG" config get-contexts
                       '''
                }
            }
        
    }

