pipeline {
	agent any
	 stages {
		 stage('clone') {
			 steps {
				 checkout scm
			 }
		 }
		 stage('build') {
			 steps {
				 sh 'mvn install'
			 }
		 }
		 stage('deploy') {
			 stpes {
				 sh 'scp target/flipkarts.war root@172.31.41.73:/root/test/apache-tomcat-11.0.30/webapps'
			 }
		 }
	 }
}
