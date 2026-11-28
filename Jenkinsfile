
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
                '''
            }
        }

        stage('Validate Nginx Configuration') {
            steps {
                sh '''
                    echo "Checking nginx.conf..."

                    if [ ! -f nginx.conf ]; then
                        echo "ERROR: nginx.conf file not found!"
                        ls -la
                        exit 1
                    fi

                    docker run --rm \
                        --mount type=bind,source="$PWD/nginx.conf",target=/etc/nginx/conf.d/default.conf,readonly \
                        nginx:alpine nginx -t
                '''
            }
        }

        stage('Validate Nginx Configuration') {
            steps {
                sh '''
                    docker build -t nginx-proxy:test .

                    docker run --rm nginx-proxy:test nginx -t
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

        stage('Deploy Nginx') {
            steps {
                sh '''
                    echo "Checking Docker network..."

                    docker network inspect "$DOCKER_NETWORK" \
                        >/dev/null 2>&1 || \
                    docker network create "$DOCKER_NETWORK"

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
                    sleep 3

                    STATUS=$(docker inspect \
                        -f '{{.State.Status}}' "$CONTAINER_NAME")

                    echo "Nginx container status: $STATUS"

                    if [ "$STATUS" != "running" ]; then
                        docker logs "$CONTAINER_NAME"
                        exit 1
                    fi

                    docker exec "$CONTAINER_NAME" nginx -t

                    docker ps --filter "name=$CONTAINER_NAME"

                    echo "Nginx logs:"
                    docker logs --tail 30 "$CONTAINER_NAME"
                '''
            }
        }
    }

    post {
        success {
            echo 'Nginx deployed successfully!'
            echo 'Access URL: http://192.168.31.84'
        }

        failure {
            echo 'Nginx deployment failed!'
        }

        always {
            echo 'Nginx pipeline completed.'
        }
    }
}
