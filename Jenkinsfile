pipeline {
    agent any

    tools {
        nodejs "node"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/Adish1515/redbus-booking-system.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Application') {
            steps {
                sh 'npm run build || true'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test || true'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment stage - configure later (Docker / AWS)'
            }
        }
    }
}
