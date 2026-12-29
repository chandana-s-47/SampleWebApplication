    pipeline {
        agent {
            label "worker_node"
                }

        stages {
            stage("Checkout") {
                steps {
                    Checkout ([     
                        $class: "GitSCM"
                        branches: [[name: "*/main"]]
                        userRemoteConfigs: [[
                            url: "https://github.com/chandana-s-47/SampleWebApplication.git"
                            credentialsId: "github-token"
                       ]]
                    ])

                }
            }
            stage("Build") {
                steps {
                    echo "Building the Application"
                    sh "mvn clean install"
                }
            }
            stage('Test') {
                steps {
                    echo 'Testing...'
                    sh "mvn test"
                }
            }
            stage('Deploy to Artifactory') {
                steps {
                    echo "Deploying the application to Artifactory"

                    configFileProvider([
                        configFile(
                            fileId: '0f784447-a8e5-4fe6-b077-e36ba7f087fd', 
                            variable: 'MySettings'
                                )
            ]) {
                        echo 'Deploying to Artifactory...'
                        sh 'mvn deploy -s $MySettings'
                    }   
                        sh 'mvn deploy -s $MySettings'
            }
    }

            stage('Download Latest SNAPSHOT WAR and Deploy') {
                steps {
                    withCredentials([usernamePassword(
                    credentialsId: 'jfrog_pass',
                    usernameVariable: 'ART_USER',
                    passwordVariable: 'ART_PASS'
)]) {
script {
def baseUrl = "http://15.252.106.27:8081/artifactory/libs-snapshot-local/"
def groupPath = "com/example/sample-webapp"
def artifactId = "sample-webapp"
def version = "1.2-SNAPSHOT"
def metadataUrl = "${baseUrl}/${groupPath}/${version}/maven-metadata.xml"
sh """
set -e
echo "Fetching Maven metadata from Artifactory..."
curl -u "\$ART_USER:\$ART_PASS" -s "${metadataUrl}" -o metadata.xml
echo "Parsing metadata.xml for timestamp and build number..."
TIMESTAMP=\$(grep -oPm1 '(?<=<timestamp>)[^<]+' metadata.xml)
BUILDNUM=\$(grep -oPm1 '(?<=<buildNumber>)[^<]+' metadata.xml)
echo "TIMESTAMP: \$TIMESTAMP"
echo "BUILD NUMBER: \$BUILDNUM"
WAR_NAME=${artifactId}-1.2-\${TIMESTAMP}-\${BUILDNUM}.war
ARTIFACT_URL=${baseUrl}/${groupPath}/${version}/\$WAR_NAME
echo "WAR to download: \$WAR_NAME"
echo "Downloading from: \$ARTIFACT_URL"
curl -u "\$ART_USER:\$ART_PASS" -o /tmp/\$WAR_NAME \$ARTIFACT_URL
echo "Stopping Tomcat..."
sudo /opt/tomcat/tomcat-11/bin/shutdown.sh || echo 'Tomcat may already be stopped'
echo "Removing old WAR..."
sudo rm -f /opt/tomcat/tomcat-11/webapps/${artifactId}.war
echo "Deploying new WAR to Tomcat webapps..."
sudo cp /tmp/\$WAR_NAME /opt/tomcat/tomcat-11/webapps/${artifactId}.war
echo "Starting Tomcat..."
sudo /opt/tomcat/tomcat-11/bin/startup.sh || echo 'Tomcat startup might need manual check'
echo "Deployment completed successfully: \$WAR_NAME"
"""
        }
        }
    }
    }
}