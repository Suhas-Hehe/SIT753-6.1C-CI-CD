pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Compile and package the code using Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Run unit tests using JUnit'
                echo 'Run integration tests using Maven Failsafe'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Analyse code quality using SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Check vulnerabilities using OWASP Dependency-Check'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploy to AWS EC2 staging server using AWS CodeDeploy'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Test the staging application using Postman and Newman'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Deploy to AWS EC2 production server using AWS CodeDeploy'
            }
        }
    }
}
