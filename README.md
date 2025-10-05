# Projeto Web - Formulário de Cadastro e Login

Este projeto é uma aplicação web simples que possui **formulário de cadastro** e **formulário de login**, com validação de campos em tempo real, máscara de telefone, feedback visual de erros e simulação de envio de dados.

---

## Funcionalidades

- Cadastro de usuário com campos:
  - Nome completo
  - E-mail
  - Telefone (com máscara automática)
  - Senha
  - Confirmação de senha
- Login de usuário com campos:
  - E-mail
  - Senha
- Validação em tempo real de todos os campos
- Feedback visual de erros
- Simulação de envio de dados com exibição no console
- Scroll suave na navegação
- Menu mobile responsivo

---

## Alterações realizadas no projeto

- Corrigido o **ID dos inputs de login** para que o JavaScript reconheça corretamente os elementos:
  - `loginEmailCustom` para o input de e-mail
  - `loginPasswordCustom` para o input de senha
  - IDs de erro: `loginEmailError` e `loginPasswordError`
- Ajustada a função `handleLogin` para utilizar os novos IDs, evitando `null`.
- Corrigido o listener de submit do login, que agora é adicionado corretamente no `DOMContentLoaded`.
- Validação de login reforçada:
  - Verifica se o e-mail é válido
  - Verifica se a senha possui ao menos 6 caracteres
- Mantido o formulário de cadastro funcionando com validação de campos, máscara de telefone e feedback de erro.

---

## Como baixar e executar o projeto

### 1. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/danilohsaraiva/trabalho-web.git
```

### 2. Adicionar o remote (opcional, caso queira conectar outro repositório)

```bash
cd trabalho-web
git remote add origin https://github.com/danilohsaraiva/trabalho-web.git
```

### 3. Abrir o projeto

- Abra o arquivo `index.html` no navegador de sua preferência.
- O JavaScript está incluso no arquivo `script.js` (ou equivalente) e será carregado automaticamente.
- Use o console do navegador (F12) para visualizar os dados simulados de envio do formulário.

---

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (ES6+)

---

## Observações

- O projeto não possui backend real; o envio de dados é simulado e exibido no console.
- Todos os formulários são validados antes do envio.
- O projeto é responsivo e possui menu mobile funcional.

---

## Contato

- GitHub: [danilohsaraiva](https://github.com/danilohsaraiva)