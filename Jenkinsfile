pipeline {
    agent any

    stages {
        stage('Check Git') {
            steps {
                sh 'git --version'
            }
        }
        stage('Check Docker Images') {
            steps {
                echo 'Checking Docker Images'
                sh 'docker images'
            }
        }
        stage('Pull Docker Image') {
            steps {
                echo 'Pulling Docker Image from Docker Hub'
                sh 'docker --version'
                sh 'docker pull nginx'
            }
        }
        stage('List Docker Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}
