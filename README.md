# Projeto Medusa - Testes de Força Bruta

## 1. Objetivo

Estudar e demonstrar o funcionamento de testes de força bruta utilizando a ferramenta Medusa em um ambiente virtual controlado.

## 2. Ambiente utilizado

- Kali Linux 2026.3
- Metasploitable 2
- DVWA (Damn Vulnerable Web Application)
- VirtualBox
- Rede Host-Only isolada

## 3. Ferramentas

- Nmap: identificação de portas e serviços.
- Medusa: testes de autenticação.
- FTP: serviço utilizado no primeiro teste.
- DVWA: aplicação web vulnerável utilizada no segundo teste.

## 4. Etapas realizadas

### 4.1 Reconhecimento

Foi utilizado o Nmap para identificar os serviços disponíveis no Metasploitable 2.

Foram identificados FTP na porta 21, HTTP na porta 80 e Samba nas portas 139 e 445.

### 4.2 Teste FTP

Foi utilizado o módulo FTP do Medusa para testar uma lista controlada de senhas.

Resultado: credencial encontrada para o usuário msfadmin.

### 4.3 Teste HTTP com DVWA

Foi utilizado o módulo web-form do Medusa no módulo Brute Force do DVWA, configurado com nível de segurança Low.

O formulário utilizava o método GET e os campos username e password.

Resultado: credencial encontrada para o usuário admin.

## 5. Escopo e limitações

O reconhecimento identificou também os serviços Samba nas portas 139 e 445. Nesta execução, o SMB foi apenas identificado; não foi realizado password spraying nem enumeração de usuários nesse serviço. Portanto, não há resultado de autenticação SMB a apresentar.

As credenciais válidas dos testes FTP e DVWA foram mascaradas nos arquivos de resultados e nas evidências destinadas à publicação. A wordlist pública mantém apenas exemplos de tentativas que não validaram o acesso; os valores de credenciais bem-sucedidas foram omitidos. Os nomes de usuário e o endereço IP privado exibidos correspondem ao laboratório descrito.

## 6. Medidas de proteção

- Utilizar senhas fortes e exclusivas.
- Implementar limites de tentativas de autenticação.
- Adotar autenticação multifator.
- Monitorar registros de acesso.
- Utilizar conexões criptografadas.
- Bloquear ou atrasar tentativas suspeitas.

## 7. Conclusão

O laboratório permitiu compreender o funcionamento dos testes de força bruta, a utilização da ferramenta Medusa e os riscos associados ao uso de senhas fracas.

Todos os testes foram realizados em ambiente virtual isolado, com finalidade educacional.


## 8. Segurança e privacidade das evidências

Antes da publicação, foram ocultadas as senhas exibidas nos logs e capturas de tela, assim como o endereço MAC da interface virtual. Cookies e tokens de sessão não devem ser publicados; a captura do DVWA mostra apenas a referência à variável de cookie, não seu valor. As evidências foram preservadas para demonstrar os procedimentos e os resultados sem divulgar as credenciais utilizadas.
