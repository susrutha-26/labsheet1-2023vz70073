pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat 'python -m pip install --upgrade pip'
                bat 'pip install pytest'
                bat 'pytest'
            }
        }

        stage('Package') {
            steps {
                bat 'pip install wheel'
                bat 'python setup.py bdist_wheel'
            }
        }
    }
}

