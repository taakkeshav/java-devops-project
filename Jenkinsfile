pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git 'https://github.com/taakkeshav/java-devops-project.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t takeshav/java-devops-project:v1 .'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push takeshav/java-devops-project:v1'
            }
        }
    }
}
