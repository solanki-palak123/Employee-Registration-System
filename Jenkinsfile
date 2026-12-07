pipeline{
  agent any


  stages{
    stage('Build'){
      steps{
           dir('Backend/Employee Registration/Employee-Registration'){
           echo 'Building Employee Registration Application'
           sh './mvnw clean package -DskipTests'

           }
      }
    }

    stage('Test'){
      steps{
            dir('Backend/Employee Registration/Employee-Registration'){
            sh './mvnw test'
      }     }

    }

  }
}
