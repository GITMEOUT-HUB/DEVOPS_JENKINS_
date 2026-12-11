
pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USER = 'dockermeout'
        BACKEND_IMAGE = 'dockermeout/gestion-projets-backend'
        FRONTEND_IMAGE = 'dockermeout/gestion-projets-frontend'
    }

    stages {
        stage('Checkout Git') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend/backend') {
                    sh './mvnw clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('backend/backend') {
                    sh './mvnw test'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(credentialsId: 'sonar-token',
                               variable: 'SONAR_TOKEN')
                    ]) {
                        dir('backend/backend') {
                            sh '''
                                ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                                -Dsonar.projectKey=backend \
                                -Dsonar.projectName=backend \
                                -Dsonar.host.url=$SONAR_HOST_URL \
                                -Dsonar.token=$SONAR_TOKEN
                            '''
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend/backend') {
                    sh './mvnw package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker compose -p gestion-projets build

                    docker tag gestion-projets-backend:latest $BACKEND_IMAGE:latest
                    docker tag gestion-projets-frontend:latest $FRONTEND_IMAGE:latest
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'b2380448-b2df-437b-91a4-48cec9dd86d1',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push $BACKEND_IMAGE:latest
                        docker push $FRONTEND_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

       stage('Deploy Kubernetes') {
    steps {
        sh '''
            export KUBECONFIG=/var/lib/jenkins/.kube/config

            kubectl apply -f k8s/ -n gestion-projets

            kubectl set image deployment/backend backend=$BACKEND_IMAGE:latest -n gestion-projets
            kubectl set image deployment/frontend frontend=$FRONTEND_IMAGE:latest -n gestion-projets

            kubectl rollout restart deployment/backend deployment/frontend -n gestion-projets

            kubectl rollout status deployment/backend -n gestion-projets --timeout=300s
            kubectl rollout status deployment/frontend -n gestion-projets --timeout=300s

            kubectl get pods,svc,pvc -n gestion-projets
        '''
      }
     }
    }

    post {
        success {
            echo 'Pipeline CI/CD SUCCESS'
        }
        failure {
            echo 'Pipeline CI/CD FAILED'
        }
    }
}

