# mindcircuit18d
# PipleJob
```
pipeline {
    agent any

    stages {
        stage('Clone git repo') {
            steps {
			    echo "clone git repo"
                git branch: 'main',
				url: 'https://github.com/KalyanPaladugu/mindcircuit18d.git'
            }
        }
		 stage('Build Artifact') {
            steps {
                echo 'Build Artifact'
				sh 'mvn clean install'
            }
        }
		
		stage('Parallel deployment ') {
		parallel {
			 stage('Deploy to container') {
				steps {
					echo 'Deploy to container'
					deploy adapters: [tomcat9(alternativeDeploymentContext: '',
					credentialsId: 'tomcat',
					path: '', 
					url: 'http://98.80.71.122:8090/')],
					contextPath: 'Test1', war: '**/*.war'
				}
			}
			 stage('Deploy to SBOX') {
				steps {
					echo 'Deploy to SBOX'
					deploy adapters: [tomcat9(alternativeDeploymentContext: '',
					credentialsId: 'tomcat',
					path: '', 
					url: 'http://98.80.71.122:8090/')],
					contextPath: 'SboxApp', war: '**/*.war'
				}
			}
			 stage('Deploy to UAT') {
				steps {
					echo 'Deploy to UAT'
					deploy adapters: [tomcat9(alternativeDeploymentContext: '',
					credentialsId: 'tomcat',
					path: '', 
					url: 'http://98.80.71.122:8090/')],
					contextPath: 'UatAPP', war: '**/*.war'
				}
			}
		}
	  }
    }
}
```

# Exeception Handling 

```
pipeline {
    agent any

    stages {
        stage('Clone git repo') {
            steps {
			    echo "clone git repo"
                git branch: 'main',
				url: 'https://github.com/KalyanPaladugu/mindcircuit18d.git'
            }
        }
		 stage('Build Artifact') {
	        steps {
                 script {
		          try {
                   echo 'Build Artifact'
			    	sh 'mvn clean installl'
                   }
                 catch (Exception e) {
                        echo "Stage 1 failed: ${e.message}"
                        currentBuild.result = "Unstable"
                    }
                 }
                
            }
        }
		stage('DEPLOY') {
            steps {
                echo 'deployed artifact to tomcat'
            }
        }
		
    }
}
```

# Custom Variables

```
pipeline {
    agent any

    environment {
        GIT_URL = 'https://github.com/devopstraininghub/mindcircuit17d.git'
        GIT_BRANCH = 'main'
        MAVEN_CMD = 'mvn clean install'
        TOMCAT_URL = 'http://<TOMCAT_SERVER_IP>:8081/'
    }

    stages {

        stage('checkout') {
            steps {
                echo 'git checkout stage'
                git branch: "${GIT_BRANCH}", url: "${GIT_URL}"
            }
        }

        stage('build') {
            steps {
                echo "Build number: ${env.BUILD_NUMBER}"
                echo 'Building with maven'
                sh "${MAVEN_CMD}"
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to tomcat'
                deploy adapters: [
                    tomcat9(
                        alternativeDeploymentContext: '',
                        credentialsId: 'tomcat',
                        path: '',
                        url: "${TOMCAT_URL}"
                    )
                ],
                contextPath: 'insta',
                war: '**/*.war'
            }
        }
    }
}
```
