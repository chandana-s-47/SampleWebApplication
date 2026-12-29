pipeline {
    agent {
        label 'worker_node'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        url: 'https://github.com/chandana-s-47/SampleWebApplication.git',
                        credentialsId: 'github-token'
                    ]]
                ])
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn test'
            }
        }

        stage('Deploy to Artifactory') {
            steps {
                echo 'Deploying application to Artifactory...'

                configFileProvider([
                    configFile(
                        fileId: '0f784447-a8e5-4fe6-b077-e36ba7f087fd',
                        variable: 'MySettings'
                    )
                ]) {
                    sh 'mvn deploy -s "$MySettings" -DskipTests'
                }
            }
        }

        stage('Download Latest SNAPSHOT WAR and Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jfrog_pass',
                        usernameVariable: 'ART_USER',
                        passwordVariable: 'ART_PASS'
                    )
                ]) {
                    script {
                        def baseUrl = 'http://15.252.106.27:8081/artifactory'
                        def groupPath = 'com/example/sample-webapp'
                        def artifactId = 'sample-webapp'
                        def version = '1.2-SNAPSHOT'

                        def metadataUrl = "${baseUrl}/libs-snapshot-local/${groupPath}/${version}/maven-metadata.xml"

                        sh """
                            set -e
                            set +x

                            echo "Fetching Maven metadata from Artifactory..."

                            curl -fsS -u "\$ART_USER:\$ART_PASS" \
                                "${metadataUrl}" -o metadata.xml

                            echo "Parsing snapshot metadata..."

                            TIMESTAMP=\$(grep -oPm1 '(?<=<timestamp>)[^<]+' metadata.xml)
                            BUILDNUM=\$(grep -oPm1 '(?<=<buildNumber>)[^<]+' metadata.xml)

                            if [ -z "\$TIMESTAMP" ] || [ -z "\$BUILDNUM" ]; then
                                echo "ERROR: Could not find snapshot timestamp or build number"
                                exit 1
                            fi

                            echo "TIMESTAMP: \$TIMESTAMP"
                            echo "BUILD NUMBER: \$BUILDNUM"

                            WAR_NAME="${artifactId}-1.2-\${TIMESTAMP}-\${BUILDNUM}.war"

                            ARTIFACT_URL="${baseUrl}/libs-snapshot-local/${groupPath}/${version}/\$WAR_NAME"

                            echo "Downloading: \$WAR_NAME"

                            curl -fsS -u "\$ART_USER:\$ART_PASS" \
                                -o "/tmp/\$WAR_NAME" "\$ARTIFACT_URL"

                            echo "Validating WAR file..."

                            unzip -t "/tmp/\$WAR_NAME"

                            echo "Stopping Tomcat..."

                            sudo /opt/tomcat/tomcat-11/bin/shutdown.sh || true

                            sleep 5

                            echo "Removing old WAR..."

                            sudo rm -f /opt/tomcat/tomcat-11/webapps/${artifactId}.war

                            echo "Deploying new WAR..."

                            sudo cp "/tmp/\$WAR_NAME" \
                                /opt/tomcat/tomcat-11/webapps/${artifactId}.war

                            echo "Starting Tomcat..."

                            sudo /opt/tomcat/tomcat-11/bin/startup.sh

                            echo "Deployment completed: \$WAR_NAME"
                        """
                    }
                }
            }
        }
    }
<<<<<<< HEAD
=======
    }
>>>>>>> d30b7dd9a9f758f172eb18d405bb7f7d62f9d79a
}
