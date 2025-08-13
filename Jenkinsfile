pipeline {
    agent any

    environment {
        // Define variables
        AWS_REGION      = 'us-east-1' // e.g., us-east-1
        ECR_REPO_NAME   = 'flask-app' // e.g., flask-app
        AWS_ACCOUNT_ID  = '992382545251'
        EC2_SSH_ADDRESS = 'ubuntu@ec2-54-86-86-153.compute-1.amazonaws.com' // <-- Use 'ubuntu' user here

        // Jenkins-specific variables
        ECR_REGISTRY    = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_TAG       = "latest"
        AWS_CREDENTIALS = 'jenkins-aws-credentials' // The ID of your AWS credentials in Jenkins
        EC2_SSH_KEY     = 'ec2-ssh-key' // The ID of your EC2 SSH key credential in Jenkins
    }

    stages {
        stage('Checkout from Github') { // Step 7a
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') { // Step 7b
            steps {
                script {
                    docker.build("${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}", ".")
                }
            }
        }

        stage('Push Image to ECR') { // Step 7c
            steps {
                script {
                    // Use the Amazon ECR plugin to handle login
                    withAWS(region: env.AWS_REGION, credentials: env.AWS_CREDENTIALS) {
                        docker.image("${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}").push()
                    }
                }
            }
        }

        stage('Deploy to EC2') { // Step 8
            steps {
                sshagent(credentials: [env.EC2_SSH_KEY]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${env.EC2_SSH_ADDRESS} '''
                            # Login to ECR on the EC2 instance using AWS CLI
                            aws ecr get-login-password --region ${env.AWS_REGION} | docker login --username AWS --password-stdin ${env.ECR_REGISTRY}

                            # Pull the new image from ECR
                            docker pull ${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}

                            # Stop and remove the old container if it exists
                            docker stop ${ECR_REPO_NAME} || true
                            docker rm ${ECR_REPO_NAME} || true

                            # Run the new container from the pulled image
                            docker run -d --name ${ECR_REPO_NAME} -p 5000:5000 ${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}
                        '''
                    """
                }
            }
        }
    }
}
