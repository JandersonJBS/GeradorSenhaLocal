# 🔒 Gerador de Senhas Seguro (Execução Local)

> Uma ferramenta open-source focada em privacidade. Gere senhas fortes diretamente no seu computador, sem enviar dados para a internet.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Security](https://img.shields.io/badge/Security-Client--Side-blue)]()
[![Offline Ready](https://img.shields.io/badge/Offline-Ready-green)]()

---

## 🛡️ Por que usar localmente?

Este projeto segue o princípio de **Zero Trust**. Para garantir absoluta privacidade, este gerador foi desenhado para ser baixado e executado offline no seu próprio navegador.

Isso garante que:
1.  **Zero Tráfego de Rede:** Nenhuma senha gerada jamais sai do seu dispositivo.
2.  **Auditável:** Você tem acesso total ao código que está executando (apenas HTML, CSS e JS puro).
3.  **Segurança Criptográfica:** Utiliza a API `window.crypto.getRandomValues()` do seu navegador para gerar entropia real, superior ao `Math.random()` comum.

---

## 📥 Como Baixar e Usar

Você não precisa instalar nada. Basta baixar o arquivo e abrir.

### Opção 1: Para usuários em geral (Recomendado)
1.  Role até o topo desta página.
2.  Clique no botão verde **<> Code**.
3.  Selecione **Download ZIP**.
4.  No seu computador, extraia a pasta.
5.  Dê dois cliques no arquivo `index.html`.
6.  O gerador abrirá no seu navegador padrão e estará pronto para uso.

### Opção 2: Para Desenvolvedores (Via Terminal)
```bash
git clone [https://github.com/JandersonJBS/GeradorSenhaLocal.git](https://github.com/JandersonJBS/GeradorSenhaLocal.git)
cd GeradorSenhaLocal
# Abra o index.html no seu navegador
