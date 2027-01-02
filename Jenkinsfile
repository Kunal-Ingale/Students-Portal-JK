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
            echo "Current Branch: ${env.GIT_BRANCH}"      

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

        stage('Application Health Check') {
            steps {
            timeout(time: 2, unit: 'MINUTES') {
            retry(5) {
                sleep 5

                sh '''
                    echo "Checking Frontend"
                    curl -fsS --max-time 5 http://localhost:8081 > /dev/null

                    echo "Checking Backend and Database"
                    curl -fsS --max-time 5 http://localhost:3500/health

                    echo "Checking Nginx Reverse Proxy"
                    curl -fsS --max-time 5 http://localhost:8081/api/health
                '''
            }
        }
    }
}

        stage('Push Images to Docker Hub') {
            when {
            expression {
            env.GIT_BRANCH == 'origin/main'
            }
              }

          steps {
          withCredentials([
            usernamePassword(
                credentialsId: '69b9edf3-52d3-45c8-b650-07c6a79fa810',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_TOKEN'
            )
            ]) {
            sh '''
                set +x

               DOCKER_CONFIG=$(mktemp -d)
               export DOCKER_CONFIG
                trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                echo "$DOCKER_TOKEN" | docker login \
                -u "$DOCKER_USER" --password-stdin

                docker push ${DOCKERHUB_USER}/student-db:${IMAGE_TAG}

                docker push ${DOCKERHUB_USER}/student-backend:${IMAGE_TAG}

                docker push ${DOCKERHUB_USER}/student-frontend:${IMAGE_TAG}
            '''
            }
    }
}
        }

        }