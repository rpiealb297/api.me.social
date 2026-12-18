pipeline {
    agent any

    stages {

        stage('Preparar despliegue') {
            steps {
                echo 'Preparando el despliegue de la aplicación PHP...'
            }
        }

        stage('Copiar archivos') {
            steps {
                sh '''
                    echo "Copiando archivos al directorio de Apache..."

                    cp -r ./* /deploy/
                '''
            }
        }

        stage('Comprobar despliegue') {
            steps {
                sh '''
                    echo "Comprobando archivos desplegados..."
                    ls -la /deploy/
                '''
            }
        }
    }

    post {
        success {
            echo 'Aplicación PHP desplegada correctamente.'
        }

        failure {
            echo 'Error durante el despliegue.'
        }
    }
}
