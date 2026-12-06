
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-kind-app:v1'
        KIND_HOST = '172.31.13.144'
        SSH_KEY = '/var/lib/jenkins/.ssh/kind_deploy_key'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        KIND_API_PORT = '40115'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sowju92/jenkins-kind-deployment.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME} .
                '''
            }
        }

        stage('Transfer Image to Kind EC2') {
            steps {
                sh '''
                    docker save -o image.tar ${IMAGE_NAME}

                    scp -i ${SSH_KEY} \
                    image.tar ubuntu@${KIND_HOST}:/tmp/image.tar

                    ssh -i ${SSH_KEY} ubuntu@${KIND_HOST} \
                    "sudo docker load -i /tmp/image.tar && \
                     sudo kind load docker-image ${IMAGE_NAME} --name kind && \
                     rm -f /tmp/image.tar"

                    rm -f image.tar
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    if ! (echo > /dev/tcp/127.0.0.1/${KIND_API_PORT}) 2>/dev/null; then
                        ssh -f -N \
                        -i ${SSH_KEY} \
                        -o ExitOnForwardFailure=yes \
                        -L 127.0.0.1:${KIND_API_PORT}:127.0.0.1:${KIND_API_PORT} \
                        ubuntu@${KIND_HOST}
                    fi

                    /usr/local/bin/kubectl \
                    --kubeconfig=${KUBECONFIG} \
                    apply -f deployment.yaml

                    /usr/local/bin/kubectl \
                    --kubeconfig=${KUBECONFIG} \
                    apply -f service.yaml

                    /usr/local/bin/kubectl \
                    --kubeconfig=${KUBECONFIG} \
                    rollout restart deployment/jenkins-kind-app

                    /usr/local/bin/kubectl \
                    --kubeconfig=${KUBECONFIG} \
                    rollout status deployment/jenkins-kind-app
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully to Kind!'
        }
        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
