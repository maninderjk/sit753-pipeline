pipeline {
  agent any
  options { timestamps() }

  environment {
    DIRECTORY_PATH = '/path/to/your/code'
    TESTING_ENVIRONMENT = 'test-environment'
    PRODUCTION_ENVIRONMENT = 'Maninder'  
  }

  stages {
    stage('Build') {
      steps {
        echo 'Fetch source code from the directory path specified by the environment variable'
        echo "Using DIRECTORY_PATH=${env.DIRECTORY_PATH}"
        echo 'Compile the code and generate any necessary artefacts'
      }
    }

    stage('Test') {
      steps {
        echo 'Unit tests'
        echo 'Integration tests'
      }
    }

    stage('Code Quality Check') {
      steps {
        echo 'Check the quality of the code'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deploy the application to a testing environment specified by the environment variable'
        echo "Testing to: ${env.TESTING_ENVIRONMENT}"
      }
    }

    stage('Approval') {
      steps {
        echo 'Simulating manual approval…'
        sleep time: 10, unit: 'SECONDS'
      }
    }

    stage('Deploy to Production') {
      steps {
        echo "Deploying the application to the production environment: ${env.PRODUCTION_ENVIRONMENT}"
      }
    }
  }

  post {
    success { echo 'Pipeline successfull.' }
    failure { echo 'Pipeline failed.' }
  }
}
