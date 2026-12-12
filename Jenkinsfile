pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git branch: 'main',
                    url: 'https://github.com/Mandal-Vishal/DevOps.git'

                echo 'Source code downloaded successfully!'

                bat 'dir'

            }

        }

    }

}
