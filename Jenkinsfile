pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        echo "Checking out code from SCM..."
        checkout scm
      }
    }

    stage('Build') {
      steps {
        echo "Building (simulated) ..."
        // simulate build step
        sh 'echo build step: listing workspace; ls -la || dir'
      }
    }

    stage('Test') {
      steps {
        echo "Running tests (simulated) ..."
        sh 'echo test step: success'
      }
    }
  }

  post {
    success { echo "Pipeline finished SUCCESS ✅" }
    failure { echo "Pipeline FAILED ❌" }
  }
}
