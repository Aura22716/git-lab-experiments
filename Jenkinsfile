pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify experiment files') {
            steps {
                sh '''
                    set -eu
                    for n in 01 02 03 04 05 06 08 09 10 11; do
                        test -s "experiment-${n}.md"
                        echo "OK experiment-${n}.md"
                    done
                    test -s README.md
                    echo "All experiment files are present."
                '''
            }
        }

        stage('Check README links') {
            steps {
                sh '''
                    set -eu
                    for n in 01 02 03 04 05 06 08 09 10 11; do
                        grep -q "experiment-${n}.md" README.md
                    done
                    echo "README links to every experiment."
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: '*.md', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Build succeeded: all Git lab experiments verified.'
        }
        failure {
            echo 'Build failed: check the stage logs above.'
        }
    }
}
