pipeline {

    agent any

    environment {
        DOCKER_HUB_USER  = "nadinemimi"

        MOVIE_IMAGE      = "${DOCKER_HUB_USER}/movie-service"
        CAST_IMAGE       = "${DOCKER_HUB_USER}/cast-service"

  
        DOCKER_CREDS     = "dockerhub-credentials"  
        KUBECONFIG_CREDS = "kubeconfig"              
    }

    stages {

        stage('Build Docker Images') {
            steps {
                script {
               
                    env.IMAGE_TAG = env.GIT_COMMIT.take(8)

                    echo "Building images with tag: ${env.IMAGE_TAG}"

                    sh "docker build -t ${MOVIE_IMAGE}:${env.IMAGE_TAG} ./movie-service"
                    sh "docker build -t ${CAST_IMAGE}:${env.IMAGE_TAG}  ./cast-service"

                    // Also tag as latest so Kubernetes can always pull the newest image
                    sh "docker tag ${MOVIE_IMAGE}:${env.IMAGE_TAG} ${MOVIE_IMAGE}:latest"
                    sh "docker tag ${CAST_IMAGE}:${env.IMAGE_TAG}  ${CAST_IMAGE}:latest"
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDS}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin"

                    sh "docker push ${MOVIE_IMAGE}:${env.IMAGE_TAG}"
                    sh "docker push ${CAST_IMAGE}:${env.IMAGE_TAG}"
                    sh "docker push ${MOVIE_IMAGE}:latest"
                    sh "docker push ${CAST_IMAGE}:latest"

                    echo "Images pushed to DockerHub successfully."
                }
            }
        }

        stage('Deploy to DEV') {
            steps {
                withCredentials([file(
                    credentialsId: "${KUBECONFIG_CREDS}",
                    variable: 'KUBECONFIG'
                )]) {
                    script {
                        echo "Deploying to namespace: dev"

                        sh "kubectl get namespace dev || kubectl create namespace dev"

                        sh """
                            helm upgrade --install exam-jenkins ./charts \
                                --namespace dev \
                                --set movieService.image.repository=${MOVIE_IMAGE} \
                                --set movieService.image.tag=${env.IMAGE_TAG} \
                                --set castService.image.repository=${CAST_IMAGE} \
                                --set castService.image.tag=${env.IMAGE_TAG} \
                                --wait \
                                --timeout 120s
                        """

                        echo "DEV deployment complete."
                    }
                }
            }
        }

        stage('Deploy to QA') {
            steps {
                withCredentials([file(
                    credentialsId: "${KUBECONFIG_CREDS}",
                    variable: 'KUBECONFIG'
                )]) {
                    script {
                        echo "Deploying to namespace: qa"

                        sh "kubectl get namespace qa || kubectl create namespace qa"

                        sh """
                            helm upgrade --install exam-jenkins ./charts \
                                --namespace qa \
                                --set movieService.image.repository=${MOVIE_IMAGE} \
                                --set movieService.image.tag=${env.IMAGE_TAG} \
                                --set castService.image.repository=${CAST_IMAGE} \
                                --set castService.image.tag=${env.IMAGE_TAG} \
                                --wait \
                                --timeout 120s
                        """

                        echo "QA deployment complete."
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                withCredentials([file(
                    credentialsId: "${KUBECONFIG_CREDS}",
                    variable: 'KUBECONFIG'
                )]) {
                    script {
                        echo "Deploying to namespace: staging"

                        sh "kubectl get namespace staging || kubectl create namespace staging"

                        sh """
                            helm upgrade --install exam-jenkins ./charts \
                                --namespace staging \
                                --set movieService.image.repository=${MOVIE_IMAGE} \
                                --set movieService.image.tag=${env.IMAGE_TAG} \
                                --set castService.image.repository=${CAST_IMAGE} \
                                --set castService.image.tag=${env.IMAGE_TAG} \
                                --wait \
                                --timeout 120s
                        """

                        echo "Staging deployment complete."
                    }
                }
            }
        }

        stage('Deploy to Production') {
            when {

                branch 'master'
            }
            steps {

                timeout(time: 30, unit: 'MINUTES') {
                    input(
                        message: 'Staging looks good. Deploy to PRODUCTION?',
                        ok: 'Deploy to PROD',
                        submitter: 'admin,'
                    )
                }

                withCredentials([file(
                    credentialsId: "${KUBECONFIG_CREDS}",
                    variable: 'KUBECONFIG'
                )]) {
                    script {
                        echo "Human approved — deploying to namespace: prod"

                        sh "kubectl get namespace prod || kubectl create namespace prod"

                        sh """
                            helm upgrade --install exam-jenkins ./charts \
                                --namespace prod \
                                --set movieService.image.repository=${MOVIE_IMAGE} \
                                --set movieService.image.tag=${env.IMAGE_TAG} \
                                --set castService.image.repository=${CAST_IMAGE} \
                                --set castService.image.tag=${env.IMAGE_TAG} \
                                --wait \
                                --timeout 180s
                        """

                        echo "PRODUCTION deployment complete. Tag deployed: ${env.IMAGE_TAG}"
                    }
                }
            }
        }
    }

    post {
        always {

            sh 'docker logout || true'
            sh 'docker system prune -f || true'
        }
        success {
            echo "✅ Pipeline succeeded. Branch: ${env.BRANCH_NAME} | Tag: ${env.IMAGE_TAG}"
        }
        failure {
            echo "❌ Pipeline FAILED on branch: ${env.BRANCH_NAME}. Check the stage logs above."
        }
        aborted {
            echo "⚠️  Pipeline was aborted. Production deployment was either rejected or timed out."
        }
    }
}