pipeline {
    agent any

    environment {
        REGISTRY   = "192.168.56.101:5000"
        API_IMAGE = "admin-api"
        UI_IMAGE  = "admin-ui"
        TAG       = "${BUILD_NUMBER}"

        KUBECONFIG = "/var/jenkins_home/.kube/config"
        NAMESPACE  = "admin-app"
        KEEP_IMAGES = "5"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build API Image') {
            steps {
                sh '''
                docker build -t $API_IMAGE:$TAG ./Admin.Core.API
                docker tag $API_IMAGE:$TAG $REGISTRY/$API_IMAGE:$TAG
                '''
            }
        }

        stage('Build UI Image') {
            steps {
                sh '''
                docker build -t $UI_IMAGE:$TAG ./Admin.Core.UI
                docker tag $UI_IMAGE:$TAG $REGISTRY/$UI_IMAGE:$TAG
                '''
            }
        }

        stage('Push Images to Registry') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'registry-creds',
                    usernameVariable: 'REG_USER',
                    passwordVariable: 'REG_PASS'
                )]) {
                    sh '''
                    echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                    docker push $REGISTRY/$API_IMAGE:$TAG
                    docker push $REGISTRY/$UI_IMAGE:$TAG
                    '''
                }
            }
        }

        stage('Deploy to k3s') {
            steps {
                sh '''
                sed -i "s|IMAGE_API|$REGISTRY/$API_IMAGE:$TAG|g" k8s-deploy.yaml
                sed -i "s|IMAGE_UI|$REGISTRY/$UI_IMAGE:$TAG|g" k8s-deploy.yaml

                kubectl apply -f k8s-deploy.yaml

                kubectl annotate deploy/admin-core-api -n $NAMESPACE \
                  kubernetes.io/change-cause="Deploy API image $REGISTRY/$API_IMAGE:$TAG" --overwrite

                kubectl annotate deploy/admin-ui -n $NAMESPACE \
                  kubernetes.io/change-cause="Deploy UI image $REGISTRY/$UI_IMAGE:$TAG" --overwrite
                '''
            }
        }

        stage('Verify Rollout') {
            steps {
                sh '''
                kubectl rollout status deploy/admin-core-api -n $NAMESPACE --timeout=10m
                kubectl rollout status deploy/admin-ui -n $NAMESPACE --timeout=10m
                '''
            }
        }

        stage('Registry Cleanup (Safe)') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'registry-creds',
                    usernameVariable: 'REG_USER',
                    passwordVariable: 'REG_PASS'
                )]) {
                    sh '''
                    for IMAGE in $API_IMAGE $UI_IMAGE; do
                      TAGS=$(curl -s -u $REG_USER:$REG_PASS \
                        http://$REGISTRY/v2/$IMAGE/tags/list | \
                        jq -r '.tags[]' | sort -Vr)

                      DELETE_TAGS=$(echo "$TAGS" | tail -n +$(($KEEP_IMAGES+1)))

                      for TAG in $DELETE_TAGS; do
                        DIGEST=$(curl -sI -u $REG_USER:$REG_PASS \
                          http://$REGISTRY/v2/$IMAGE/manifests/$TAG | \
                          grep Docker-Content-Digest | awk '{print $2}' | tr -d '\r')

                        curl -s -X DELETE -u $REG_USER:$REG_PASS \
                          http://$REGISTRY/v2/$IMAGE/manifests/$DIGEST
                      done
                    done
                    '''
                }
            }
        }
    }

    post {
        failure {
            echo "❌ Rollout failed — rolling back..."

            sh '''
            kubectl rollout undo deploy/admin-core-api -n $NAMESPACE
            kubectl rollout undo deploy/admin-ui -n $NAMESPACE
            '''

            sh '''
            kubectl rollout status deploy/admin-core-api -n $NAMESPACE
            kubectl rollout status deploy/admin-ui -n $NAMESPACE
            '''
        }

        success {
            echo "✅ Deployment successful with rolling update"
        }
    }
}

