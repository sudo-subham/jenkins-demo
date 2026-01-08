pipeline {

    agent any

 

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

                        scp index.html ec2-user@54.87.35.210:/var/www/html/index.html

                        '''

                    }

                    
                    if (env.BRANCH_NAME == 'stage') {

                        sh '''

                        scp index.html ec2-user@3.89.114.244:/var/www/html/index.html

                        '''

                    }


                    if (env.BRANCH_NAME == 'main') {

                        sh '''

                        scp index.html ec2-user@13.218.107.25:/var/www/html/index.html

                        '''

                    }

                }

            }

        }

    }

}
