pipeline {
    agent any
    stages {
        stage('Build Docker') { steps { sh 'docker build -t php-app .' } }
        stage('Deploy') { steps { sh 'echo Deploy to Elastic Beanstalk placeholder' } }
    }
}