pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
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

        stage('Run Tests') {
            steps {
                bat '''
                    docker build --target test --tag campus-events-test:%BUILD_NUMBER% .
                    if errorlevel 1 exit /b 1
                    if not exist .pytest_cache mkdir .pytest_cache
                    docker create --name campus-event-test-results-%BUILD_NUMBER% campus-events-test:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1
                    docker cp campus-event-test-results-%BUILD_NUMBER%:/tmp/test-results.xml .pytest_cache\\test-results.xml
                    set "REPORT_RESULT=%ERRORLEVEL%"
                    docker rm campus-event-test-results-%BUILD_NUMBER% >NUL
                    if not "%REPORT_RESULT%"=="0" exit /b %REPORT_RESULT%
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
                        curl.exe --silent --show-error --fail --retry 10 --retry-delay 2 --retry-all-errors http://127.0.0.1:8001/api/health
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
