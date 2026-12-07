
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

        stage('Build Backend') {
            steps {
                sh 'bash ./mvnw -B clean package -DskipTests'
            }
        }

        stage('Trigger Render Deployment') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'render-deploy-hook-url',
                        variable: 'RENDER_DEPLOY_HOOK_URL'
                    )
                ]) {
                    sh '''
                        set +x

                        COMMIT_SHA=$(git rev-parse HEAD)

                        curl --fail --silent --show-error \
                            --request POST \
                            "${RENDER_DEPLOY_HOOK_URL}&ref=${COMMIT_SHA}"
                    '''
                }
            }
        }
    }
}
