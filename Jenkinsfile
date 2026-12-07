pipeline {
    agent {
        label 'ubuntu-wsl'
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build backend') {
            steps {
                sh 'bash ./mvnw -B clean package -DskipTests'
            }
        }

        stage('Trigger Render deploy') {
            steps {
                withCredentials([
                    string(credentialsId: 'render-deploy-hook-url', variable: 'RENDER_DEPLOY_HOOK_URL')
                ]) {
                    sh '''
                        set +x
                        curl --fail --silent --show-error --request POST \
                          "${RENDER_DEPLOY_HOOK_URL}&ref=${GIT_COMMIT}"
                    '''
                }
            }
        }
    }
}
