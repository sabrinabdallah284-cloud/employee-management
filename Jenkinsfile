
pipeline {
    agent any

    triggers {
        githubPush()
    }

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        BACKEND_IMAGE = 'emp_backend'
        FRONTEND_IMAGE = 'emp_frontend'

        BACKEND = 'emp_backend'
        FRONTEND = 'emp_frontend'

        GIT_REPO = 'https://github.com/sabrinabdallah284-cloud/employee-management.git'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Recuperation du code source depuis GitHub'

                git branch: 'main',
                    credentialsId: 'github-cred',
                    url: "${GIT_REPO}"
            }
        }

        stage('Verification Java et Maven') {
            steps {
                bat '''
                    echo JAVA_HOME=%JAVA_HOME%
                    java -version
                    mvn -version
                '''
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    bat 'mvn -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests integration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    bat 'mvn -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    bat 'mvn -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Images') {
            parallel {
                stage('Build Backend') {
                    steps {
                        bat 'docker build -t %BACKEND_IMAGE%:latest %BACKEND%'
                    }
                }

                stage('Build Frontend') {
                    steps {
                        bat 'docker build -t %FRONTEND_IMAGE%:latest %FRONTEND%'
                    }
                }
            }
        }

        stage('Push Docker Image Backend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat '''
                        @echo off
                        powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$ErrorActionPreference = 'Stop'; $env:DOCKERHUB_PASS | docker login -u $env:DOCKERHUB_USER --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker tag emp_backend:latest ($env:DOCKERHUB_USER + '/emp_backend:latest'); if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker push ($env:DOCKERHUB_USER + '/emp_backend:latest'); if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker logout"
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Push Docker Image Frontend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat '''
                        @echo off
                        powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$ErrorActionPreference = 'Stop'; $env:DOCKERHUB_PASS | docker login -u $env:DOCKERHUB_USER --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker tag emp_frontend:latest ($env:DOCKERHUB_USER + '/emp_frontend:latest'); if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker push ($env:DOCKERHUB_USER + '/emp_frontend:latest'); if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; docker logout"
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploiement avec Docker Compose') {
            steps {
                bat 'docker compose up -d'
            }
        }
    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }

        success {
            echo 'Pipeline termine : tests valides, images construites et publiees.'
        }

        failure {
            echo 'Pipeline en echec : consulter les stages et les rapports de tests.'
        }
    }
}
