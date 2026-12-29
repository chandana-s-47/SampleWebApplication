pipeline {
    agent {
        label 'worker1'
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
                echo 'Building application...'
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

        stage('Download Latest SNAPSHOT WAR and Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jfrog_pass',
                        usernameVariable: 'ART_USER',
                        passwordVariable: 'ART_PASS'
                    )
                ]) {
                    sh '''
                        set -e

                        BASE="http://15.252.106.27:8081/artifactory/libs-snapshot-local/com/example/sample-webapp/1.2-SNAPSHOT"

                        echo "Fetching latest SNAPSHOT metadata..."

                        curl -fsS -u "$ART_USER:$ART_PASS" \
                            "$BASE/maven-metadata.xml" -o metadata.xml

                        TIMESTAMP=$(grep -oPm1 '(?<=<timestamp>)[^<]+' metadata.xml)
                        BUILDNUM=$(grep -oPm1 '(?<=<buildNumber>)[^<]+' metadata.xml)

                        test -n "$TIMESTAMP"
                        test -n "$BUILDNUM"

                        WAR="sample-webapp-1.2-$TIMESTAMP-$BUILDNUM.war"

                        echo "Downloading $WAR"

                        curl -fsS -u "$ART_USER:$ART_PASS" \
                            -o /tmp/sample-webapp.war "$BASE/$WAR"

                        echo "Validating WAR..."
                        unzip -t /tmp/sample-webapp.war

                        echo "Stopping Tomcat..."
                        /opt/tomcat/tomcat-11/bin/shutdown.sh || true

                        sleep 5

                        echo "Removing old deployment..."
                        rm -rf /opt/tomcat/tomcat-11/webapps/sample-webapp
                        rm -f /opt/tomcat/tomcat-11/webapps/sample-webapp.war

                        echo "Copying new WAR..."
                        cp /tmp/sample-webapp.war \
                            /opt/tomcat/tomcat-11/webapps/sample-webapp.war

                        echo "Starting Tomcat..."
                        /opt/tomcat/tomcat-11/bin/startup.sh

                        sleep 15

                        echo "Checking application..."
                        curl -f http://localhost:8080/sample-webapp/

                        echo "Deployment completed successfully!"
                    '''
                }
            }
        }
    }
}
