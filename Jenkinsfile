pipeline {
    agent any
    stages {
        stage('1. 준비') {
            steps {
                echo '깃허브에서 코드를 성공적으로 가져왔습니다.'
            }
        }
        stage('2. 실행') {
            steps {
                sh 'python3 hello.py'
            }
        }
    }
}