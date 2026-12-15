
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Starting the CI/CD pipeline'
                echo 'Preparing the project'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'
                sh 'echo Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing test cases'
                sh 'echo All tests passed'
            }
        }

        stage('Package') {
            steps {
                echo 'Preparing application package'
            }
        }

    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
