pipeline{
    agent any
    tools{
        jdk 'jdk17'
        maven 'maven3'
    }
    environment{
        IMAGE_NAME='springboot-demo'
        CONTAINER_NAME='springboot-demo'
    }
    stages{
        stage('checkout'){
            steps{
                git'https://github.com/Sandeep939272/spring-boot-cicd'

            }
        }

        stage('build java application'){
            steps{
                bat'mvn clean package'
            }
        }
        stage('build docker image'){
            steps{
                bat'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }
        stage('deploy container'){
            steps{
                bat'''
                docker stop %CONTAINER_NAME% 2>NUL || ehco container not running
                docker rm %CONTAINER_NAME% 2>NUL || echo Container does not exist
                docker run -d --name %CONTAINER_NAME% -p 8081:8080 %IMAGE_NAME%:%BUILD_NUMBER%


                '''
            }
        }
    }
}