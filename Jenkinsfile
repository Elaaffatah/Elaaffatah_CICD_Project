pipeline {

agent any


environment {

DOCKER_IMAGE="elaaffatah/elaaffatah_cicd_project"

}


stages {


stage('Checkout') {

steps {

git 'https://github.com/elaaffatah/Elaaffatah_CICD_Project.git'

}

}



stage('Build Docker Image') {

steps {

sh 'docker build -t $DOCKER_IMAGE .'

}

}



stage('Login Docker Hub') {

steps {

sh 'docker login -u YOUR_DOCKER_USERNAME -p YOUR_PASSWORD'

}

}



stage('Push Image') {

steps {

sh 'docker push $DOCKER_IMAGE'

}

}



stage('Deploy') {

steps {

echo "Deployment Successful"

}

}


}



post {

success {

echo "PIPELINE SUCCESS"

}


failure {

echo "PIPELINE FAILED"

}

}

}