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
        timestamps()                      // Timestamp every log line
        timeout(time: 15, unit: 'MINUTES') // Fail build if it takes > 15 min
        disableConcurrentBuilds()          // Only one build at a time
    }

    stages {

        // ── 1. Checkout ─────────────────────────────────
        stage('Checkout') {
            steps {
                checkout scm
                echo "Checked out branch: ${env.GIT_BRANCH}"
            }
        }

        // ── 2. Install & Lint Frontend ──────────────────
        stage('Frontend Install & Lint') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build'   // Validate that build succeeds
                }
            }
        }

        // ── 3. Install Backend Deps ─────────────────────
        stage('Backend Install') {
            steps {
                dir('backend') {
                    sh 'npm ci --omit=dev'
                }
            }
        }

        // ── 4. Build Docker Images ──────────────────────
        stage('Build Docker Images') {
            parallel {
                stage('Build Frontend Image') {
                    steps {
                        dir('frontend') {
                            script {
                                docker.build(
                                    "${FRONTEND_IMAGE}:${IMAGE_TAG}",
                                    "--build-arg VITE_BACKEND_URL=${BACKEND_URL} ."
                                )
                                // Also tag as latest
                                sh "docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:latest"
                            }
                        }
                    }
                }
                stage('Build Backend Image') {
                    steps {
                        dir('backend') {
                            script {
                                docker.build(
                                    "${BACKEND_IMAGE}:${IMAGE_TAG}",
                                    "."
                                )
                                sh "docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:latest"
                            }
                        }
                    }
                }
            }
        }

        // ── 5. Stop Old Containers ──────────────────────
        stage('Teardown Previous') {
            steps {
                sh "docker compose -p ${COMPOSE_PROJECT} down --remove-orphans || true"
            }
        }

        // ── 6. Deploy with Docker Compose ───────────────
        stage('Deploy') {
            steps {
                sh "docker compose -p ${COMPOSE_PROJECT} up -d"
                echo 'Containers starting …'
            }
        }

        // ── 7. Smoke Test ───────────────────────────────
        stage('Smoke Test') {
            steps {
                // Wait for backend health endpoint
                retry(5) {
                    sleep(time: 5, unit: 'SECONDS')
                    sh 'curl -sf http://localhost:5000/api/health'
                }
                // Verify frontend responds
                retry(3) {
                    sleep(time: 3, unit: 'SECONDS')
                    sh 'curl -sf http://localhost:8080'
                }
                echo 'Smoke tests passed ✅'
            }
        }
    }

    post {
        success {
            echo '''
            ╔═══════════════════════════════════════════╗
            ║  ✅ BUILD #${BUILD_NUMBER} SUCCEEDED      ║
            ║  Frontend → http://localhost:8080          ║
            ║  Backend  → http://localhost:5000/api      ║
            ╚═══════════════════════════════════════════╝
            '''
        }
        failure {
            echo '❌ Pipeline failed — check console output above.'
            // Dump container logs for debugging
            sh "docker compose -p ${COMPOSE_PROJECT} logs --tail=50 || true"
        }
        cleanup {
            // Prune dangling images to save disk
            sh 'docker image prune -f || true'
            cleanWs()   // Clean Jenkins workspace
        }
    }
}