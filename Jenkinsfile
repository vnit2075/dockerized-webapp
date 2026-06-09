pipeline {
    agent any

    environment{
        IMAGE_NAME = "username/mywebsite"
        CONTAINER_NAME = "mywebsite"
    }
    stages {
        stage('Checkout') {
            steps {
                git( branch: 'main',
                url: 'YOUR_REPO_URL_LINK'
                )
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword (
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'YOUR_DOCKERHUB_USERNAME',
                        passwordVariable: 'YOUR_DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''git
                     echo $YOUR_DOCKERHUB_PASSWORD | docker login -u $YOUR_DOCKERHUB_USERNAME --password-stdin
                     docker push $IMAGE_NAME:latest
                     '''
                }
            }
        }

        stage('Deploy') {
            steps{
                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true


                docker run -it -d \
                --name $CONTAINER_NAME \
                -p 80:80 \
                $IMAGE_NAME:latest
                '''
            }
        }
    }

}