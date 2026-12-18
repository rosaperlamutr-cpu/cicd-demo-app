pipeline {
    agent any
    parameters {
        string(name: 'REPO_URL', defaultValue: 'https://github.com/rosaperlamutr-cpu/cicd-demo-app.git', description: 'URL форка')
        string(name: 'GIT_BRANCH', defaultValue: 'master', description: 'Ветка')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Запускать тесты и линтер')
        choice(name: 'DEPLOY_COLOR', choices: ['green', 'blue'], description: 'Куда деплоить (цвет)')
        booleanParam(name: 'BAD_RELEASE', defaultValue: false, description: 'Имитировать сломанный релиз')
    }
    environment {
        SHORT_SHA = "${env.GIT_COMMIT?.take(7) ?: 'unknown'}"
        IMAGE_TAG = "student-app:${env.BUILD_NUMBER}-${env.SHORT_SHA}"
    }
    stages {
        stage('Checkout') {
            steps {
                git url: params.REPO_URL, branch: params.GIT_BRANCH
            }
        }
        stage('Validate') {
            steps {
                script {
                    def requiredFiles = ['Dockerfile', 'Jenkinsfile', 'ansible/deploy.yml', 'app.py']
                    def missingFiles = requiredFiles.findAll { !fileExists(it) }
                    if (!missingFiles.isEmpty()) error "Missing files: ${missingFiles.join(', ')}"
                }
            }
        }
        stage('Lint') {
            when { expression { params.RUN_TESTS } }
            steps {
                sh 'python3 -m flake8 src tests app.py'
            }
        }
        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps {
                sh 'python3 -m coverage run -m unittest discover -s tests'
                sh 'python3 -m coverage xml -o coverage.xml'
            }
            post {
                always { archiveArtifacts artifacts: 'coverage.xml', allowEmptyArchive: true }
            }
        }
        stage('Build Image') {
            steps {
                sh "docker build -t ${env.IMAGE_TAG} ."
                writeFile file: 'build-info.txt', text: "SHA: ${env.GIT_COMMIT}\nBranch: ${params.GIT_BRANCH}\nBuild: ${env.BUILD_NUMBER}\nImage: ${env.IMAGE_TAG}\nColor: ${params.DEPLOY_COLOR}"
                archiveArtifacts artifacts: 'build-info.txt'
            }
        }
        stage('Deploy Blue-Green') {
            steps {
                sh """
                    ansible-playbook ansible/deploy.yml \
                    -e "deploy_color=${params.DEPLOY_COLOR}" \
                    -e "build_number=${env.BUILD_NUMBER}" \
                    -e "short_sha=${env.SHORT_SHA}" \
                    -e "bad_release=${params.BAD_RELEASE}"
                """
            }
        }
        stage('Verify through Nginx') {
            steps {
                sh 'docker exec nginx-bg wget -qO- http://127.0.0.1:8080/health'
                sh 'docker exec nginx-bg wget -qO- "http://127.0.0.1:8080/add?a=2&b=3"'
            }
        }
    }
    post {
        always { echo "Pipeline finished: ${currentBuild.currentResult}" }
    }
}
