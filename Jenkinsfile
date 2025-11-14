// Bloco principal que define todo o pipeline
pipeline {
    
    // Define onde o pipeline vai rodar (qualquer máquina disponível)
    agent any

    // 'stages' agrupa todos os estágios de trabalho
    stages {

        // --- Estágio 1: Checkout ---
        // (O Jenkins já faz isso automaticamente quando você usa 'Pipeline from SCM',
        // mas é bom ter o estágio para visualização)
        stage('Checkout') {
            steps {
                echo 'Baixando o código do repositório...'
                // 'checkout scm' é o comando que baixa o código
                // que você configurou no Job (o Git com a branch master/main)
                checkout scm
            }
        }

        // --- Estágio 2: Instalar Dependências ---
        stage('Install') {
            steps {
                echo 'Rodando a instalação (ex: npm install)...'
                // Coloque aqui o comando real do seu projeto.
                // Vou usar um 'sh' (shell script) de exemplo.
                // Se seu projeto for Node.js, use: sh 'npm install'
                // Se for só para testar, pode deixar o 'echo'.
                sh 'echo "Dependências instaladas (simulação)"'
            }
        }
        
        // --- Estágio 3: Rodar Testes ---
        stage('Test') {
            steps {
                echo 'Rodando os testes (ex: npm test)...'
                // Coloque aqui o comando de teste real.
                // Se seu projeto for Node.js, use: sh 'npm test'
                // Se for só para testar, pode deixar o 'echo'.
                sh 'echo "Testes executados com sucesso (simulação)"'
            }
        }
    }

    // 'post' define ações para rodar no final do pipeline
    post {
        // 'always' roda sempre, independente de falha ou sucesso
        always {
            echo 'O pipeline terminou.'
        }
    }
}