pipeline{
    agent any

    environment {
    DOCKERHUB_USER = 'kunaal2311'
    }

    stages{
        stage('Environment Check') {
            steps {
                sh '''
                    whoami
                    pwd
                    ls -la
                    docker --version
                    docker compose version
                    docker ps
                '''
                script {
                env.IMAGE_TAG = sh(
                script: 'git rev-parse --short HEAD',
                returnStdout: true
                 ).trim()
                }

            echo "Image Version: ${env.IMAGE_TAG}"
            }
            


        }

        stage('Build Database Image'){
            steps{
                echo "Building DB image"
                sh 'docker build -t student-db:latest -t ${DOCKERHUB_USER}/student-db:${IMAGE_TAG} ./database'
            }
        }

        stage('Build Backend Image'){
            steps{
                echo "Building Backend Image"
                sh 'docker build -t student-backend:latest -t ${DOCKERHUB_USER}/student-backend:${IMAGE_TAG} ./backend'
            }
        }

        stage('Build Frontend Image'){
            steps{
                echo "Building Frontend Image"
                sh 'docker build -t student-frontend:latest -t ${DOCKERHUB_USER}/student-frontend:${IMAGE_TAG} ./frontend'
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh '''
                docker image inspect student-db:latest > /dev/null
                docker image inspect student-backend:latest > /dev/null
                docker image inspect student-frontend:latest > /dev/null

                docker image inspect  ${DOCKERHUB_USER}/student-db:${IMAGE_TAG} > /dev/null
                docker image inspect  ${DOCKERHUB_USER}/student-backend:${IMAGE_TAG} > /dev/null
                docker image inspect  ${DOCKERHUB_USER}/student-frontend:${IMAGE_TAG} > /dev/null

                docker images --filter "reference=student-*"
                docker images --filter "reference=${DOCKERHUB_USER}/student-*"
            '''
            }
        }

        stage('Start Apps'){
            steps{
                sh '''
                docker compose up -d
                docker compose ps

                '''
            }
        }



    }


}