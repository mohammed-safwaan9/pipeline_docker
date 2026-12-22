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
                bat 'docker build -t localhost:5000/abh-app:1 .'
            }
        }

        stage('Push image') {
            steps {
                bat 'docker push localhost:5000/abh-app:1'
            }
        }
    }
}
