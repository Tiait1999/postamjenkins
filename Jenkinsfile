pipeline{
    agent any
    parameters{
        choice(name: 'environment', choices: ['preprod.json','e2e.json'], description: 'Choisissez le choix de l environement')   
    }
    stages{
        stage('global stage'){
            agent{
                docker{
                    image 'postman/newman:latest'
                    args '-u root --entrypoint='
                }
            }
            stages{
                // stage('install deps'){
                //     steps{
                //         sh 'npm ci'
                //     }
                // }
                // stage('clean allure results'){
                //     steps{
                //         sh '''
                //             echo "Suppression du cache Allure..."
                //             rm -rf allure-results
                //             mkdir -p allure-results
                //             echo "Dossier allure-results nettoyé avec succès"
                //         '''
                //     }
                // }
                stage('run user test'){
                    steps{  
                        script{
                                    sh "newman run collection/collection.json -e environement/${params.environment}"  
                        }
                    }
                }
            }
        }
    }
    post{
        always{
            script{
                echo "fin de test"
            }
        }
    }
}