pipeline {
    agent any 

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Pulling the latest code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Compiling the application code...'
                // This is where you would run 'mvn clean package' or 'npm run build'
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests and security scans...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application to the staging environment...'
            }
        }
    }
    
    post {
        always {
            echo 'Testing on Feature branch ...'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Sending alert notification.'
        }
    }
}
