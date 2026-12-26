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
            stage('Deploy') {
                steps {
                    echo 'Deploying...'
                }
            }
        }        

    }