pipeline {
    agent any
    tools {
        maven 'M2_HOME' // Assuming this is configured in Global Tools
    }
    stages {
        stage('Checkout') {
    steps {
        git branch: 'main', 
            credentialsId: 'github-token', 
            url: 'https://github.com/GITMEOUT-HUB/DEVOPS_JENKINS_.git'
    }
}       stage('Compile') {
            steps {
                dir('backend') { // Very important based on their repo structure
                    sh 'mvn compile'
                }
            }
        }
    }
}
