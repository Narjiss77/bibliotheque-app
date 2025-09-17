pipeline {
    agent any
    tools {
        maven 'M3'
        jdk 'JDK11'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Narjiss77/bibliotheque-app.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/**/*.xml'
                }
            }
        }
        stage('SonarQube Analysis') {  // <-- Étape ajoutée
            steps {
                withSonarQubeEnv('SonarQube') {  // 'SonarQube' = nom de votre configuration SonarQube dans Jenkins
                    sh 'mvn sonar:sonar -Dsonar.login=sqa_814f9de956e0db9d4dc391f8e6b29b63e64ea954'
                }
            }
        }
    }
}
