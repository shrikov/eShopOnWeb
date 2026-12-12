pipeline {
    agent {
        label 'redhat'
    }

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '30'))
    }

    triggers {
        cron('H/5 * * * *')
    }

    parameters {
        booleanParam(
            name: 'TEST_ROLLBACK',
            defaultValue: false,
            description: 'Simulate deployment failure'
        )
    }

    environment {
        IMAGE_REPO = 'ghcr.io/shrikov/eshopweb'
        APP_CONTAINER = 'eshopweb-ghcr-test'
        BACKUP_CONTAINER = 'eshopweb-ghcr-test-backup'
        APP_PORT = '8090'
    }

    stages {

        stage('Check GitHub CI') {
    	    environment {
       		 GITHUB_API_TOKEN = credentials('github-api-token')
            }
            steps {
                script {
                    env.TARGET_SHA = sh(
                        returnStdout: true,
                        script: '''
                            set -e
                            set +x

                            CURRENT_SHA=$(git rev-parse HEAD)

                            CI_JSON=$(curl -fsS --max-time 20 \
			        -H "Authorization: Bearer $GITHUB_API_TOKEN" \
    				-H "Accept: application/vnd.github+json" \
                                'https://api.github.com/repos/shrikov/eShopOnWeb/actions/workflows/actions-first.yml/runs?branch=devops%2Fdocker&event=push&per_page=1')

                            printf '%s' "$CI_JSON" | python3 -c '
import json
import sys

runs = json.load(sys.stdin)["workflow_runs"]

if not runs:
    print("No CI runs found", file=sys.stderr)
    sys.exit(0)

run = runs[0]

print("CI Commit:", run["head_sha"], file=sys.stderr)
print("CI Status:", run["status"], file=sys.stderr)
print("CI Conclusion:", run["conclusion"], file=sys.stderr)

if run["head_sha"] != sys.argv[1]:
    print("Waiting for matching CI run", file=sys.stderr)
elif run["status"] == "completed" and run["conclusion"] == "success":
    print(run["head_sha"])
else:
    print("CI is not ready. Skipping deployment.", file=sys.stderr)
' "$CURRENT_SHA"
                        '''
                    ).trim()

                    if (env.TARGET_SHA) {
                        echo "Approved commit: ${env.TARGET_SHA}"
                    } else {
                        echo 'No approved version to deploy'
                    }
                }
            }
        }

        stage('Deploy with Automatic Rollback') {

            when {
                expression {
                    return env.TARGET_SHA != null &&
                           env.TARGET_SHA != ''
                }
            }

            steps {
                sh '''
                    set -e

                    IMAGE="$IMAGE_REPO:$TARGET_SHA"
                    STATE_FILE="$HOME/.eshopweb-last-attempt"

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

                    echo "Checking deployment state"

                    if docker container inspect "$BACKUP_CONTAINER" > /dev/null 2>&1; then
                        echo "Existing backup requires manual review"
                        exit 1
                    fi

                    if [ "${TEST_ROLLBACK:-false}" != "true" ] &&
                       [ -f "$STATE_FILE" ] &&
                       [ "$(cat "$STATE_FILE")" = "$TARGET_SHA" ]; then

                        echo "Previous deployment attempt requires review"
                        exit 0
                    fi

                    echo "Pulling approved image"

                    docker pull "$IMAGE"

                    NEW_IMAGE_ID=$(docker image inspect "$IMAGE" \
                        --format '{{.Id}}')

                    CURRENT_IMAGE_ID=$(docker container inspect "$APP_CONTAINER" \
                        --format '{{.Image}}')

                    echo "Current Image: $CURRENT_IMAGE_ID"
                    echo "New Image: $NEW_IMAGE_ID"

                    if ! health_check; then
                        echo "Current application is unhealthy"
                        exit 1
                    fi

                    if [ "$CURRENT_IMAGE_ID" = "$NEW_IMAGE_ID" ] &&
                       [ "${TEST_ROLLBACK:-false}" != "true" ]; then

                        echo "Latest image is already deployed"
                        exit 0
                    fi

                    if [ "${TEST_ROLLBACK:-false}" != "true" ]; then
                        echo "$TARGET_SHA" > "$STATE_FILE"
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
                        "$NEW_IMAGE_ID" &&
                       health_check &&
                       [ "${TEST_ROLLBACK:-false}" != "true" ]; then

                        echo "Deployment successful"

                        docker rm "$BACKUP_CONTAINER"
                        rm -f "$STATE_FILE"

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
