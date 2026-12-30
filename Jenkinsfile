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
				 sh 'mvn clean install'
			 }
		 }
		 stage('deploy stage') {
			 steps {
				 sh 'scp target/flipkarts.war root@172.31.46.215:/root/test/apache-tomcat-11.0.30/webapps'
			 }
		 }
	 }
}
