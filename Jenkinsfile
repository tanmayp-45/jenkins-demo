pipeline {
    agent any // The default fallback agent

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Pulling code...'
            }
        }
        
        stage('Verify Python Version') {
            // Jenkins will automatically pull this official Python image from Docker Hub
            agent {
                docker { image 'python:3.11-slim' }
            }
            steps {
                echo 'This stage is running INSIDE a Python Docker container!'
                // This will print the version inside the container, proving it works
                sh 'python3 --version' 
            }
        }

        stage('Verify Node Version') {
            // A completely different container for a different tool!
            agent {
                docker { image 'node:20-alpine' }
            }
            steps {
                echo 'This stage is running INSIDE a Node.js Docker container!'
                sh 'node --version'
            }
        }
    }
}
