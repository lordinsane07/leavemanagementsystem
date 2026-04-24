pipeline {
    agent any

    environment {
        COMPOSE_PROJECT  = 'leave-manager'
        FRONTEND_IMAGE   = 'leave-manager-frontend'
        BACKEND_IMAGE    = 'leave-manager-backend'
        IMAGE_TAG        = "${env.BUILD_NUMBER}"
        BACKEND_URL      = 'https://leave-manager-74g2.onrender.com/api'
    }

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {

        // ── 1. Checkout ─────────────────────────────────
        stage('Checkout') {
            steps {
                checkout scm
                echo "Checked out branch: ${env.GIT_BRANCH}"
            }
        }

        // ── 2. Build Frontend Docker Image ──────────────
        stage('Build Frontend Image') {
            steps {
                dir('frontend') {
                    sh """
                        docker build \
                            --build-arg VITE_BACKEND_URL=${BACKEND_URL} \
                            -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                            -t ${FRONTEND_IMAGE}:latest \
                            .
                    """
                }
            }
        }

        // ── 3. Build Backend Docker Image ───────────────
        stage('Build Backend Image') {
            steps {
                dir('backend') {
                    sh """
                        docker build \
                            -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                            -t ${BACKEND_IMAGE}:latest \
                            .
                    """
                }
            }
        }

        // ── 4. Stop Old Containers ──────────────────────
        stage('Teardown Previous') {
            steps {
                sh "docker rm -f ${FRONTEND_IMAGE} || true"
                sh "docker rm -f ${BACKEND_IMAGE} || true"
            }
        }

        // ── 5. Run Containers ───────────────────────────
        stage('Deploy') {
            steps {
                sh "docker run -d --name ${BACKEND_IMAGE} -p 5000:5000 ${BACKEND_IMAGE}:${IMAGE_TAG}"
                sh "docker run -d --name ${FRONTEND_IMAGE} -p 8080:80 ${FRONTEND_IMAGE}:${IMAGE_TAG}"
                echo 'Containers started successfully!'
            }
        }

        // ── 6. Smoke Test ───────────────────────────────
        stage('Smoke Test') {
            steps {
                sh 'sleep 5'
                sh 'echo "Containers are running:"'
                sh 'docker ps --filter "name=leave-manager" --format "table {{.Names}}\\t{{.Status}}\\t{{.Ports}}"'
            }
        }
    }

    post {
        success {
            echo '==========================================='
            echo '  ✅ BUILD SUCCEEDED'
            echo '  Frontend → http://localhost:8080'
            echo '  Backend  → http://localhost:5000/api'
            echo '==========================================='
        }
        failure {
            echo '❌ Pipeline failed — check console output above.'
        }
    }
}