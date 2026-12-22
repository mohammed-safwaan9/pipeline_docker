pipeline {
    agent any

    stages {
        stage('Run app.py') {
            steps {
                bat 'C:/Users/User/AppData/Local/Python/bin/python.exe app.py'
            }
        }

        stage('Docker image') {
            steps {
                bat 'C:/Users/User/AppData/Local/Programs/DockerDesktop/resources/bin/docker build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('Push image') {
            steps {
                bat 'C:/Users/User/AppData/Local/Programs/DockerDesktop/resources/bin/docker push localhost:5000/abh-app:1'
            }
        }
    }
}
