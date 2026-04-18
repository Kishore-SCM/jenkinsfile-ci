pipeline {
  agent any

  environment {
    AWS_REGION      = "ap-south-1"
    ECR_REGISTRY    = "<ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com"
    ECR_REPO        = "jmstechops/backend"
    IMAGE_TAG       = "${BUILD_NUMBER}-${GIT_COMMIT.take(7)}"
    // IMAGE_TAG example: 42-a3f2b1c — build number + short commit hash
  }

  stages {

    stage("Checkout") {
      steps {
        checkout scm
        echo "Branch: ${GIT_BRANCH}, Commit: ${GIT_COMMIT.take(7)}"
      }
    }

    stage("Maven Build") {
      steps {
        sh "mvn clean package -DskipTests=false -B"
        // -B: batch mode (no interactive output, clean logs)
        // -DskipTests=false: ensure tests always run
      }
      post {
        always {
          // Archive test results for visibility
          junit "target/surefire-reports/*.xml"
        }
      }
    }

    stage("Docker Build") {
      steps {
        script {
          sh "docker build -t ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG} ."
          sh "docker build -t ${ECR_REGISTRY}/${ECR_REPO}:latest ."
          // Always tag latest for convenience, but always deploy by specific tag
        }
      }
    }

    stage("Push to ECR") {
      steps {
        withAWS(credentials: "aws_credentials", region: "${AWS_REGION}") {
          script {
            sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}"
            sh "docker push ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}"
            sh "docker push ${ECR_REGISTRY}/${ECR_REPO}:latest"
            echo "Image pushed: ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}"
          }
        }
      }
    }

    stage("Cleanup") {
      steps {
        sh "docker rmi ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG} || true"
        sh "docker rmi ${ECR_REGISTRY}/${ECR_REPO}:latest || true"
        // Clean up local images to free disk space on Bastion Host
      }
    }
  }

  post {
    success {
      echo "SUCCESS: Image ${IMAGE_TAG} pushed to ECR"
    }
    failure {
      echo "FAILURE: Build failed at stage ${STAGE_NAME}"
    }
  }
}
