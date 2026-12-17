pipeline {
    agent any

    environment {
        IMAGE_NAME = 'tech-website'
        IMAGE_TAG = "${BUILD_NUMBER}"
        CONTAINER_NAME = 'tech-website'
    }

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f $CONTAINER_NAME || true

                    docker run -d \
                    --name $CONTAINER_NAME \
                    -p 80:80 \
                    $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl --retry 5 --retry-connrefused \
                    -fsS http://$(docker inspect \
                    -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
                    $CONTAINER_NAME):80 > /dev/null
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
