pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "codewithsultan/class9-debugging-cicd-with-ai"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }


    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --cache-dir=.pip_cache -r requirements.txt
                '''
            }
        }

        stage('Checks (Parallel)') {
            failFast true
            parallel {
                stage('Lint') {
                    steps {
                        sh '''
                            . venv/bin/activate
                            flake8 app.py --max-line-length=100
                        '''
                    }
                }
                stage('Test') {
                    steps {
                        sh '''
                            . venv/bin/activate
                            python -m pytest --junitxml=results.xml
                        '''
                    }
                    post {
                        always {
                            junit 'results.xml'
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} -t ${DOCKER_IMAGE}:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo 'Pipeline succeeded! Image pushed to Docker Hub.'
        }
        failure {
            echo 'Pipeline failed. Check console output from the bottom up.'
        }
    }
}
