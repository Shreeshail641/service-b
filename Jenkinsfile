@Library('jenkins-shared-library') _
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                myBuild()
            }
        }
        stage('Deploy') {
            steps {
                myDeploy("service-b")
            }
        }
    }

    post {
        always {
            myNotify("Service B pipeline completed")
        }
    }
}
