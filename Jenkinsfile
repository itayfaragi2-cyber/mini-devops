pipeline{
    agent any

    options {
        disableConcurrentBuilds()
    }
    
    triggers {
        pollSCM('H/2 * * * *')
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
                sh 'docker build -t mini-devops:ci .'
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
                        
                        docker tag mini-devops:ci amnontt/mini-devops:$BUILD_NUMBER

                        docker push amnontt/mini-devops:$BUILD_NUMBER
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
                        kubectl --token="$K8S_TOKEN" get deployment mini-devops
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
                                kubectl --token="$K8S_TOKEN" get deployment mini-devops -o jsonpath='{.spec.template.spec.containers[?(@.name=="flask-api")].image}'
                            ''',
                            returnStdout: true
                        ).trim()

                        echo "Previous image: ${previousImage}"

                        if (!previousImage) {
                            error ("Previous image not found")
                        }

                        sh '''
                            set +x
                            kubectl --token="$K8S_TOKEN" set image deployment/mini-devops flask-api=amnontt/mini-devops:$BUILD_NUMBER
                        '''

                        try {
                            sh '''
                                set +x
                                kubectl --token="$K8S_TOKEN" rollout status deployment/mini-devops --timeout=120s
                                curl --fail --show-error --max-time 10 http://192.168.49.2:30080/health
                            '''
                        } catch (err) {
                            echo 'Deployment failed, rolling back to previous image...'

                            withEnv([
                                "PREVIOUS_IMAGE=${previousImage}"
                            ]) {
                                sh '''
                                    set +x
                                    kubectl --token="$K8S_TOKEN" set image deployment/mini-devops flask-api="$PREVIOUS_IMAGE"
                                    kubectl --token="$K8S_TOKEN" rollout status deployment/mini-devops --timeout=120s
                                    curl --fail --show-error --max-time 10 http://192.168.49.2:30080/health
                                '''
                            }

                            echo 'Rollback completed.'
                            throw err
                        }
                    }


                }
            }
        }
        stage('Smoke Test') {
                steps {
                    sh '''
                        curl --fail --show-error --max-time 10 http://192.168.49.2:30080/health
                    '''
                }
            
        }
    }
}