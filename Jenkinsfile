
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting application source code'
                checkout scm
            }
        }

        stage('Validate Files') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js
                    echo "Application files validated"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    cp index.html style.css script.js \
                    /var/www/task-manager/

                    echo "Deployment completed successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Task Manager deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
