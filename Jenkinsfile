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
                sh 'python -m pip install --upgrade pip'
                sh 'pip install pytest'
                sh 'pytest'
            }
        }

        stage('Package') {
            steps {
                sh 'pip install wheel'
                sh 'python setup.py bdist_wheel'
            }
        }
    }
}
