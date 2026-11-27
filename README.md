[README.md](https://github.com/user-attachments/files/35491801/README.md)
# 🎟️ Campus Pass

> **Seu próximo rolê está a um clique.**
> Plataforma de venda de ingressos para festas e eventos universitários, com preço transparente, pagamento por Pix, cartão ou boleto e ingresso digital com QR Code.

🔗 **Demo:** [passcampus.netlify.app](https://passcampus.netlify.app)

---

## 💡 O problema

Comprar ingresso de festa universitária ainda é bagunçado: grupos de mensagens, listas improvisadas e links que ninguém sabe se são confiáveis. O Campus Pass centraliza tudo em um só lugar, com compra simples, segura e feita para a vida no campus.

## ✨ Funcionalidades

| Área | O que faz |
|---|---|
| **Vitrine de eventos** | Carrossel de destaques, grade de eventos e busca por nome |
| **Cadastro e login** | Validação de campos em tempo real, mostrar/ocultar senha, e-mail da universidade |
| **Compra de ingressos** | Escolha de categoria (Pista, VIP, Camarote) e quantidade, com resumo do pedido |
| **Preço transparente** | Subtotal, taxa de serviço (10%) e total exibidos antes de pagar |
| **Pagamento** | Abas para Pix (QR Code + copia e cola), Cartão (pré-visualização ao vivo, parcelas) e Boleto |
| **Meus ingressos** | Lista de ingressos comprados, com QR Code ampliável para a portaria |
| **Reembolso** | Formulário que calcula se a compra está dentro do prazo de 7 dias de arrependimento |
| **Central de suporte** | FAQ com busca e filtro por assunto, formulário de contato e canal para denunciar golpes |
| **Institucional** | Sobre nós, Trabalhe conosco (vagas e banco de talentos) e Termos de Uso |
| **Tema claro/escuro** | Alternância manual, com a escolha salva no navegador |

## 🎨 Identidade visual

- **Tipografia:** Bricolage Grotesque (títulos) e DM Sans (texto)
- **Paleta:** azul `#1E90FF`, rosa `#FF4F8B`, amarelo `#FFEB3B`, verde `#00FF85`, noite `#1B1536` e papel `#F0F0F0`
- **Design tokens:** todas as cores, sombras e estados são variáveis CSS, o que permite trocar de tema sem duplicar estilos
- **Logo e favicon** em SVG, com cores que se adaptam ao tema
- **Acessibilidade:** carrossel com `aria-roledescription`, botões com `aria-label`, respeito a `prefers-reduced-motion` e navegação por teclado

## 🛠️ Tecnologias

- **HTML5** semântico
- **CSS3** (variáveis, grid, flexbox, tema claro/escuro)
- **JavaScript puro** (vanilla), sem frameworks nem build
- **localStorage** para persistência no navegador
- **Netlify** para hospedagem

## 📁 Estrutura

```
CampusPass/
├── index.html              # Home: carrossel + eventos
├── login.html              # Entrar
├── cadastro.html           # Criar conta
├── comprar.html            # Seleção de ingressos + pagamento
├── meus-ingressos.html     # Ingressos com QR Code
├── reembolso.html          # Pedido de reembolso
├── central-de-suporte.html # FAQ + contato
├── sobre-nos.html
├── trabalhe-conosco.html
├── termos.html
├── index.js                # Lógica de todas as páginas
├── styles.css              # Estilos e design tokens
├── logo.svg
└── favicon.svg
```

Todas as páginas usam o mesmo `index.js`. Cada uma é identificada pelo atributo `data-page` no `<body>`, que ativa apenas a lógica daquela tela. Cabeçalho e rodapé são montados via JavaScript, para não repetir código.

## ▶️ Como rodar

Não precisa instalar nada.

```bash
# 1. Clone o repositório
git clone https://github.com/highestnote9005/CampusPass.git
cd CampusPass

# 2. Abra com um servidor estático, por exemplo:
npx serve .
# ou use a extensão Live Server do VS Code (porta 5501)
```

Ou abra o `index.html` direto no navegador.

## 🔄 Fluxo do usuário

```
Cadastro → Login → Escolher evento → Selecionar ingressos
        → Pagar (Pix / Cartão / Boleto) → Meus ingressos (QR Code)
        → (se necessário) Reembolso / Suporte
```

## ⚠️ Limitações atuais (protótipo)

Este é um protótipo front-end. Para uma versão de produção, seria preciso:

- [ ] **Back-end e banco de dados.** Hoje usuários, ingressos e pedidos ficam no `localStorage` do navegador
- [ ] **Autenticação real.** As senhas são guardadas sem criptografia, apenas para demonstração
- [ ] **Gateway de pagamento.** Pix, cartão e boleto são simulados
- [ ] **Envio de e-mail** com o ingresso e o boleto
- [ ] **Validação de QR Code** na portaria (leitor para organizadores)
- [ ] **Painel do organizador** para cadastrar e gerenciar eventos
- [ ] **Login social** (os botões Google e Apple ainda são visuais)
- [ ] **Recuperação de senha**

## 🗺️ Próximos passos

1. API e banco de dados (autenticação, eventos, pedidos)
2. Integração com meio de pagamento real
3. Área do organizador e app de check-in na portaria
4. Eventos por universidade e filtros por data, curso e preço

## 👥 Equipe

<!-- Preencha com os nomes e papéis -->
- Gregory Alencar, Front-End
- Gregory Alencar, Back-End
- Gregory Alencar, Design
- 
## 📄 Licença

Projeto acadêmico.
