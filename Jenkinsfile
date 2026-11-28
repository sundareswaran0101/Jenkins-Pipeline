//New file
//This is first file
//No code is written here
pipeline{
agent any

tools{
    maven 'mymaven'
}
// Stage part starts here
stages{
    stage('Checkout Code'){
        steps{
        git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
    }
    }
    //Stage part starts here
    stage('Code Review'){
        steps{
        sh 'mvn pmd:pmd'
    }
    post{
        always {
            echo 'Code Review is completed'
        }
        success {
            echo 'Code Review is successful'
            echo 'Generating the PMD report'
            recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
        }
        failure {
            echo 'Code Review has failed'
        }
    }
    stage('Compile Code'){
        steps{
        sh 'mvn compile'
    }
    }
    stage('Test the code'){
        steps{
        sh 'mvn test'
    }
    post{success {
            echo 'Test cases are passed'
            junit 'target/surefire-reports./*.xml'
        }

        failure {
            echo 'Test cases are failed'
        }
    }
    stage('Package the code'){
        steps{
        sh 'mvn package'
    }
    }
}
}
