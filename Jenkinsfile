
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = 'nginx-proxy:1.0'
        CONTAINER_NAME = 'nginx-proxy'
        DOCKER_NETWORK = 'db-network'
        HOST_PORT = '80'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "Nginx configuration files:"
                    ls -la

                    test -f Dockerfile
                    test -f nginx.conf
                '''
            }
        }

        stage('Docker Network') {
            steps {
                sh '''
                    docker network inspect "$DOCKER_NETWORK" \
                        >/dev/null 2>&1 || \
                    docker network create "$DOCKER_NETWORK"
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t "$DOCKER_IMAGE" .
                '''
            }
        }

        stage('Validate Nginx Configuration') {
            steps {
                sh '''
                    echo "Validating Nginx configuration..."

                    docker run --rm \
                        --network "$DOCKER_NETWORK" \
                        "$DOCKER_IMAGE" nginx -t
                '''
            }
        }

        stage('Deploy Nginx') {
            steps {
                sh '''
                    echo "Removing old Nginx container..."

                    docker rm -f "$CONTAINER_NAME" || true

                    echo "Starting Nginx..."

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        --network "$DOCKER_NETWORK" \
                        -p "$HOST_PORT:80" \
                        "$DOCKER_IMAGE"
                '''
            }
        }

        stage('Verify Nginx') {
            steps {
                sh '''
                    sleep 5

                    STATUS=$(docker inspect \
                        -f '{{.State.Status}}' "$CONTAINER_NAME")

                    echo "Nginx status: $STATUS"

                    if [ "$STATUS" != "running" ]; then
                        docker logs "$CONTAINER_NAME"
                        exit 1
                    fi

                    docker exec "$CONTAINER_NAME" nginx -t

                    echo "Nginx container:"
                    docker ps --filter "name=$CONTAINER_NAME"

                    echo "Nginx logs:"
                    docker logs --tail 30 "$CONTAINER_NAME"

                    echo "Testing HTTP connection:"
                    curl -I http://localhost
                '''
            }
        }
    }

    post {
        success {
            echo 'Nginx deployed successfully!'
            echo 'Access URL: http://192.168.31.184'
        }

        failure {
            echo 'Nginx deployment failed!'
        }

        always {
            echo 'Nginx pipeline completed.'
        }
    }
}
