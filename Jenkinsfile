pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Running Python file'
                bat 'python main.py'
            }
        }

        stage('Student Info') {
            steps {
                echo 'Name: vishal-kumar'
                echo 'Roll No: 23k-2013'
            }
        }
    }
}
