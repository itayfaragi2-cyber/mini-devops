pipeline{
    agent any

    options {
        disableConcurrentBuilds()
    }
    
    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = "amnontt/mini-devops"
        DEPLOYMENT_NAME = "mini-devops"
        CONTAINER_NAME = "flask-api"
        HEALTH_URL = "http://192.168.49.2:30080/health"
    }
    
    stages{
        stage('Hello'){
            steps{
                echo 'Hello from Jenkins!'
            }
        }
        stage('Python Tests'){
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            
            steps{
                sh '''
                    python -m venv /tmp/jenkins-venv
                    /tmp/jenkins-venv/bin/python -m pip install -r requirements-dev.txt
                    /tmp/jenkins-venv/bin/python -m pytest -v
                '''
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t "${IMAGE_NAME}:ci" .'
            }    
        }
        
        stage('Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy-cache:/root/.cache/trivy \
                    aquasec/trivy:latest image \
                    --scanners vuln \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    "${IMAGE_NAME}:ci"

                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy-cache:/root/.cache/trivy \
                    aquasec/trivy:latest image \
                    --scanners vuln \
                    --severity CRITICAL \
                    --exit-code 1 \
                    "${IMAGE_NAME}:ci"
                '''
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USERNAME" --password-stdin
                        
                        docker tag "${IMAGE_NAME}:ci" "${IMAGE_NAME}:$BUILD_NUMBER"

                        docker push "${IMAGE_NAME}:$BUILD_NUMBER"
                    '''
                }
            }
        }
        stage('Kubernetes Auth Test') {
            steps{
                withCredentials([string(
                    credentialsId: 'kubernetes-token',
                    variable: 'K8S_TOKEN'
                )]) {
                    sh '''
                        set +x
                        kubectl --token="$K8S_TOKEN" get deployment "$DEPLOYMENT_NAME"
                    '''
                }
            }
        }
        stage('Kubernetes Deployment') {
            steps{
                withCredentials([string(
                    credentialsId: 'kubernetes-token',
                    variable: 'K8S_TOKEN'
                )]) {
                    script {
                        def previousImage = sh(
                            script: '''
                                set +x
                                kubectl --token="$K8S_TOKEN" get deployment "$DEPLOYMENT_NAME" -o jsonpath="{.spec.template.spec.containers[?(@.name==\\"$CONTAINER_NAME\\")].image}"
                            ''',
                            returnStdout: true
                        ).trim()

                        echo "Previous image: ${previousImage}"

                        if (!previousImage) {
                            error ("Previous image not found")
                        }

                        sh '''
                            set +x
                            kubectl --token="$K8S_TOKEN" set image deployment/"$DEPLOYMENT_NAME" "$CONTAINER_NAME"="${IMAGE_NAME}:${BUILD_NUMBER}"
                        '''

                        try {
                            sh '''
                                set +x
                                kubectl --token="$K8S_TOKEN" rollout status deployment/"$DEPLOYMENT_NAME" --timeout=120s
                                curl --fail --show-error --max-time 10 "$HEALTH_URL"    
                            '''
                        } catch (err) {
                            echo 'Deployment failed, rolling back to previous image...'

                            withEnv([
                                "PREVIOUS_IMAGE=${previousImage}"
                            ]) {
                                sh '''
                                    set +x
                                    kubectl --token="$K8S_TOKEN" set image deployment/"$DEPLOYMENT_NAME" "$CONTAINER_NAME"="$PREVIOUS_IMAGE"
                                    kubectl --token="$K8S_TOKEN" rollout status deployment/"$DEPLOYMENT_NAME" --timeout=120s
                                    curl --fail --show-error --max-time 10 "$HEALTH_URL"
                                '''
                            }

                            echo 'Rollback completed.'
                            throw err
                        }
                    }


                }
            }
        }
       
    }
    
    post {
        always {
            echo 'Cleaning up local Docker images'

            sh returnStatus: true, script: '''
                docker image rm "${IMAGE_NAME}:ci"
            '''
            sh returnStatus: true, script: '''
                docker image rm "${IMAGE_NAME}:${BUILD_NUMBER}"
            '''
        }
    }
}
