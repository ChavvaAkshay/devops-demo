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
        sh '/snap/bin/helm upgrade --install devops-demo devops-chart --set fullnameOverride=devops-demo --set image.tag=$BUILD_NUMBER --wait --timeout 120s'
      }
    }
  }
  post {
    always {
      sh 'docker logout || true'
    }
  }
}
