pipeline {
    agent {
        label 'redhat'
    }

    options {
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(
            name: 'TEST_ROLLBACK',
            defaultValue: false,
            description: 'Simulate deployment failure to test rollback'
        )
    }

    environment {
        IMAGE = 'ghcr.io/shrikov/eshopweb:devops-docker'
        APP_CONTAINER = 'eshopweb-ghcr-test'
        BACKUP_CONTAINER = 'eshopweb-ghcr-test-backup'
        APP_PORT = '8090'
    }

    stages {

        stage('Pull Docker Image') {
            steps {
                sh 'docker pull "$IMAGE"'
            }
        }

        stage('Deploy with Automatic Rollback') {
            steps {
                sh '''
                    set -e

                    health_check() {
                        for attempt in $(seq 1 15); do
                            echo "Health check attempt $attempt/15"

                            if HTTP_CODE=$(curl -sS --max-time 5 \
                                -o /dev/null \
                                -w "%{http_code}" \
                                "http://127.0.0.1:$APP_PORT/"); then

                                if [ "$HTTP_CODE" = "200" ]; then
                                    echo "Application is healthy"
                                    return 0
                                fi
                            fi

                            sleep 3
                        done

                        return 1
                    }

                    echo "Checking existing deployment"

                    if docker container inspect "$BACKUP_CONTAINER" > /dev/null 2>&1; then
                        echo "An existing backup requires manual review"
                        exit 1
                    fi

                    docker container inspect "$APP_CONTAINER" > /dev/null

                    if ! health_check; then
                        echo "Current application is unhealthy. Deployment cancelled."
                        exit 1
                    fi

                    echo "Creating backup"

                    docker rename "$APP_CONTAINER" "$BACKUP_CONTAINER"

                    if docker stop "$BACKUP_CONTAINER" &&
                       docker run -d \
                        --name "$APP_CONTAINER" \
                        --restart unless-stopped \
                        -p "127.0.0.1:$APP_PORT:8080" \
                        -e ASPNETCORE_URLS=http://+:8080 \
                        -e ASPNETCORE_ENVIRONMENT=Docker \
                        -e UseOnlyInMemoryDatabase=true \
                        -e Aspire__Seq__DisableHealthChecks=true \
                        "$IMAGE" &&
                       health_check &&
                       [ "${TEST_ROLLBACK:-false}" != "true" ]; then

                        echo "Deployment successful"
                        docker rm "$BACKUP_CONTAINER"

                    else

                        echo "Deployment failed or rollback test requested"
                        echo "Starting rollback"

                        if docker container inspect "$APP_CONTAINER" > /dev/null 2>&1; then
                            docker logs --tail 30 "$APP_CONTAINER" || true
                            docker rm -f "$APP_CONTAINER"
                        fi

                        docker rename "$BACKUP_CONTAINER" "$APP_CONTAINER"
                        docker start "$APP_CONTAINER"

                        if health_check; then
                            echo "Rollback completed successfully"
                        else
                            echo "Rollback failed - manual intervention required"
                        fi

                        exit 1
                    fi
                '''
            }
        }
    }
}
