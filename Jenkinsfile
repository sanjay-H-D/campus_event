pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Environment Setup') {
            steps {
                bat '''
                    python --version
                    if not exist .venv\\Scripts\\python.exe (
                        python -m venv .venv
                    )
                    .venv\\Scripts\\python.exe --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '.venv\\Scripts\\python.exe -m pip install -r requirements.txt'
            }
        }

        stage('Python Code Validation') {
            steps {
                bat '.venv\\Scripts\\python.exe -m compileall -q backend'
            }
        }

        stage('Run Tests') {
            steps {
                bat '''
                    if not exist .pytest_cache mkdir .pytest_cache
                    .venv\\Scripts\\python.exe -m pytest -v --junitxml=.pytest_cache\\test-results.xml
                '''
            }
        }

        stage('Build image') {
            steps {
                bat 'docker build --tag campus-events:%BUILD_NUMBER% .'
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([string(credentialsId: 'campus-event-secret-key', variable: 'APP_SECRET_KEY')]) {
                    bat '''
                        @echo off
                        docker rm --force campus-event-jenkins >NUL 2>&1
                        docker volume create campus-event-jenkins-data
                        if errorlevel 1 exit /b 1
                        set "SECRET_KEY=%APP_SECRET_KEY%"
                        docker run --detach --name campus-event-jenkins --restart unless-stopped --publish 8001:8000 --env SECRET_KEY --env DATABASE_URL=sqlite:////data/campus_event_engine.db --volume campus-event-jenkins-data:/data campus-events:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                        curl.exe --fail --retry 10 --retry-delay 2 http://127.0.0.1:8001/api/health
                    '''
                }
            }
        }

        stage('Build Result') {
            steps {
                echo 'Build result: tests passed, the Docker image was built, and the app was deployed.'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: '.pytest_cache/test-results.xml'
        }
        success {
            echo 'Campus Event Ticketing Engine pipeline succeeded.'
        }
        failure {
            echo 'Campus Event Ticketing Engine pipeline failed.'
        }
    }
}
