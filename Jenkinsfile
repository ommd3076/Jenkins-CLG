pipeline {
    agent any

    stages {
        stage('checkout') {
            steps {
                checkout scm
            }
        }
        stage('build') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'mkdir -p build && javac -d build Main.java test.java'
                    } else {
                        bat '(if not exist build mkdir build) && javac -d build Main.java test.java'
                    }
                }
            }
        }
        stage('run') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'java -cp build Main && java -cp build test'
                    } else {
                        bat 'java -cp build Main && java -cp build test'
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                if (isUnix()) {
                    sh 'rm -rf build'
                } else {
                    bat 'if exist build rmdir /s /q build'
                }
            }
        }
        success { echo 'pipeline completed successfully' }
        failure { echo 'pipeline failed' }
    }
}
