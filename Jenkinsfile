pipeline {
    agent any

    environment {
        DEV_SERVER   = "54.87.35.210"
        STAGE_SERVER = "3.89.114.244"
        PROD_SERVER  = "13.218.107.25"
        DEPLOY_PATH  = "/var/www/html"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy') {
            steps {
                script {

                    if (env.BRANCH_NAME == 'dev') {
                        sh '''
                        set -e
                        ls index.html
                        scp index.html ec2-user@$DEV_SERVER:$DEPLOY_PATH/index.html
                        '''
                    }

                    if (env.BRANCH_NAME == 'stage') {
                        sh '''
                        set -e
                        ls index.html
                        scp index.html ec2-user@$STAGE_SERVER:$DEPLOY_PATH/index.html
                        '''
                    }

                    if (env.BRANCH_NAME == 'main') {
                        sh '''
                        set -e
                        ls index.html
                        scp index.html ec2-user@$PROD_SERVER:$DEPLOY_PATH/index.html
                        '''
                    }
                }
            }
        }
    }
}
