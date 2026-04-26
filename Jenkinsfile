@Library('jenkins-shared-library') _

pipeline {
    agent any
    environment {
        IMAGE_NAME = "my-app:${env.BUILD_NUMBER}"
    }
    stages {
        stage('Build JAR') {
            steps {
                buildJar()
            }
        }
        stage('Docker Login') {
            steps {
                dockerLogin()
            }
        }
        stage('Build Docker Image') {
            steps {
                buildImage(IMAGE_NAME)
            }
        }
        stage('Push Docker Image') {
            steps {
                dockerPush(IMAGE_NAME)
            }
        }
    }
}
