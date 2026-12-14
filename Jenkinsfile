pipeline {
  agent any

  environment {
    IMAGE_NAME = 'sample-website'
    CONTAINER_NAME = 'sample-website-web'
    REMOTE_DIR = '/home/ubuntu/sample-website'
    DOCKER_HOST_IP = '172.31.45.2'
  }

  tools {
    'SonarScanner' 'SonarScanner'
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
            scanner_home="${SONARSCANNER:-}"
            if [ -n "$scanner_home" ] && [ -x "$scanner_home/bin/sonar-scanner" ]; then
              "$scanner_home/bin/sonar-scanner"
            else
              sonar-scanner
            fi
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
