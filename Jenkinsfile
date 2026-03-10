pipeline 
{
    agent any

    stages 
    {
        stage('Getting Code from GitHub') 
        {
            steps 
            {
                git 'https://github.com/dalalhimanshu19051999-cmd/Mumbai'
            }
        }
        stage('Executing Maven Project on Firefox Browser')
        {
            steps
            {
                bat 'mvn test'
            }
        }

    }

}