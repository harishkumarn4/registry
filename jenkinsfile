pipeline {
    agent any 

    environment {
        REGISTRY = "loaclhost:5000"
        IMAGE_NAME = "anil-demo-app"
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
}
  stages {
stages('1. Checkout Code') {
steps {
checkout scm
}
}
stage('2. Application Build & Test') {
steps {
bat 'python -m py_complie app.py'
}
}
stage('3.Build 7 Tag Docker Image'){
steps {
bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY]/${IMAGE_NAME}:latest ."
}
}
stage('4. Push Imahe to Registry ') {
steps {
bat "docker push ${REGISTRY}/${IMAGE_NAME}:$BUILD_NUMBER}"
bat "docker push ${REGISTRY}/${IMAGE_NAME};latest"
}
}
}
