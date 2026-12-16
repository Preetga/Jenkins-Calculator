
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
                sh '/opt/homebrew/bin/mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing test cases'
                sh '/opt/homebrew/bin/mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating application package'
                sh '/opt/homebrew/bin/mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing source code'

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        /opt/homebrew/bin/mvn clean verify \
                        org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar \
                        -Dsonar.projectKey=Jenkins-Calculator
                    '''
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
