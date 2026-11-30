// This is first file
//SEcond change
//Third test
pipeline {
    agent any

    tools {
        maven 'mymaven'
    }
//Stages for the pipeline
    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
            }
        }

        stage('Code Review') {
            steps {
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
            }
        }

        stage('Compile Code') {
            steps {
                sh 'mvn compile'
                sh 'mvn pmd:pmd '
            }
        }

        stage('Test the Code') {
            steps {
                sh 'mvn compile'
                sh 'mvn pmd:pmd'    
                sh 'mvn test'
            }
            post {  
                success {
                    echo 'Tests passed!'
                    junit '**/target/surefire-reports/*.xml'
                    recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
                }
            }
        }
        stage('Package the Code') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
