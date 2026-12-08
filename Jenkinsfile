pipeline{
  agent any


  stages{
    stage('Build'){
      steps{
           dir('Backend/Employee Registration/Employee-Registration'){
           sh './mvnw clean package -DskipTests'
           }
      }
    }

    stage('Test'){
        steps{
            withCredentials([string(credentialsId: 'mysql-db-password', variable: 'DB_PASSWORD')]){
              dir('Backend/Employee Registration/Employee-Registration'){
                sh './mvnw test'
              }
            }
        }
     } 
    stage('Docker Build'){
      steps{
           dir('Backend/Employee Registration/Employee-Registration'){
           sh 'docker build -t backend-image:v3 .'
           }
      }
    }
  }
}
