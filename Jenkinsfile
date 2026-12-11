pipeline {

    agent any

    environment {
        IMAGE_NAME = 'sanjusabu29/foodista'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading Foodista source code'

                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking project files'

                sh '''
                    test -f index.html
                    test -d css
                    test -d js
                    test -d images
                '''
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image'

                sh '''
                    docker build -t "$IMAGE_NAME:$IMAGE_TAG" .
                '''
            }
        }

        stage('Docker Test') {
            steps {
                echo 'Testing Foodista container'

                sh '''
                    docker rm -f foodista-test || true

                    docker run -d \
                    --name foodista-test \
                    -p 18080:80 \
                    "$IMAGE_NAME:$IMAGE_TAG"

                    sleep 5

                    curl -f http://localhost:18080/

                    docker rm -f foodista-test
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push "$IMAGE_NAME:$IMAGE_TAG"

                        docker tag "$IMAGE_NAME:$IMAGE_TAG" \
                        "$IMAGE_NAME:latest"

                        docker push "$IMAGE_NAME:latest"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Foodista Pipeline Successfully Completed!'
        }

        failure {
            echo 'Foodista Pipeline Failed!'
        }
    }
}
