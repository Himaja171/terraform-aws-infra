pipeline {
    agent any

    environment {
        AWS_REGION      = 'ap-south-1'
        TF_VERSION      = '1.5.7'
        TF_WORKING_DIR  = 'terraform'
        ENVIRONMENT     = 'production'
    }

    parameters {
        choice(
            name: 'ACTION',
            choices: ['plan', 'apply', 'destroy'],
            description: 'Terraform action to perform'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/himajadudikatla/terraform-aws-infra.git'
                echo "✅ Code checked out"
            }
        }

        stage('Terraform Init') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        cd ${TF_WORKING_DIR}
                        terraform init \
                          -backend-config="region=${AWS_REGION}"
                    """
                }
                echo "✅ Terraform initialized"
            }
        }

        stage('Terraform Validate') {
            steps {
                sh """
                    cd ${TF_WORKING_DIR}
                    terraform validate
                    terraform fmt -check -recursive
                """
                echo "✅ Terraform configuration is valid"
            }
        }

        stage('Terraform Plan') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        cd ${TF_WORKING_DIR}
                        terraform plan \
                          -var="environment=${ENVIRONMENT}" \
                          -out=tfplan \
                          -detailed-exitcode
                    """
                }
                echo "✅ Terraform plan generated"
            }
        }

        stage('Approval') {
            when {
                expression { params.ACTION == 'apply' || params.ACTION == 'destroy' }
            }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Approve ${params.ACTION} for ${ENVIRONMENT}?",
                          ok: 'Approve'
                }
            }
        }

        stage('Terraform Apply') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        cd ${TF_WORKING_DIR}
                        terraform apply -auto-approve tfplan
                    """
                }
                echo "✅ Infrastructure provisioned successfully"
            }
        }

        stage('Terraform Destroy') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        cd ${TF_WORKING_DIR}
                        terraform destroy \
                          -var="environment=${ENVIRONMENT}" \
                          -auto-approve
                    """
                }
                echo "✅ Infrastructure destroyed"
            }
        }

    }

    post {
        success {
            echo "🎉 Terraform ${params.ACTION} completed successfully"
        }
        failure {
            echo "❌ Terraform ${params.ACTION} failed — Check logs"
            emailext(
                subject: "FAILED: Terraform ${params.ACTION} - ${ENVIRONMENT}",
                body: "Pipeline failed. Check Jenkins: ${BUILD_URL}",
                to: 'devops-team@vmsigma.com'
            )
        }
        always {
            cleanWs()
        }
    }
}
