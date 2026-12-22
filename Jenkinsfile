pipeline {
  agent any
	stages {
		stage('clone stage') {
			steps {
				checkout scm
			}
		}
		stage('build stage') {
			steps {
				sh 'mvn install'
			}
		}
		stage('deployemnt stage') {
			steps {
				sh 'scp target/flipkarts.war root@ 172.31.45.216:/root/tomcat/apache-tomcat-11.0.30/webapps'
			}
		}
	}
}
