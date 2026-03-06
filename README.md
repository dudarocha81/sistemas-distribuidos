# Comunicação Cliente-Servidor com TCP e UDP em Java

Este projeto implementa exemplos simples de comunicação em rede utilizando **sockets em Java**, explorando os protocolos **TCP e UDP** dentro de uma arquitetura cliente-servidor.

## 📋 Descrição

O objetivo do projeto é demonstrar, na prática, como funciona a comunicação entre aplicações em rede utilizando diferentes protocolos de transporte.

Foram desenvolvidas implementações básicas de **clientes e servidores TCP e UDP**, permitindo testar o envio e recebimento de mensagens entre processos.

O projeto foi desenvolvido como parte dos estudos da disciplina de **Sistemas Distribuídos**.

## 🏗️ Estrutura do Projeto

```
📁 Projeto/
├── ClienteTCP.java                # Cliente que se comunica via TCP
├── ClienteTCP_Single.java        # Versão simplificada do cliente TCP
├── ClienteUDP.java                # Cliente que utiliza protocolo UDP
├── ClienteUDP_Single.java        # Versão simplificada do cliente UDP
├── ServidorTCP.java               # Servidor que recebe conexões TCP
├── ServidorTCP_Single.java       # Servidor TCP com conexão única
├── ServidorUDP.java               # Servidor utilizando UDP
├── ServidorUDP_Single.java       # Servidor UDP simplificado
└── README.md
```

## 🚀 Como Executar

### Pré-requisitos

* Java JDK 8 ou superior instalado

Verifique a instalação com:

```bash
java -version
```

### Compilando o projeto

Dentro da pasta do projeto, compile os arquivos:

```bash
javac *.java
```

### Executando o servidor

Exemplo executando o servidor TCP:

```bash
java ServidorTCP
```

### Executando o cliente

Em outro terminal execute:

```bash
java ClienteTCP
```

Também é possível testar as versões utilizando **UDP**.

## 📊 Funcionalidades

### 🔗 Comunicação Cliente-Servidor

O sistema permite a comunicação entre aplicações através de sockets.

* Cliente envia mensagens
* Servidor recebe e processa as requisições
* Servidor envia respostas ao cliente

### 🌐 Protocolo TCP

* Comunicação orientada à conexão
* Garantia de entrega das mensagens
* Maior confiabilidade

### ⚡ Protocolo UDP

* Comunicação sem conexão
* Mais rápido que TCP
* Não garante entrega das mensagens

### 🧪 Versões Single

Alguns arquivos possuem versões **Single**, que representam implementações mais simples, utilizadas para testes ou estudo do funcionamento básico da comunicação.

## 🔧 Arquivos Principais

### `ServidorTCP.java`

Responsável por iniciar um servidor TCP que fica aguardando conexões de clientes e processa as mensagens recebidas.

### `ClienteTCP.java`

Cliente que se conecta ao servidor TCP e envia mensagens através da rede.

### `ServidorUDP.java`

Servidor que recebe mensagens enviadas por clientes através do protocolo UDP.

### `ClienteUDP.java`

Cliente responsável por enviar mensagens para o servidor utilizando UDP.

## 📊 Exemplo de Execução

```
Servidor iniciado...
Aguardando conexão do cliente...

Cliente conectado!
Mensagem recebida: Olá servidor!
Resposta enviada ao cliente.
```

## 🎯 Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de aplicar conceitos importantes de **redes de computadores e sistemas distribuídos**, incluindo:

* programação com sockets
* comunicação entre processos
* diferenças entre TCP e UDP
* arquitetura cliente-servidor

## 🛠️ Possíveis Melhorias

Algumas melhorias que podem ser implementadas futuramente:

* suporte a múltiplos clientes simultâneos
* interface gráfica para envio de mensagens
* logs de comunicação entre cliente e servidor
* implementação com threads para maior escalabilidade

## 👩‍💻 Autora

**Eduarda Rocha -**
Graduanda em Computação
