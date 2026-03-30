pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                dir('C:/Users/YourName/project') {
                    sh 'javac Main.java'
                }
            }
        }

        stage('Test') {
            steps {
                dir('C:/Users/YourName/project') {
                    sh 'java Main'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
            }
        }
    }
}
