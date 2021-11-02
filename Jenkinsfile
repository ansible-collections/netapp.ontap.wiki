pipeline {

  triggers {
    pollSCM('* * * * *')
  }
  agent {
    label 'Ansible-machine'
  }
  environment {
    COLLECTION_DIR = 'ontap'
  }
  options {
    disableConcurrentBuilds()
  }
  stages {
      stage('Push to Github'){
          when {
            branch 'master'
          }
          environment {
           GIT_AUTH = credentials('github_carchi8py')
          }
          steps {
                sh '''
                  /usr/software/bin/git config --global user.name "Chris Archibald"
                  /usr/software/bin/git config --global user.email carchi8py@gmail.com
                  /usr/software/bin/git config --global push.default simple
                  /usr/software/bin/git config --local credential.helper "!f() { echo username=\\$GIT_AUTH_USR; echo password=\\$GIT_AUTH_PSW; }; f"
                  git push origin main
                '''
          }
      }
  }