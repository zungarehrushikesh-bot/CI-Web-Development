
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting website code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building website'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website'
                sh 'test -f index.html'
                sh "grep -q 'Welcome to My Website' index.html"
            }
        }

        stage('Success') {
            steps {
                echo 'Website build and testing successful!'
            }
        }
    }
}
