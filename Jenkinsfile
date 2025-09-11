pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Tool: Maven'
                echo 'Task: Compile and build the project'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Tool: JUnit'
                echo 'Task: Run unit and integration tests'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Tool: SonarQube'
                echo 'Task: Perform static code analysis'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Tool: Snyk'
                echo 'Task: Scan dependencies for vulnerabilities'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Tool: AWS CLI'
                echo 'Task: Deploy application to staging EC2'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Tool: Postman'
                echo 'Task: Run integration tests on staging environment'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Tool: AWS CLI'
                echo 'Task: Deploy application to production EC2'
            }
        }

                stage('Verify Pipeline') {
            steps {
                echo 'The pipeline ran successfully!'
            }
        }
    }
}
