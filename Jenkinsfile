pipeline {
    agent {
        label 'worker_node'
    }

    stages {

        // 1. Checkout source code from GitHub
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

        // 2. Build application
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'mvn clean package -DskipTests'
            }
        }

        // 3. Run unit tests
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn test'
            }
        }

        // 4. Upload artifacts to JFrog Artifactory
        stage('Deploy to Artifactory') {
            steps {
                echo 'Uploading application to Artifactory...'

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

        // 5. Download latest SNAPSHOT WAR and deploy to Tomcat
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
                        def repo = 'libs-snapshot-local'
                        def groupPath = 'com/example/sample-webapp'
                        def artifactId = 'sample-webapp'
                        def version = '1.2-SNAPSHOT'

                        def metadataUrl =
                            "${baseUrl}/${repo}/${groupPath}/${version}/maven-metadata.xml"

                        sh """
                            set -e
                            set +x

                            echo "Fetching Maven metadata..."

                            curl -fsS -u "\$ART_USER:\$ART_PASS" \
                                "${metadataUrl}" \
                                -o metadata.xml

                            echo "Reading snapshot timestamp and build number..."

                            TIMESTAMP=\$(grep -oPm1 '(?<=<timestamp>)[^<]+' metadata.xml)
                            BUILDNUM=\$(grep -oPm1 '(?<=<buildNumber>)[^<]+' metadata.xml)

                            if [ -z "\$TIMESTAMP" ] || [ -z "\$BUILDNUM" ]; then
                                echo "ERROR: Snapshot metadata is invalid"
                                exit 1
                            fi

                            echo "Timestamp: \$TIMESTAMP"
                            echo "Build number: \$BUILDNUM"

                            WAR_NAME="${artifactId}-1.2-\${TIMESTAMP}-\${BUILDNUM}.war"

                            ARTIFACT_URL="${baseUrl}/${repo}/${groupPath}/${version}/\$WAR_NAME"

                            echo "Downloading WAR: \$WAR_NAME"

                            curl -fsS -u "\$ART_USER:\$ART_PASS" \
                                -o "/tmp/\$WAR_NAME" "\$ARTIFACT_URL"

                            echo "Validating WAR..."

                            unzip -t "/tmp/\$WAR_NAME"

                            echo "Stopping Tomcat..."

                            sudo /opt/tomcat/tomcat-11/bin/shutdown.sh || true

                            sleep 5

                            echo "Removing previous deployment..."

                            sudo rm -rf /opt/tomcat/tomcat-11/webapps/${artifactId}
                            sudo rm -f /opt/tomcat/tomcat-11/webapps/${artifactId}.war

                            echo "Copying latest WAR to Tomcat..."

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
}
