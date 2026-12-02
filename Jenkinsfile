

pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building the project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the project...'
            }
        }
    }

    post {

        success {
            emailext(
                subject: "BUILD SUCCESS: ${env.JOB_NAME}",
                body: """
                Hello Team,

                The project build was successful!

                Project: ${env.JOB_NAME}
                Build Number: ${env.BUILD_NUMBER}
                Status: SUCCESS

                Regards,
                Jenkins Automation Server
                """,
                to: 'zuhasam113@gmail.com'
            )
        }

        failure {
            emailext(
                subject: "BUILD FAILED: ${env.JOB_NAME}",
                body: """
                Hello Team,

                The project build has failed.

                Project: ${env.JOB_NAME}
                Build Number: ${env.BUILD_NUMBER}
                Status: FAILURE

                Please check the Jenkins console output.

                Regards,
                Jenkins Automation Server
                """,
                to: 'zuhasam113@gmail.com'
            )
        }
    }
}
