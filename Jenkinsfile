pipeline {
  agent any

  environment {
    IMAGE_NAME = 'sample-website'
    CONTAINER_NAME = 'sample-website-web'
    REMOTE_DIR = '/home/ubuntu/sample-website'
    DOCKER_HOST_IP = '172.31.45.2'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('SonarQube-Server') {
          sh '''
            SCANNER_BIN=""
            if command -v sonar-scanner >/dev/null 2>&1; then
              SCANNER_BIN="sonar-scanner"
            elif [ -x /opt/sonar-scanner/bin/sonar-scanner ]; then
              SCANNER_BIN="/opt/sonar-scanner/bin/sonar-scanner"
            else
              echo "sonar-scanner CLI not installed on Jenkins agent"
              exit 1
            fi

            "$SCANNER_BIN" \
              -Dsonar.scanner.skipNodeProvisioning=true \
              -Dsonar.javascript.exclusions="**/*"
          '''
        }
      }
    }

    stage('Deploy to Docker-Server') {
      steps {
        sshagent(['docker-server-ssh']) {
          sh '''
            ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_HOST_IP} "mkdir -p ${REMOTE_DIR}"
            scp -o StrictHostKeyChecking=no index.html Dockerfile ubuntu@${DOCKER_HOST_IP}:${REMOTE_DIR}/
            ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_HOST_IP} "
              cd ${REMOTE_DIR} &&
              docker build -t ${IMAGE_NAME}:latest . &&
              docker rm -f ${CONTAINER_NAME} 2>/dev/null || true &&
              docker run -d --name ${CONTAINER_NAME} -p 80:80 --restart unless-stopped ${IMAGE_NAME}:latest &&
              docker ps --filter name=${CONTAINER_NAME}
            "
          '''
        }
      }
    }
  }
}
