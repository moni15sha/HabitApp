pipeline {
  agent any


  environment {
    JAVA_HOME    = '/usr/lib/jvm/java-17-openjdk-amd64'
    PATH         = "/usr/lib/jvm/java-17-openjdk-amd64/bin:${env.PATH}"
    AWS_REGION   = 'ap-south-1'
    ECR_REGISTRY = '219818469873.dkr.ecr.ap-south-1.amazonaws.com'
    IMAGE_NAME   = "${ECR_REGISTRY}/habitapp"
    GITOPS_REPO  = 'github.com/moni15sha/habitapp-gitops.git'
  }

  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Maven Build') {
      steps { sh 'mvn -B clean compile' }
    }

    stage('Unit Test') {
      steps { sh 'mvn -B test' }
      post {
        always { junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' }
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube') {
          sh 'mvn -B package -DskipTests sonar:sonar -Dsonar.projectKey=habitapp -Dsonar.projectName=HabitApp'
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }

    stage('Image Versioning') {
      steps {
        script {
          env.GIT_SHA   = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHA}"
        }
        echo "Image tag = ${env.IMAGE_TAG}"
      }
    }

    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .' }
    }

    stage('Push Image to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker push $IMAGE_NAME:$IMAGE_TAG
        '''
      }
    }

    stage('Update Helm Configuration') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'github-creds', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
          sh '''
            rm -rf gitops
            git clone https://$GH_USER:$GH_TOKEN@$GITOPS_REPO gitops
            cd gitops
            sed -i "s|^  tag:.*|  tag: \\"$IMAGE_TAG\\"|" helm/habitapp/values.yaml
            grep "tag:" helm/habitapp/values.yaml
          '''
        }
      }
    }

    stage('Commit Deployment Change') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'github-creds', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
          sh '''
            cd gitops
            git config user.email "jenkins@ci.local"
            git config user.name  "Jenkins CI"
            git add helm/habitapp/values.yaml
            git commit -m "ci: deploy habitapp $IMAGE_TAG" || echo "Nothing to commit"
            git push https://$GH_USER:$GH_TOKEN@$GITOPS_REPO HEAD:main
          '''
        }
      }
    }
  }

  post {
    success { echo "SUCCESS: $IMAGE_NAME:$IMAGE_TAG pushed; Argo CD will deploy it." }
    always {
      sh 'docker image prune -f || true'
      cleanWs()
    }
  }
}
