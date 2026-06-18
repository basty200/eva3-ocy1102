pipeline {
    agent any

    environment {
        IMAGE_NAME     = "secure-dev-app"
        CONTAINER_NAME = "secure-dev-app"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                bat 'if not exist reports mkdir reports'
            }
        }

        stage('Build') {
            steps {
                bat "docker build -t %IMAGE_NAME%:latest ."
            }
        }

        stage('SAST - Bandit') {
            steps {
                bat """
                docker run --rm ^
                  -v "%WORKSPACE%":/src -w /src ^
                  python:3.12-slim ^
                  sh -c "pip install -q bandit && bandit -r app -f html -o reports/bandit-report.html -q; bandit -r app"
                """
            }
        }

        stage('Dependencias - pip-audit') {
            steps {
                bat """
                docker run --rm ^
                  -v "%WORKSPACE%":/src -w /src ^
                  python:3.12-slim ^
                  sh -c "pip install -q pip-audit && pip-audit -r app/requirements.txt"
                """
            }
        }

        stage('Pruebas - pytest') {
            steps {
                bat """
                docker run --rm ^
                  -v "%WORKSPACE%":/src -w /src ^
                  python:3.12-slim ^
                  sh -c "pip install -q -r app/requirements.txt && pytest tests -v"
                """
            }
        }

        stage('Deploy') {
            steps {
                bat "docker rm -f %CONTAINER_NAME% 2>nul || exit 0"
                bat "docker run -d --name %CONTAINER_NAME% -p 5000:5000 %IMAGE_NAME%:latest"
                bat "ping -n 8 127.0.0.1 > nul"
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                bat """
                docker run --rm ^
                  -v "%WORKSPACE%\\reports":/zap/wrk/:rw ^
                  ghcr.io/zaproxy/zaproxy:stable ^
                  zap-baseline.py -t http://host.docker.internal:5000 -r zap-report.html -I
                """
            }
        }

        stage('Archivar Reportes') {
            steps {
                archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
            }
        }
    }

    post {
        always {
            bat "docker rm -f %CONTAINER_NAME% 2>nul || exit 0"
            echo 'Pipeline finalizado. Revisa los artefactos para ver los reportes.'
        }
        success {
            echo 'Todas las etapas completadas exitosamente.'
        }
        failure {
            echo 'Una etapa fallo. Revisa el Console Output.'
        }
    }
}
