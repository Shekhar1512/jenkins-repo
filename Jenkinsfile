pipeline {
    agent any
    
    environment{
        name = 'shekhar'
    }
    parameters{
        string(name: "person", defaultValue: "tau chacha", description: "my-des")
    }

    stages {
        stage('Hello') {
            
            input{
                message "should we proceed"
                ok "yes we should"
            }
            environment{
                myname = 'rakesh'
            }
            steps {
                echo 'Hello World'
                sh 'echo "$name"'
                sh 'echo "$myname"'
            }
        }
         stage('MyStage') {
            steps {
                echo 'Hi World'
                sh 'echo "$name"'
                sh 'echo "$myname"'
            }
        }
        stage('Parameter stage'){
            steps{
                sh 'echo "$person"'
            }
        }
        
        
    }
}


