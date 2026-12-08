
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python version...'
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Python\\bin\\python.exe" --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking Python syntax...'
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Python\\bin\\python.exe" -m py_compile first.py'
            }
        }

        stage('Execute') {
            steps {
                echo 'Executing Python program...'
                bat '"C:\\Users\\ASUS\\AppData\\Local\\Python\\bin\\python.exe" first.py'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Check Console Output.'
        }
    }
}
