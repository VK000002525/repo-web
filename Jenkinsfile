pipeline {
    agent any

    environment {
        IMAGE = "vk0025/my-image:v${BUILD_NUMBER}"
    }

    stages {
        stage('Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh '''
                        echo "$PASS" | docker login -u "$USER" --password-stdin
                        docker build -t $IMAGE .
                        docker push $IMAGE
                    '''
                }
            }
        }

        stage('Deploy to Kind') {
            steps {
                sh """
                    kubectl config use-context kind-kind
                    kubectl set image deployment/my-web-deployment my-web-container=$IMAGE
                    kubectl rollout status deployment/my-web-deployment
                """
            }
        }
    }
}
