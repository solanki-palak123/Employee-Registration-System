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
           sh 'docker build -t backend-image:v8 .'
           }
           dir('Frontend/fullstack-front'){
            sh 'docker build -t frontend-image:v8 .'
           }
      }
    }
    stage('Publish'){
      steps{
            withCredentials([usernamePassword(
                credentialsId: 'ghcr-credentials',
                usernameVariable: 'GITHUB_USER',
                passwordVariable: 'GITHUB_TOKEN'
            )]){
               sh '''
                    echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_USER" --password-stdin
                    docker tag backend-image:v8 ghcr.io/solanki-palak123/employee-registration-backend:latest
                    docker push ghcr.io/solanki-palak123/employee-registration-backend:latest
                  
                    echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_USER" --password-stdin
                    docker tag frontend-image:v8 ghcr.io/solanki-palak123/employee-registration-frontend:latest
                    docker push ghcr.io/solanki-palak123/employee-registration-frontend:latest
                    
                    docker logout ghcr.io

                  '''
              }    
          }
    }
    stage('Deploy to Kubernetes'){
      steps{
           withKubeConfig(credentialsId: 'kubeconfig-cred'){
              sh '''
                 kubectl apply -f mysql-deployment.yaml -f mysql-service.yaml
                 kubectl apply -f backend-deployment.yaml -f backend-service.yaml
                 kubectl apply -f frontend-deployment.yaml -f frontend-service.yaml
                 kubectl apply -f employee-ingress.yaml
                 kubectl rollout restart deployment/backend-deployment
                 kubectl rollout restart deployment/frontend-deployment
                 kubectl get pods
                 '''
            }
     }
   }
 }
}
