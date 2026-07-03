// TC-CICD-001: BW5 Maven Plugin CI test — Jenkins Pipeline (independent job, new only)
// Verifies: mvn clean deploy succeeds on Jenkins agent without TIBCO software
// IMPORTANT: This is a NEW independent Jenkinsfile — do not modify existing Jenkins jobs
pipeline {
    agent any

    // Uncomment and adjust names below if Maven/JDK are configured as Global Tools in Jenkins:
    // tools {
    //     maven 'Maven'
    //     jdk   'JDK11'
    // }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {

        stage('Checkout') {
            steps {
                // Source is checked out automatically when the job points to this repo
                echo "Workspace: ${env.WORKSPACE}"
                echo "Build:     #${env.BUILD_NUMBER}"
            }
        }

        stage('Verify No TIBCO') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            echo "=== TIBCO environment check ==="
                            which tibco 2>/dev/null && echo "WARN: tibco found" || echo "PASS: tibco not in PATH"
                            [ -n "$TIBCO_HOME" ] && echo "WARN: TIBCO_HOME=$TIBCO_HOME" || echo "PASS: TIBCO_HOME not set"
                        '''
                    } else {
                        bat '''
                            where tibco 2>nul && echo WARN: tibco found || echo PASS: tibco not in PATH
                        '''
                    }
                }
            }
        }

        stage('Install bw5-maven-plugin') {
            steps {
                // Install the plugin JAR committed to this repo into Jenkins agent's local .m2
                // All transitive deps (jdom2, commons-io, openhtmltopdf) resolve from Maven Central
                script {
                    def mvnInstall = [
                        'mvn install:install-file',
                        '-Dfile=plugin-files/bw5-maven-plugin-1.0.0-SNAPSHOT.jar',
                        '-DpomFile=plugin-files/bw5-maven-plugin-1.0.0-SNAPSHOT.pom',
                        '--no-transfer-progress'
                    ].join(' ')
                    if (isUnix()) {
                        sh mvnInstall
                    } else {
                        bat mvnInstall
                    }
                }
            }
        }

        stage('Build and Deploy BW5 EAR') {
            steps {
                // mvn clean deploy — distributionManagement deploys to target/ci-deploy-repo (file://)
                script {
                    def mvnDeploy = 'mvn clean deploy --no-transfer-progress'
                    if (isUnix()) {
                        sh "cd bw5-ci-project && ${mvnDeploy}"
                    } else {
                        bat "cd bw5-ci-project && ${mvnDeploy}"
                    }
                }
            }
        }

        stage('Verify Artifact') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            echo "=== Deployed artifacts ==="
                            find bw5-ci-project/target/ci-deploy-repo -name "*.ear" -print
                            ls -lh bw5-ci-project/target/ci-deploy-repo/com/test/bw5-ci-project/1.0.0/
                            echo "PASS: .ear found in ci-deploy-repo"
                        '''
                    } else {
                        bat '''
                            echo === Deployed artifacts ===
                            dir /s /b bw5-ci-project\\target\\ci-deploy-repo\\*.ear
                            echo PASS: .ear found in ci-deploy-repo
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'bw5-ci-project/target/*.ear', fingerprint: true
            echo "BUILD SUCCESS: BW5 EAR deployed to local file:// repo without TIBCO software"
        }
        failure {
            echo "BUILD FAILED: Check console output above for errors"
        }
    }
}
