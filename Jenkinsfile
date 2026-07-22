pipeline {
    agent any

    stages {

        stage('Checkout') {
            ...
        }

        stage('Node Version') {
            ...
        }

        stage('Install Dependencies') {
            ...
        }

        stage('ESLint') {
            ...
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline Finished.'
        }

        success {
            echo 'Build Successful'
        }

        failure {
            echo 'Build Failed'
        }
    }
}
