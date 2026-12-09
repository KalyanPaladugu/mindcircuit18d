pipeline {
    agent any

    stages {
        stage('git checkout') {
            steps {
                echo 'Cloning the git project repo'
		git branch: 'main',
 		url: 'https://github.com/KalyanPaladugu/mindcircuit18d.git'

            }
        }

 	stage('Build Artifact') {
            steps {
                echo 'Building the artifact using maven'
		sh 'mvn clean install'

            }
        }
 	stage('Deploy') {
            steps {
                echo 'Deploy the project into tomcat'
		deploy adapters: [tomcat9(alternativeDeploymentContext: '',
		credentialsId: 'tomcat', path: '',
 		url: 'http://16.179.64.1:8090/')],
 		contextPath: 'kalyan-pipeline',
 		war: '**/*.war'


            }
        }
    }
}
