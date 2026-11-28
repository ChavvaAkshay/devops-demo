pipeline {
  agent any
  environment {
    IMAGE = 'akshaychavva/devops-demo'
  }
  stages {
    stage('Build jar') {
      steps {
        sh 'chmod +x mvnw'
        sh './mvnw -q clean package'
      }
    }
    stage('Build image') {
      steps {
        sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
      }
    }
    stage('Push image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
        }
      }
    }
    stage('Deploy') {
      steps {
        sh 'kubectl apply -f k8s/'
        sh 'kubectl set image deployment/devops-demo devops-demo=$IMAGE:$BUILD_NUMBER'
        sh 'kubectl rollout status deployment/devops-demo --timeout=120s'
      }
    }
  }
  post {
    always {
      sh 'docker logout || true'
    }
  }
}
