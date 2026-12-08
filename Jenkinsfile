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
           withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]){
              dir('Backend/Employee Registration/Employee-Registration'){
                   dependencyCheck odcInstallation: 'DP-Check',
                           additionalArguments: "--scan . --format HTML --nvdApiKey ${NVD_API_KEY}"

                   dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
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
