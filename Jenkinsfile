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
    stage('SonarQube Analysis'){
        steps{
            withSonarQubeEnv('SonarQube'){
               dir('Backend/Employee Registration/Employee-Registration'){
                  sh './mvnw sonar:sonar -Dsonar.projectKey=Employee-Registration'
               }
            }
        }
    }
    stage('OWASP Dependency Check'){
        steps{
              dir('Backend/Employee Registration/Employee-Registration'){
                   dependencyCheck odcInstallation: 'DP-Check',
                                   nvdCredentialsId: 'nvd-api-key',
                                   additionalArguments: '--scan . --format HTML --format XML'

                   dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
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
