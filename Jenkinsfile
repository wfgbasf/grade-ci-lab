pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Install') {
            steps { powershell 'Set-ExecutionPolicy -Scope Process Bypass -Force; npm ci' }
        }
        stage('Build') {
            steps { powershell 'Set-ExecutionPolicy -Scope Process Bypass -Force; npm run build' }
        }
        stage('API tests') {
            steps { powershell 'Set-ExecutionPolicy -Scope Process Bypass -Force; npm test' }
            post {
                always { junit 'reports/newman.xml' }
            }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true }
        }
        stage('Deploy to staging') {
            steps { powershell 'Set-ExecutionPolicy -Scope Process Bypass -Force; npm run deploy' }
        }
    }
}
