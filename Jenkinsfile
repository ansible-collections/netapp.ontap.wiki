pipeline {

  triggers {
    pollSCM('* * * * *')
  }
  agent {
    label 'Ansible-machine'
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
              /usr/software/bin/git remote add github https://github.com/ansible-collections/netapp.ontap.wiki.git
              /usr/software/bin/git pull github
              /usr/software/bin/git push -f origin github/master
            '''
          }
     }
  }
}