pipeline {
    agent any

    stages {

        stage('Build Maven Project') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Podman Image') {
            steps {
                bat 'podman build -t cicd .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'podman run cicd'
            }
        }
    }
}