# 💇🏻‍♀️ Conceição Studio – Sistema Monolítico (Projeto Integrador III)

Este repositório apresenta um **protótipo navegável** de um sistema monolítico desenvolvido para fins acadêmicos, como parte do **Projeto Integrador III** do curso de Análise e Desenvolvimento de Sistemas (PUC Goiás).

O sistema simula o funcionamento de uma aplicação administrativa utilizada pelo **Conceição Studio de Beleza**, salão real localizado no Setor Pedro Ludovico (Goiânia), em atividade há mais de 30 anos.

> ⚠️ **Aviso:** Este sistema não possui backend funcional. Todo o conteúdo é fictício e serve exclusivamente para demonstração da arquitetura monolítica e suas limitações.

---

## 🎯 Objetivo do Projeto

O propósito deste protótipo é **representar um sistema monolítico tradicional**, implementado com:

- HTML + CSS + Bootstrap  
- PHP e MySQL (simulados conceitualmente)  
- Estrutura acoplada entre frontend, lógica de negócio e acesso a dados  

Além de servir como base para comparação com a **versão posterior em microsserviços**, que será desenvolvida como evolução arquitetural proposta no Projeto Integrador.

---

## 🧱 Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **Bootstrap 4** 
- **JavaScript/Bootstrap Collapse** 
- **GitHub Pages**

---

## 🌐 Demonstração (GitHub Pages)

Acesse o sistema navegável pelo link:

👉 **http://felbart.github.io/conceicaoold/**

---

## 📌 Funcionalidades Simuladas

O sistema inclui telas representando módulos básicos de gestão:

### ✔ **Login**
- Tela inicial com validação fictícia  
- Informações sobre o caráter acadêmico do projeto  

### ✔ **Dashboard**
- Visão geral do dia  
- Indicadores simples e atalho para funcionalidades  

### ✔ **Clientes**
- Lista e busca de clientes  
- Campos de exemplo (telefone, e-mail, observações)  

### ✔ **Agenda**
- Agendamentos do dia  
- Filtros por data, profissional e status  

### ✔ **Profissionais**
- Cadastro e consulta de profissionais  
- Especialidades e disponibilidade  

### ✔ **Atendimentos / Caixa**
- Registros financeiros simples  
- Controle de valores pagos e pendentes  

### ✔ **Relatórios**
- Consulta de atendimentos por período  
- Simulação de exportação (PDF/CSV)  

---

## 📁 Estrutura de Pastas


---

## 📱 Layout Responsivo

O sistema utiliza recursos do Bootstrap para:

- Responsividade nativa  
- Navbar lateral que colapsa em telas pequenas  
- Menu mobile ativado por botão “☰”  
- Layout fluido no conteúdo principal  

---

## ⚠️ Limitações do Protótipo

Por se tratar de um sistema monolítico para fins educacionais:

- Não há integração com backend real  
- Não existe persistência de dados  
- Não há validação de autenticação  
- Não são executadas regras de negócio reais  

Essas limitações são deliberadas para ilustrar os **problemas comuns de acoplamento** encontrados em arquiteturas monolíticas.

---

## 🚀 Próximos Passos (Evolução do Projeto)

Como parte da entrega do Projeto Integrador, este protótipo servirá de base para:

1. **Refatoração para uma arquitetura em microsserviços**, com:
   - API Gateway  
   - Serviços independentes (Auth, Agenda, Clientes, Caixa, Notificações)  
   - Banco de dados isolado por contexto  

2. **Reimplementação moderna**:
   - Frontend em **Next.js**
   - Backend com serviços separados
   - Deploy modular

---

## 👨🏻‍🎓 Autor

**Felipe Leite**  
Projeto Integrador III — PUC Goiás  
GitHub: https://github.com/felbart  
LinkedIn: https://linkedin.com/in/felbart

---

## 📄 Licença

Este projeto é destinado **exclusivamente para fins educacionais**.  
Não representa um sistema comercial real.

