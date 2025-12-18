pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                echo 'Running test stage'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
    }
}

