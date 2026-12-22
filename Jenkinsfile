pipeline{
    agent any
        stages{
            stage('Checkout'){
                steps{
                    checkout scm
                }
            }
            stage('Build'){
                steps{
                    echo 'run the python application'
                    bat 'python -m py_compile app.py'
                }
            }
            stage('Test'){
                steps{
                    echo 'run the automated unittest'
                    bat 'python -m unittest app'
                }
            }
            stage('Run application'){
                steps{
                    bat 'python app.py'
                }
            }
        }
        post{
            success{
                echo 'CI pipeline created'
            }
            failure{
                echo 'CI pipleline failed to create'
            }
        }
}

        
                
