pipeline {
	agent any
	stages {
		stage("Fetch Code") {
			steps {
				git branch: 'main', url: 'https://github.com/cdacgit123/project2.git'
			}
		}
		stage("Build Docker Image") {
                        steps {
				sh 'docker build -t cdacgit123/project2:${BUILD_NUMBER} .'
                        }
                }
		stage("Login to docker hub") {
                        steps {
				 script {
					withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
					sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin"
                    }
                } 
                        }
                }
		 stage("Push image to docker hub") {
                        steps {
				sh 'docker push cdacgit123/project2:${BUILD_NUMBER}'
                        }
                }
		 stage("Update image to minikube") {
                        steps {
                                sh 'kubectl set image deployment proj2 project2=cdacgit123/project2:${BUILD_NUMBER}'
                        }
                }

	}
}
