pipeline {
    agent any
    tools {
        maven 'M2_HOME' 
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/GITMEOUT-HUB/DEVOPS_JENKINS_.git'
            }
        }
        stage('Compile') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }
    }
}
