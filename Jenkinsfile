pipeline {

    agent any

    environment {
        PROJECT_NAME = "Infrastructure-Monitoring"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'

                checkout scm
            }
        }

        stage('Validate Configuration') {
            steps {
                echo 'Validating Docker Compose configuration...'

                sh 'docker compose config -q'
            }
        }

        stage('Build Application Image') {
            steps {
                echo 'Building Flask application Docker image...'

                sh 'docker compose build app'
            }
        }

        stage('Stop Existing Containers') {
            steps {
                echo 'Stopping existing monitoring stack...'

                sh 'docker compose down || true'
            }
        }

        stage('Deploy Monitoring Stack') {
            steps {
                echo 'Starting monitoring stack...'

                sh 'docker compose up -d'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking running containers...'

                sh 'docker compose ps'
            }
        }

        stage('Health Check') {
            steps {
                echo 'Waiting for services to start...'

                sleep 10

                sh '''
                    curl -f http://localhost:5000/ || exit 1
                    curl -f http://localhost:9090/-/healthy || exit 1
                    curl -f http://localhost:3000/api/health || exit 1
                    curl -f http://localhost:9093/-/healthy || exit 1
                '''
            }
        }
    }

    post {

        success {
            echo '======================================'
            echo 'Infrastructure Monitoring Deployment'
            echo 'SUCCESSFUL'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'Infrastructure Monitoring Deployment'
            echo 'FAILED'
            echo 'Check Jenkins console output.'
            echo '======================================'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}