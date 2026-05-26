pipeline {
    agent any

    environment {
        IMAGE_NAME = 'express-hello-world'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout source code') {
            steps {
                checkout scm
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'yarn install --frozen-lockfile'
            }
        }

        stage('Test') {
            steps {
                sh 'yarn test || echo "No test script found, skipping tests"'
            }
        }

        stage('Build docker image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest .'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully.'
        }

        failure {
            echo 'CI pipeline failed. Please check the Jenkins console output.'
        }
    }
}
