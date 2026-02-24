pipeline {
    agent any

    stages {

        stage('Clone from GitHub') {
            steps {
                git 'https://github.com/your-username/your-repo-name.git'
            }
        }

        stage('Run Python Program') {
            steps {
                sh 'python3 hello.py'
            }
        }

    }
}
