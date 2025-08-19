pipeline {
    agent any

    stages {
        stage('Install HTTPD') {
            steps {
                sh '''
                    sudo yum update -y
                    sudo yum install httpd -y
                '''
            }
        }

        stage('Start HTTPD Service') {
            steps {
                sh '''
                    sudo systemctl start httpd
                    sudo systemctl enable httpd
                '''
            }
        }

        stage('Create index.html') {
            steps {
                sh '''
                    echo "<h1>Welcome to Jenkins HTTPD Server</h1>" | sudo tee /var/www/html/index.html
                '''
            }
        }
    }
}
