# 1. Introdução
## 1.1 Finalidade
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da entrega e posse das chaves dos setores em escola.
## 1.2 Escopo

# 2. Visão dos Casos de Uso

![image](https://github.com/juliainfo2b/controle_de_chaves/assets/144709118/a24a62f6-f1ba-4956-bf45-9b91c4cb112c)
## 2.1 Atores de Casos de Uso
| Ator | Descrição |
|---------- | ---------- |
| Coordenador | Cadastra os dados do corpo docente e discente, consulta a posse das chaves |
| Professor | Autorização e solicitação de chaves |
| Vigilante | Registra a posse das chaves |
| Usuário | Intercede a posse das chaves |
## 2.2 Descrições de Casos de Uso
| Caso de uso | Descrição |
|---------- | ---------- |
| Login| Usuário informar matricula e senha para entrar no sistema|
| Transferir chaves | Autorização e solicitação de chaves |
| Pesquisar posse de chaves| Registra a posse das chaves |
| Cadastrar a posse da chave | Intercede a posse das chaves |
| Devolver chave| Intercede a posse das chaves |
# 3. Visão Lógica
## 3.1 Classe
![image](https://github.com/juliainfo2b/controle_de_chaves/assets/144709118/48e15f84-2ab3-418a-8097-286ad9790b74)

## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

## 3.2.1 Cartão CRC
![jl](https://github.com/juliainfo2b/controle_de_chaves/assets/144709118/54aef8a5-358d-4077-8b9f-d60dfcb6bf55)

## 3.2.2 Lógica das Responsabilidades
**Classe:** Posse

**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados recebidos.
* Criar um objeto chave com os dados recebidos.
* Verificar se o usuário e chave existem.
* Verificar se a chave está disponível para uma nova posse.
* Verificar se o usuário tem autorização para receber a posse da chave.