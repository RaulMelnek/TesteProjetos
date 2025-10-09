🧾 Sistema de Cadastro de Clientes — Java

Este projeto apresenta dois exemplos simples de sistemas de cadastro de clientes em Java, com gravação dos dados em arquivos de texto (.txt).
Os códigos demonstram duas abordagens para salvar informações inseridas pelo usuário via terminal.

📂 Estrutura do Projeto
📁 ProjetoCadastroClientes
│
├── TesteProjetoCadastro.java         # Salva 1 cliente por arquivo (sobrescreve o arquivo)
├── TesteCadastro.java                # Salva vários clientes em um mesmo arquivo
└── usuarios_iniciais_salvos.txt      # Arquivo gerado automaticamente após execução

⚙️ Funcionalidades
🧍 TesteProjetoCadastro.java

Realiza o cadastro de um único cliente.

Solicita informações pessoais:

Nome completo

E-mail

Telefone

Endereço e número

Exibe os dados para confirmação.

Caso confirmado, cria ou sobrescreve o arquivo usuários_salvo.txt com os dados.

Caso cancelado, o arquivo ainda é gerado, mas sem novos registros.

👥 TesteCadastro.java

Permite cadastrar múltiplos clientes de forma contínua.

Usa o modo de escrita append (true) no FileWriter, adicionando cada novo cadastro ao arquivo usuarios_iniciais_salvos.txt sem sobrescrevê-lo.

Após cada cadastro, o sistema pergunta:

Se o usuário confirma os dados.

Se deseja continuar cadastrando novos clientes.

💾 Arquivos Gerados

usuários_salvo.txt → criado pelo programa TesteProjetoCadastro.java
(sobrescreve o conteúdo anterior a cada execução)

usuarios_iniciais_salvos.txt → criado pelo programa TesteCadastro.java
(mantém os cadastros anteriores e adiciona novos ao final do arquivo)

Exemplo de conteúdo salvo:

Nome: Ana Silva
Email: ana.silva@example.com
Telefone: (11) 99999-0000
Endereço: Rua das Flores, 123

▶️ Como Executar

Certifique-se de ter o Java JDK instalado.
Verifique com:

java -version


Compile o código:

javac TesteCadastro.java


ou

javac TesteProjetoCadastro.java


Execute o programa desejado:

java TesteCadastro


ou

java TesteProjetoCadastro


Responda às perguntas no terminal para cadastrar clientes.

🧠 Conceitos Envolvidos

Uso de Scanner para entrada de dados.

Manipulação de arquivos de texto com FileWriter.

Controle de fluxo com estruturas condicionais e loops.

Tratamento de exceções com try/catch/finally.

✍️ Autor

Desenvolvido por Raul Santos
💡 Projeto educativo para prática de entrada e saída de dados em Java.
