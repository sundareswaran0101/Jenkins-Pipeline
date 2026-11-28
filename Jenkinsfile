// This is first file
//SEcond change
//Third test
pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
            }
        }

        stage('Code Review') {
            steps {
                sh 'mvn pmd:pmd'
            }
        }

        stage('Compile Code') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test the Code') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
