
pipeline {
    agent {
        label 'linux'
    }

    environment {
        DOCKER_IMAGE = 'orionpax217/pokedex'
        MASTER_IP    = '172.31.41.211'
    }

    stages {

        stage('Git Checkout') {
            steps {
                deleteDir()
                git branch: 'master',
                    url: 'https://github.com/OmDeshmukhgit/Pokedex.git'
                echo 'Git checkout successful!'
            }
        }

        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test -- --run'
                sh 'npm run lint'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:jenkins-$BUILD_NUMBER" .
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        "$DOCKER_IMAGE:jenkins-$BUILD_NUMBER"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_PASS" | docker login \
                            -u "$DOCKERHUB_USER" --password-stdin

                        docker push "$DOCKER_IMAGE:jenkins-$BUILD_NUMBER"
                    '''
                }
            }
        }

        stage('Prepare Manifests') {
            steps {
                sh '''
                    IMAGE_TAG="jenkins-$BUILD_NUMBER"

                    sed \
                        -e 's|${DOCKER_IMAGE}|'"$DOCKER_IMAGE"'|g' \
                        -e 's|${IMAGE_TAG}|'"$IMAGE_TAG"'|g' \
                        k8s/deployment.yaml > deployment-rendered.yaml

                    cp k8s/service.yaml service-rendered.yaml
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'maindev-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        scp -i "$SSH_KEY" \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            deployment-rendered.yaml \
                            service-rendered.yaml \
                            "$SSH_USER@$MASTER_IP:/tmp/"

                        ssh -i "$SSH_KEY" \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            "$SSH_USER@$MASTER_IP" '
                                kubectl apply -f /tmp/deployment-rendered.yaml &&
                                kubectl apply -f /tmp/service-rendered.yaml &&
                                kubectl rollout status deployment/pokedex-deployment \
                                    -n dev --timeout=180s
                            '
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
            echo "Deployed image: ${DOCKER_IMAGE}:jenkins-${BUILD_NUMBER}"
        }

        failure {
            echo 'Pipeline failed! Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
