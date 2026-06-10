# Conversor Numérico Profissional

Este projeto é uma aplicação em **Java 21** (utilizando Maven) projetada para a conversão de valores entre diferentes bases numéricas: **Binário**, **Octal**, **Decimal** e **Hexadecimal**. A ferramenta possui suporte completo para conversões de **números fracionários (com ponto ou vírgula)** com precisão de até 10 casas decimais na base de destino, além de controle de histórico de conversões realizadas.

O programa oferece duas interfaces de uso:
1. **Linha de Comando (CLI):** Executado diretamente no terminal.
2. **Interface Gráfica (GUI):** Criada com Java Swing.

---

## 🚀 Funcionalidades

- **Conversão Multibases:** Conversão bidirecional entre Binário, Octal, Decimal e Hexadecimal.
- **Suporte Fracionário:** Converte números reais (ex: `10,1` em binário para `2,5` em decimal).
- **Tratamento de Dízimas:** Limite seguro de precisão de 10 dígitos para frações infinitas na base destino.
- **Histórico de Operações:** Exibição e limpeza do log de todas as conversões realizadas em tempo de execução.
- **Validação de Entrada:** Tratamento inteligente de erros e validação de padrões para cada base numérica.

---

## 📁 Estrutura de Diretórios e Componentes

Abaixo está o mapeamento dos diretórios e a responsabilidade de cada arquivo dentro do projeto:

```text
conversor-numerico/
├── pom.xml                     # Arquivo de configuração de build e dependências do Maven
└── src/
    └── main/
        └── java/
            └── com/
                └── conversor/
                    ├── Main.java               # Classe CLI (Ponto de Entrada via Terminal)
                    ├── Telaconversor.java      # Classe GUI (Formulário Swing do Usuário)
                    ├── Telaconversor.form      # Arquivo de design visual do JFrame
                    ├── controller/
                    │   └── ConversorController.java # Controla o fluxo de dados, limpa entradas e aciona validações/conversões
                    ├── model/
                    │   ├── Conversao.java      # Model do objeto de conversão com formatação de data/hora
                    │   ├── Conversor.java      # Lógica matemática matemática fracionária complexa usando BigDecimal
                    │   └── Historico.java      # Gerencia a lista de conversões feitas em memória
                    └── util/
                        └── Validador.java      # Contém os regex para validação de entrada de cada base (aceitando frações)
```

---

## 🛠️ Como Compilar e Executar

### Pré-requisitos
- **Java JDK 21** ou superior instalado e configurado no PATH do seu sistema.
- **Apache Maven** (opcional, para compilação manual por linha de comando).

### Executando pelo NetBeans (ou outra IDE)
1. Abra o NetBeans.
2. Vá em **File > Open Project** e selecione a pasta `conversor-numerico`.
3. Para rodar a interface via terminal, execute a classe `com.conversor.Main`.
4. Para rodar a interface gráfica, execute a classe `com.conversor.Telaconversor`.

---

## ☕ Tecnologias Utilizadas
- **Linguagem:** Java 21
- **Construção de Interface:** Java Swing (JFrame)
- **Gerenciamento de Projeto:** Maven (Compiler configurado para target/source 21)
- **Cálculo de Precisão:** Java `BigDecimal` e `RoundingMode`
