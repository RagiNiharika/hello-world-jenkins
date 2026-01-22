pipeline {
    agent any

    stages {

        stage('Compile') {
            steps {
                echo 'Compile stage started'
                sh 'chmod +x hello.sh'
                sh 'echo "Compilation successful"'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage started'
                sh 'echo "Running tests..."'
                sh './hello.sh'
                sh 'echo "Tests passed"'
            }
        }

        stage('Package') {
            steps {
                echo 'Package stage started'
                sh 'tar -cvf hello-app.tar hello.sh'
                sh 'ls -l hello-app.tar'
            }
        }

        stage('Delivery') {
            steps {
                echo 'Delivery stage started'
                sh 'echo "Application delivered successfully"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline SUCCESS 🎉 All 4 stages completed'
        }
        failure {
            echo 'Pipeline FAILED ❌'
        }
    }
}

