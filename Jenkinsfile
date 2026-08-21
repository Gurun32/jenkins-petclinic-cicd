pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage - Tomcat deployment will be configured next'
            }
        }

        stage('Verify') {
            steps {
                echo 'Verify stage - application verification will be configured next'
            }
        }
    }
}
