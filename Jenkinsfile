pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Building College Management System'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                bat 'if exist student.txt (echo Test Passed) else (exit 1)'
            }
        }

        stage('Package') {
            steps {
                archiveArtifacts artifacts: 'student.txt'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment simulation completed!'
            }
        }
    }
}