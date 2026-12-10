# 📅 Agendjá - Front-end

Projeto desenvolvido em equipe como parte do Projeto Integrador 2 (PI2). Apresentando uma interface para o sistema **AgendJá** voltado ao agendamento de serviços, permitindo o acesso de clientes e profissionais

## 🚀 Tecnologias Utilizadas

- **HTML:** Estruturação das telas.
- **CSS:** Estilização das telas.
- **JavaScript:** Lógica de trocas de telas e validações.

## 🛠️ Funcionalidades implementadas
### Cliente
- Cadastro de usuário.
- Login.
- Visualização do perfil cliente.
- Busca e seleção de serviços.
- Consulta de disponibilidade e orçamento.
- Realização de agendamento.
- Visualização de serviços agendados.
- Cancelamento de agendamento.
- Avaliação do serviço.
- Redefinição de senha pela tela de perfil.
- Redefinição de senha pela tela de login.
- Edição dos dados.
- Exclusão de conta.

### Profissional
- Cadastro de profissional.
- Login.
- Visualização do perfil profissional.
- Definição de disponibilidade e orçamento.
- Visualização de serviços agendados.
- Cancelamento de agendamento.
- Visualização das avaliações recebidas.
- Redefinição de senha pela tela de perfil do profissional.
- Redefinição de senha pela tela de login.
- Edição dos dados.
- Exclusão de conta.

## 🖥️ Telas do sistema

- Tela inicial.
- Telas de cadastro (cliente/profissional).
- Tela de login.
- Telas de recuperação de senha (pela tela de login).
- Tela de perfil do cliente.
- Tela de perfil do profissional.
- Telas de redefinição de senha (com usuário logado).
- Tela de busca e seleção de serviços.
- Tela de agendamentos.
- Tela de avaliações.

## Validações implementadas
- validarCPF(): Verifica se o CPF possui 11 dígitos numéricos e bloqueia sequências de números repetidos.
- validarTelefone(): Verifica se o telefone possui 10 ou 11 dígitos numéricos, aceitando formatação.
- validarCamposVazios(): Verifica se os campos obrigatórios foram preenchidos.
- validarNome(): Permite letras, espaços, hífens e apóstrofos no nome.
- validarSenha(): Aceita no mínimo 6 caracteres.

## 📂 Próximas etapas
- [ ] Publicação na plataforma Vercel.

## Observação importante:
Esse front-end está integrado à API do AgendJá, desenvolvida com Node.js e Express, com publicação no Render.