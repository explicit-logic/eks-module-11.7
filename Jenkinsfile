#!/usr/bin/env groovy

pipeline {
    agent any
    tools {
        maven 'maven-3.9'
    }
    parameters {
        string(name: 'DOCKER_SERVER', defaultValue: '629604312222.dkr.ecr.eu-central-1.amazonaws.com')
        string(name: 'DOCKER_REPO', defaultValue: 'java-maven-app')
        string(name: 'GITHUB_REPO', defaultValue: 'explicit-logic/eks-module-11.7')
    }
    environment {
        DOCKER_REPO_SERVER = "${params.DOCKER_SERVER}/${params.DOCKER_REPO}"
    }
    stages {
        stage('increment version') {
            steps {
                script {
                    echo 'incrementing app version...'
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.VERSION = "$version-$BUILD_NUMBER"
                }
            }
        }
        stage('build app') {
            steps {
                script {
                    echo 'building the application...'
                    sh 'mvn clean package'
                }
            }
        }
        stage('build image') {
            steps {
                script {
                    echo "building the docker image..."
                    withCredentials([usernamePassword(credentialsId: 'ecr', passwordVariable: 'PASSWORD', usernameVariable: 'USERNAME')]) {
                        sh "docker build -t ${DOCKER_REPO_SERVER}:${VERSION} ."
                        sh 'echo $PASSWORD | docker login -u $USERNAME --password-stdin ${DOCKER_REPO_SERVER}'
                        sh "docker push ${DOCKER_REPO_SERVER}:${VERSION}"
                    }
                }
            }
        }
        stage('deploy') {
            environment {
                AWS_ACCESS_KEY_ID = credentials('AWS_ACCESS_KEY_ID')
                AWS_SECRET_ACCESS_KEY = credentials('AWS_SECRET_ACCESS_KEY')
                APP_NAME = "${params.DOCKER_REPO}"
                APP_IMAGE = "${DOCKER_REPO_SERVER}:${VERSION}"
            }
            steps {
                script {
                   echo 'deploying docker image...'
                   sh 'envsubst < kubernetes/deployment.yaml | kubectl apply -f -'
                   sh 'envsubst < kubernetes/service.yaml | kubectl apply -f -'
                }
            }
        }
        stage('commit version update'){
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'github', passwordVariable: 'PASSWORD', usernameVariable: 'USERNAME')]) {
                        sh 'git config --global user.email "jenkins@example.com"'
                        sh 'git config --global user.name "jenkins"'
                        sh "git remote set-url origin https://${USERNAME}:${PASSWORD}@github.com/${params.GITHUB_REPO}"
                        sh 'git add .'
                        sh "git commit -m 'ci: version ${VERSION}'"
                        sh 'git push origin HEAD:main'
                    }
                }
            }
        }
    }
}
