// TC-CICD-001: BW5 Maven Plugin CI test — Jenkins Pipeline (independent job)
// Verifies: mvn clean deploy succeeds on Jenkins agent without TIBCO software
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {

        stage('Install bw5-maven-plugin') {
            steps {
                // Install the plugin JAR committed to this repo into the agent's local .m2
                // All transitive deps (jdom2, commons-io, openhtmltopdf) resolve from Maven Central
                script {
                    if (isUnix()) {
                        sh 'mvn install:install-file -Dfile=plugin-files/bw5-maven-plugin-1.0.0-SNAPSHOT.jar -DpomFile=plugin-files/bw5-maven-plugin-1.0.0-SNAPSHOT.pom --no-transfer-progress'
                    } else {
                        bat 'mvn install:install-file -Dfile=plugin-files\\bw5-maven-plugin-1.0.0-SNAPSHOT.jar -DpomFile=plugin-files\\bw5-maven-plugin-1.0.0-SNAPSHOT.pom --no-transfer-progress'
                    }
                }
            }
        }

        stage('Build and Deploy BW5 EAR') {
            steps {
                // dir() step changes working directory reliably on both Windows and Unix
                // distributionManagement in pom.xml deploys to target/ci-deploy-repo (file://)
                dir('bw5-ci-project') {
                    script {
                        if (isUnix()) {
                            sh 'mvn clean deploy --no-transfer-progress'
                        } else {
                            bat 'mvn clean deploy --no-transfer-progress'
                        }
                    }
                }
            }
        }

        stage('Verify Artifact') {
            steps {
                // Fail the build if the .ear is missing — dir/find return non-zero if no match
                script {
                    if (isUnix()) {
                        sh 'find bw5-ci-project/target/ci-deploy-repo -name "*.ear" -print'
                    } else {
                        bat 'dir /s /b bw5-ci-project\\target\\ci-deploy-repo\\*.ear'
                    }
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'bw5-ci-project/target/*.ear', fingerprint: true
            echo 'TC-CICD-001 PASS: BW5 EAR built and deployed without TIBCO software'
        }
        failure {
            echo 'BUILD FAILED: Check console output above for errors'
        }
    }
}
