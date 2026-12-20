# 🔐 Projeto Medusa — Auditoria de Segurança e Simulação de Ataques Brute Force

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Medusa](https://img.shields.io/badge/Medusa-Password_Auditing-red?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-Network_Scanning-blue?style=for-the-badge&logo=linux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualization-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da **Digital Innovation One (DIO)**, com o objetivo de estudar e demonstrar o funcionamento de ataques de força bruta (*Brute Force*) em ambientes virtuais controlados.

A atividade explora a utilização do **Kali Linux**, da ferramenta **Medusa** e de ambientes vulneráveis para compreender como tentativas automatizadas de autenticação podem comprometer serviços que utilizam credenciais fracas.

Além da execução dos testes, o projeto apresenta os resultados obtidos, evidências práticas e medidas de prevenção contra esse tipo de ameaça.

> **Objetivo principal:** compreender o funcionamento dos ataques de força bruta e desenvolver conhecimentos sobre auditoria de segurança, identificação de vulnerabilidades e proteção de mecanismos de autenticação.

---

## 📑 Sumário

1. [Objetivos de aprendizagem](#-objetivos-de-aprendizagem)
2. [Ambiente de laboratório](#-ambiente-de-laboratório)
3. [Ferramentas utilizadas](#-ferramentas-utilizadas)
4. [Metodologia e testes realizados](#-metodologia-e-testes-realizados)
5. [Resultados obtidos](#-resultados-obtidos)
6. [Evidências dos testes](#-evidências-dos-testes)
7. [Limitações do projeto](#-limitações-do-projeto)
8. [Medidas de mitigação](#-medidas-de-mitigação)
9. [Principais aprendizados](#-principais-aprendizados)
10. [Considerações finais](#-considerações-finais)

---

## 🎯 Objetivos de aprendizagem

Durante o desenvolvimento deste laboratório, foram trabalhados os seguintes conceitos:

- Compreender o funcionamento de ataques de força bruta.
- Conhecer a ferramenta Medusa e suas aplicações em auditorias de autenticação.
- Identificar portas e serviços disponíveis utilizando Nmap.
- Simular tentativas automatizadas de autenticação em serviços FTP e aplicações web.
- Compreender os riscos associados ao uso de senhas fracas.
- Identificar medidas de prevenção contra ataques de força bruta.
- Desenvolver documentação técnica e organizar evidências de testes de segurança.

---

## 🖥️ Ambiente de laboratório

Os experimentos foram realizados em um ambiente virtualizado, utilizando máquinas virtuais e uma rede isolada do ambiente externo.

| Componente | Descrição |
|---|---|
| Sistema operacional | Kali Linux 2026.3 |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| Virtualização | Oracle VirtualBox |
| Configuração de rede | Host-Only |
| Ferramenta de auditoria | Medusa |
| Ferramenta de reconhecimento | Nmap |

### Topologia do laboratório

O ambiente foi organizado com o Kali Linux como máquina de testes e o Metasploitable 2 como alvo vulnerável.

A aplicação DVWA foi utilizada para simular tentativas de autenticação em formulários web.

A configuração Host-Only permitiu a comunicação entre as máquinas virtuais em uma rede controlada.

---

## 🛠️ Ferramentas utilizadas

### 1. Kali Linux

Distribuição Linux voltada para testes de segurança da informação, auditoria e análise de vulnerabilidades.

### 2. Medusa

Ferramenta utilizada para realizar testes automatizados de autenticação em diferentes serviços e protocolos.

Neste projeto, foi utilizada para testar autenticações em FTP e formulários web.

### 3. Nmap

Ferramenta de reconhecimento de rede utilizada para identificar portas abertas e serviços disponíveis no ambiente de laboratório.

### 4. Metasploitable 2

Máquina virtual intencionalmente vulnerável, utilizada como alvo para atividades práticas de segurança.

### 5. DVWA

Aplicação web vulnerável desenvolvida para fins educacionais, permitindo estudar diferentes falhas de segurança em aplicações web.

---

## 🔬 Metodologia e testes realizados

### 1. Reconhecimento de serviços com Nmap

Inicialmente, foi realizado o reconhecimento do ambiente para identificar os serviços disponíveis na máquina Metasploitable 2.

Foram identificados os seguintes serviços:

| Porta | Serviço | Finalidade |
|---|---|---|
| 21 | FTP | Transferência de arquivos |
| 80 | HTTP | Serviço web |
| 139 | Samba | Compartilhamento de arquivos |
| 445 | SMB | Compartilhamento de arquivos |

Essa etapa permitiu identificar os serviços disponíveis e selecionar os cenários para os testes seguintes.

### 2. Simulação de força bruta em FTP

Foi utilizado o módulo FTP do Medusa para testar uma lista controlada de senhas contra o serviço FTP disponível no Metasploitable 2.

O objetivo foi verificar se uma credencial fraca poderia permitir a autenticação no serviço.

**Resultado:** o Medusa identificou uma combinação válida de usuário e senha para o serviço FTP.

A credencial foi mascarada nos arquivos e nas capturas destinados à publicação.

### 3. Teste automatizado de autenticação no DVWA

Na segunda etapa, foi utilizada a aplicação DVWA para simular tentativas automatizadas de autenticação em um formulário web.

Configurações utilizadas:

| Parâmetro | Configuração |
|---|---|
| Aplicação | DVWA |
| Serviço | HTTP |
| Módulo Medusa | web-form |
| Método HTTP | GET |
| Campo de usuário | username |
| Campo de senha | password |
| Nível de segurança | Low |

**Resultado:** o Medusa identificou uma combinação válida de credenciais para a autenticação na aplicação.

O teste demonstrou como formulários web sem mecanismos adequados de proteção podem estar sujeitos a tentativas automatizadas de acesso.

---

## 📊 Resultados obtidos

| Etapa | Ferramenta | Resultado |
|---|---|---|
| Reconhecimento | Nmap | Serviços identificados |
| Teste FTP | Medusa | Autenticação válida identificada |
| Teste Web | Medusa + DVWA | Autenticação válida identificada |
| Reconhecimento SMB | Nmap | Serviços identificados nas portas 139 e 445 |

Os resultados demonstraram que mecanismos de autenticação sem proteção adequada podem ser comprometidos por tentativas automatizadas utilizando listas de senhas.

As credenciais encontradas foram mascaradas para preservar a segurança das evidências públicas.

---

## 📸 Evidências dos testes

As capturas de tela dos experimentos estão disponíveis na pasta [`evidencias/`](evidencias/).

### 01 — Reconhecimento com Nmap

![Reconhecimento Nmap](evidencias/01-nmap.png)

Identificação das portas e dos serviços disponíveis no ambiente de laboratório.

### 02 — Teste de força bruta em FTP

![Teste FTP com Medusa](evidencias/02-ftp-medusa.png)

Execução dos testes automatizados de autenticação no serviço FTP.

### 03 — Aplicação DVWA

![Formulário DVWA](evidencias/03-dvwa-formulario.png)

Interface utilizada para os testes de autenticação web.

### 04 — Teste de autenticação web com Medusa

![Medusa DVWA](evidencias/04-dvwa-medusa.png)

Evidência da execução dos testes automatizados no formulário DVWA.

---

## ⚠️ Limitações do projeto

Embora o reconhecimento inicial tenha identificado serviços Samba nas portas 139 e 445, o cenário de password spraying em SMB não foi executado nesta versão do laboratório.

Também não foi realizada enumeração de usuários SMB.

Portanto, os resultados apresentados para SMB se limitam à identificação dos serviços pelo Nmap.

Os testes efetivamente realizados foram:

- Reconhecimento de serviços com Nmap.
- Simulação de força bruta em FTP.
- Testes automatizados de autenticação no DVWA.

---

## 🛡️ Medidas de mitigação

Com base nos cenários estudados, algumas medidas podem reduzir os riscos associados a ataques de força bruta.

### Proteção de serviços FTP

- Desabilitar contas desnecessárias.
- Utilizar senhas fortes e exclusivas.
- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Restringir o acesso ao serviço por endereço de rede.
- Monitorar tentativas repetidas de autenticação.

### Proteção de aplicações web

- Implementar limitação de tentativas de login (*Rate Limiting*).
- Adotar atrasos progressivos após falhas consecutivas.
- Implementar autenticação multifator (MFA).
- Monitorar padrões suspeitos de autenticação.
- Utilizar HTTPS para proteger a comunicação.
- Evitar exposição de informações que facilitem a descoberta de credenciais.

### Proteção de serviços SMB

- Desabilitar versões inseguras ou obsoletas do protocolo, como SMBv1.
- Restringir o acesso às portas 139 e 445.
- Aplicar políticas de senhas fortes.
- Monitorar tentativas suspeitas de autenticação.
- Utilizar políticas adequadas de bloqueio de contas.

---

## 📚 Principais aprendizados

A realização deste projeto proporcionou uma compreensão mais prática sobre os riscos relacionados à autenticação e à utilização de senhas fracas.

Entre os principais aprendizados estão:

- A importância do reconhecimento de serviços antes de uma auditoria.
- O funcionamento da ferramenta Medusa em testes de autenticação.
- A utilização de wordlists em simulações controladas.
- Os riscos de serviços e aplicações sem mecanismos adequados de proteção.
- A importância da segurança em mecanismos de login.
- A necessidade de documentar resultados e preservar informações sensíveis.

Também foi possível compreender que a identificação de uma vulnerabilidade é apenas uma parte do processo de segurança: propor medidas de prevenção é igualmente importante.

---

## 🔒 Segurança e responsabilidade

Todos os testes foram realizados em ambiente virtual isolado, com finalidade exclusivamente educacional.

As credenciais identificadas durante os experimentos foram mascaradas nos arquivos e nas evidências destinados à publicação.

Este projeto não tem como objetivo incentivar acessos não autorizados, mas demonstrar conceitos de auditoria e conscientização em segurança da informação.

**Os procedimentos apresentados devem ser reproduzidos somente em ambientes próprios ou com autorização explícita.**

---

## 🏁 Considerações finais

O desenvolvimento deste laboratório permitiu explorar, na prática, conceitos fundamentais de segurança da informação, especialmente relacionados a mecanismos de autenticação e ataques de força bruta.

A utilização conjunta do Kali Linux, Medusa, Nmap, Metasploitable 2 e DVWA possibilitou compreender diferentes etapas de uma atividade de auditoria de segurança, desde o reconhecimento inicial até a identificação de credenciais vulneráveis.

Além do aprendizado técnico, o projeto contribuiu para o desenvolvimento de habilidades de documentação, análise de resultados e identificação de medidas preventivas.

Este trabalho representa mais uma etapa da minha jornada de aprendizado na área de **Segurança da Informação e Cibersegurança**.

---

### 👨‍💻 Projeto desenvolvido para fins educacionais

**Plataforma:** Digital Innovation One (DIO)  
**Tema:** Criando um Ataque Brute Force de senhas com Medusa e Kali Linux  
**Área de estudo:** Segurança da Informação | Cibersegurança

