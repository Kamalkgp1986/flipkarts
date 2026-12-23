pipleline {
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
				  steps {
					  sh 'scp target/flipkarts.war root@172.31.36.19/root/tomcat/apache-tomcat-11.0.30/webapp
				  }
			  }
	}
}
			  
		
			  
