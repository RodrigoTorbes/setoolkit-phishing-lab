# Laboratório de Phishing com SEToolkit

## Descrição

Este projeto apresenta um laboratório educacional de segurança desenvolvido para estudar conceitos de phishing e engenharia social utilizando o **Social Engineering Toolkit (SEToolkit)**.

O objetivo do laboratório foi compreender o funcionamento do método **Credential Harvester Attack Method**, analisar o comportamento do recurso **Site Cloner** e observar os riscos relacionados a páginas de autenticação falsas.

Todas as atividades foram realizadas em um ambiente controlado e autorizado, utilizando máquinas virtuais e dados fictícios.

---

## Objetivos

- Compreender os conceitos relacionados a phishing;
- Estudar técnicas de engenharia social;
- Utilizar o SEToolkit em um ambiente de laboratório;
- Conhecer o funcionamento do método Site Cloner;
- Analisar os riscos relacionados a páginas de autenticação;
- Identificar boas práticas de prevenção;
- Documentar o laboratório utilizando Git e GitHub.

---

## Ambiente utilizado

O laboratório foi desenvolvido utilizando máquinas virtuais conectadas em uma rede controlada.

### Máquinas e componentes

- Kali Linux;
- Windows 8.1;
- pfSense;
- Rede local de laboratório.

### Endereçamento utilizado

- Rede: `192.168.50.0/24`;
- Kali Linux: `192.168.50.104`;
- Máquina Windows: `192.168.50.105`;
- Gateway pfSense: `192.168.50.1`.

---

## Ferramentas utilizadas

- Kali Linux;
- Social Engineering Toolkit (SEToolkit);
- Windows 8.1;
- pfSense;
- Git;
- GitHub.

---

## Conceitos abordados

### Phishing

Phishing é uma técnica de engenharia social utilizada para induzir usuários a fornecer informações, acessar links ou realizar ações que podem comprometer a segurança.

Esses ataques podem utilizar mensagens falsas, páginas semelhantes às legítimas, senso de urgência ou solicitações enganosas.

### Engenharia Social

A engenharia social utiliza fatores humanos, como confiança, curiosidade, medo e urgência, para influenciar decisões e induzir usuários a realizar determinadas ações.

### Credential Harvester

O Credential Harvester é um recurso do SEToolkit utilizado em ambientes autorizados para demonstrar os riscos relacionados ao uso de páginas de autenticação falsas.

---

## Topologia do laboratório

O ambiente foi organizado da seguinte forma:

```text
Kali Linux
192.168.50.104
        │
        │ Rede local
        ▼
      pfSense
192.168.50.1
        │
        ▼
Windows 8.1
192.168.50.105
```

A máquina Kali Linux foi utilizada para executar o SEToolkit.

A máquina Windows 8.1 foi utilizada exclusivamente como máquina de teste dentro da rede controlada.

---

## Metodologia do laboratório

### 1. Acesso administrativo

Foi utilizado o comando:

```bash
sudo su
```

### 2. Inicialização do SEToolkit

O SEToolkit foi iniciado utilizando:

```bash
setoolkit
```

### 3. Seleção do tipo de ataque

Foi selecionada a opção:

```text
Social-Engineering Attacks
```

### 4. Seleção do vetor

Foi selecionada a opção:

```text
Website Attack Vectors
```

### 5. Método utilizado

Foi selecionada a opção:

```text
Credential Harvester Attack Method
```

### 6. Método de clonagem

Foi selecionada a opção:

```text
Site Cloner
```

### 7. Identificação do endereço IP

O endereço IP da máquina Kali Linux foi identificado utilizando:

```bash
ip addr
```

Endereço identificado:

```text
192.168.50.104
```

### 8. Página utilizada no teste

O teste foi realizado utilizando a página de autenticação:

```text
https://github.com/login
```

A página foi utilizada exclusivamente para fins educacionais e de análise em um ambiente controlado.

Nenhuma conta real foi utilizada durante o laboratório.

---

## Resultado do laboratório

O SEToolkit foi iniciado com sucesso e o servidor do laboratório ficou disponível na rede local.

A máquina Windows 8.1 conseguiu acessar a página disponibilizada pela máquina Kali Linux.

O teste permitiu observar:

- O funcionamento do método Site Cloner;
- A comunicação entre as máquinas da rede;
- O carregamento da página no ambiente de laboratório;
- O comportamento das requisições HTTP;
- Os riscos relacionados à inserção de informações em páginas não verificadas;
- A importância da validação de URLs antes do uso de credenciais.

Foram utilizados somente dados fictícios durante os testes.

---

## Evidências

### Endereço IP do Kali Linux

![IP do Kali](images/01-kali-ip.png)

### SEToolkit

![Menu do SEToolkit](images/02-setoolkit-menu.png)

### Website Attack Vectors

![Website Attack Vectors](images/03-web-attack-vectors.png)

### Credential Harvester

![Credential Harvester](images/04-credential-harvester.png)

### Site Cloner

![Site Cloner](images/05-site-cloner.png)

### Teste no Windows

![Teste realizado no Windows](images/06-teste-windows.png)

### Resultado da Captura

A imagem abaixo apresenta o resultado obtido durante o teste realizado no ambiente controlado.

Foram utilizados somente dados fictícios, e nenhuma credencial real foi utilizada, armazenada ou publicada.

![Resultado da captura](images/07-resultado-captura.png)

---

## Análise defensiva

O laboratório demonstrou como páginas de autenticação podem ser utilizadas para tentar induzir usuários a fornecer informações.

Algumas medidas de proteção incluem:

- Verificar cuidadosamente a URL antes de inserir credenciais;
- Utilizar autenticação multifator (MFA);
- Utilizar um gerenciador de senhas;
- Não reutilizar senhas;
- Desconfiar de links recebidos por mensagens não solicitadas;
- Verificar a identidade do site;
- Manter navegadores e sistemas atualizados;
- Utilizar soluções de segurança;
- Realizar treinamentos de conscientização.

---

## Conclusão

O laboratório permitiu compreender o funcionamento do SEToolkit e do método Site Cloner em um ambiente controlado.

A atividade demonstrou a importância da conscientização dos usuários, da verificação de endereços web e da utilização de mecanismos adicionais de proteção, como a autenticação multifator.

Também foi possível observar a importância de realizar testes de segurança somente em ambientes autorizados e documentar os resultados de forma responsável.

---

## Disclaimer

Este projeto foi desenvolvido exclusivamente para fins educacionais e de conscientização em segurança da informação.

Todos os testes foram realizados em ambiente controlado e autorizado.

Nenhuma credencial real foi utilizada, coletada, armazenada ou publicada.

O uso de técnicas de engenharia social contra sistemas, contas ou usuários sem autorização pode ser ilegal e causar danos.