pipeline {
  agent {
    docker { image 'maven:3.9-eclipse-temurin-17' }
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh 'mvn -v'
        sh 'mvn -DskipTests package'
      }
    }

    stage('Run (short demo)') {
      steps {
        timeout(time: 30, unit: 'SECONDS') {
          sh 'mvn spring-boot:run'
        }
      }
    }
  }
}
