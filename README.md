# 🔒 Gerador de Senhas Seguro (Client-Side)

> Uma ferramenta open-source, focada em privacidade, para gerar senhas fortes diretamente no seu navegador.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Active-success)]()
[![Security](https://img.shields.io/badge/Security-Client--Side-blue)]()

## 🔗 [Clique aqui para acessar a Ferramenta Online](https://jandersonjbs.github.io/GeradorSenhaLocal/)

---

## 🛡️ Sobre o Projeto

Este projeto foi desenvolvido com um princípio fundamental: **Zero Trust**. Em um cenário onde vazamentos de dados são constantes, utilizar geradores de senha online que processam dados no servidor pode ser um risco.

O **Gerador de Senhas Seguro** roda 100% no lado do cliente (Client-Side). Isso significa que:
1. Nenhuma senha gerada jamais sai do seu dispositivo.
2. Não há banco de dados ou logs de servidor.
3. O código é aberto e auditável por qualquer especialista em segurança.

## 🚀 Funcionalidades

- **Geração Criptograficamente Segura:** Utiliza a API nativa `window.crypto.getRandomValues()` em vez de `Math.random()`, garantindo entropia real para as senhas.
- **Totalmente Personalizável:** Escolha o comprimento, inclusão de maiúsculas, minúsculas, números e símbolos.
- **Medidor de Força:** Algoritmo visual que avalia a complexidade da senha em tempo real.
- **Interface Dark Mode:** Design moderno e focado na usabilidade.
- **Privacidade Total:** Funciona offline após o carregamento inicial.

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico**
- **CSS3 Moderno** (Variáveis, Flexbox, Design Responsivo)
- **Vanilla JavaScript** (Sem dependências externas para garantir leveza e segurança)

## 💻 Como rodar localmente

Se você preferir rodar direto da sua máquina sem acessar o link:

1. Clone este repositório:
   ```bash
   git clone [https://github.com/JandersonJBS/GeradorSenhaLocal.git](https://github.com/JandersonJBS/GeradorSenhaLocal.git)
