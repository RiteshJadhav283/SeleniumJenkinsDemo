pipeline {
    agent any

    options {
        skipDefaultCheckout()
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {
        stage('Checkout GitHub Code') {
            steps {
                deleteDir()
                checkout scm
            }
        }

        stage('Check Java and Maven') {
            steps {
                script {
                    def brewPrefix = sh(
                        label: 'Find Homebrew',
                        returnStdout: true,
                        script: '''
                            if [ -x /opt/homebrew/bin/brew ]; then
                                /opt/homebrew/bin/brew --prefix
                            elif [ -x /usr/local/bin/brew ]; then
                                /usr/local/bin/brew --prefix
                            else
                                echo "Install Homebrew on the Jenkins Mac." >&2
                                exit 1
                            fi
                        '''
                    ).trim()

                    env.JAVA_HOME = "${brewPrefix}/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                    env.PATH = "${env.JAVA_HOME}/bin:${brewPrefix}/bin:${env.PATH}"
                }

                sh '''
                    test -x "$JAVA_HOME/bin/java" || {
                        echo "Install JDK 21 with brew install openjdk@21." >&2
                        exit 1
                    }

                    java -version
                    mvn --version
                '''
            }
        }

        stage('Execute Selenium Tests') {
            steps {
                sh 'mvn --batch-mode clean test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
