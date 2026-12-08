
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'abhay8218/jenkins-nginx-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Abhay8218/jenkins-nginx-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:latest .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop nginx-app || true
                    docker rm nginx-app || true

                    docker run -d \
                    --name nginx-app \
                    -p 8080:80 \
                    $DOCKER_IMAGE:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in 1 2 3 4 5; do
                        if curl -f http://localhost:8080; then
                            echo "Application deployed successfully!"
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "Deployment verification failed!"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
