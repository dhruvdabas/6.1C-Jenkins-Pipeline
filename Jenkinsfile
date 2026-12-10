pipeline {
    agent any

    environment {
        STAGING_SERVER = 'AWS EC2 Staging Instance'
        PRODUCTION_SERVER = 'AWS EC2 Production Instance'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Task: Compile the source code and package it into a build artefact'
                echo 'Tool: Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests to check each part of the code works as expected'
                echo 'Task: Run integration tests to check the components work together'
                echo 'Tools: JUnit for unit tests, Selenium for integration tests'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Task: Analyse the code to make sure it meets industry standards'
                echo 'Tool: SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Task: Scan the code and its dependencies to find security vulnerabilities'
                echo 'Tool: OWASP Dependency-Check'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo "Task: Deploy the application to the staging server: ${env.STAGING_SERVER}"
                echo 'Tool: AWS CodeDeploy'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests on staging to check the application works in a production-like environment'
                echo 'Tool: Selenium'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo "Task: Deploy the application to the production server: ${env.PRODUCTION_SERVER}"
                echo 'Tool: AWS CodeDeploy'
            }
        }
    }
}
