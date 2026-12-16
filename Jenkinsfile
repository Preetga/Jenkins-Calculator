pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java project'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing test cases'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating application package'
                sh 'mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing source code'
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar -Dsonar.projectKey=Jenkins-Calculator'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully'
        }
        failure {
            echo 'Pipeline execution failed'
        }
    }
}
