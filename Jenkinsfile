pipeline {
    agent {
        label 'redhat'
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = 'ghcr.io/shrikov/eshopweb:devops-docker'
        APP_CONTAINER = 'eshopweb-ghcr-test'
        APP_PORT = '8090'
    }

    stages {
        stage('Pull Docker Image') {
            steps {
                sh 'docker pull "$IMAGE"'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    if docker container inspect "$APP_CONTAINER" > /dev/null 2>&1; then
                        docker rm -f "$APP_CONTAINER"
                    fi

                    docker run -d \
                        --name "$APP_CONTAINER" \
                        --restart unless-stopped \
                        -p "127.0.0.1:$APP_PORT:8080" \
                        -e ASPNETCORE_URLS=http://+:8080 \
                        -e ASPNETCORE_ENVIRONMENT=Docker \
                        -e UseOnlyInMemoryDatabase=true \
                        -e Aspire__Seq__DisableHealthChecks=true \
                        "$IMAGE"
                '''
            }
        }

            stage('Health Check') {
             steps {
                sh '''
                    for attempt in $(seq 1 15); do
                        echo "Health check attempt $attempt/15"

                        if HTTP_CODE=$(curl -sS --max-time 5 \
                            -o /dev/null \
                            -w "%{http_code}" \
                            "http://127.0.0.1:$APP_PORT/"); then

                            if [ "$HTTP_CODE" = "200" ]; then
                                echo "Application is healthy"
                                exit 0
                            fi
                        fi

                        echo "Application is not ready yet"
                        sleep 3
                    done

                    echo "Health check failed"
                    docker logs --tail 30 "$APP_CONTAINER"
                    exit 1
                '''
            }
        }
    }
}
