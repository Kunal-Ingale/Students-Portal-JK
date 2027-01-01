pipeline{
    agent any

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
            }


        }

        stage('Build Database Image'){
            steps{
                echo "Building DB image"
                sh 'docker build -t student-db:latest ./database'
            }
        }

        stage('Build Backend Image'){
            steps{
                echo "Building Backend Image"
                sh 'docker build -t student-backend:latest ./backend'
            }
        }

        stage('Build Frontend Image'){
            steps{
                echo "Building Frontend Image"
                sh 'docker build -t student-frontend:latest ./frontend'
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh '''
                docker image inspect student-db:latest > /dev/null
                docker image inspect student-backend:latest > /dev/null
                docker image inspect student-frontend:latest > /dev/null

                docker images --filter "reference=student-*"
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