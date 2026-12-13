
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    test -f index.html
                    rm -rf build
                    mkdir -p build
                    cp index.html build/index.html
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    test -s build/index.html
                    grep -q "Automated Deployment Successful!" build/index.html
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    mkdir -p /var/jenkins_home/site
                    cp build/index.html /var/jenkins_home/site/index.html
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
