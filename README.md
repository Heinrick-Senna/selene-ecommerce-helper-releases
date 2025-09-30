<div align="center">

# 📦 Selene Ecommerce Helper

### Gerenciador de Pedidos e Etiquetas para E-commerce

[![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/releases)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[Download](#-download) • [Funcionalidades](#-funcionalidades) • [Instalação](#-instalação) • [Configuração](#-configuração) • [Suporte](#-suporte)

</div>

---

## 📖 Sobre

**Selene Ecommerce Helper** é uma aplicação desktop desenvolvida para simplificar e automatizar o gerenciamento de pedidos de e-commerce integrados com a plataforma **Yampi** e os serviços dos **Correios**.

Com uma interface moderna e intuitiva, a aplicação permite:
- Visualizar e gerenciar pedidos da sua loja
- Gerar pré-postagens nos Correios (PAC e SEDEX)
- Criar e baixar etiquetas de envio em lote
- Acompanhar o status das entregas
- Exportar relatórios em PDF

---

## ✨ Funcionalidades

### 🛒 **Gerenciamento de Pedidos**
- Visualização completa dos pedidos da plataforma Yampi
- Filtros avançados por status, data e cliente
- Interface paginada para navegação eficiente
- Detalhamento completo de cada pedido

### 📮 **Integração com Correios**
- Geração automática de pré-postagens
- Suporte para PAC e SEDEX
- Download de etiquetas em PDF
- Mesclagem de múltiplas etiquetas em um único arquivo
- Atualização automática de códigos de rastreamento

### ⚙️ **Configurações Flexíveis**
- Configuração de credenciais Yampi
- Configuração de contrato e cartão postagem dos Correios
- Gerenciamento de dados do remetente
- Persistência local de configurações

### 🔄 **Atualizações Automáticas**
- Sistema de atualização integrado
- Notificações de novas versões
- Download e instalação automática

---

## 💾 Download

### Última Versão: **v0.1.0**

<div align="center">

| Plataforma | Arquivo | Tamanho |
|------------|---------|---------|
| Windows 64-bit | [Selene-Ecommerce-Helper-v0.1.0.exe](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/releases/latest) | ~15 MB |

</div>

> 💡 **Nota:** A aplicação requer Windows 10 ou superior.

---

## 🚀 Instalação

### Requisitos do Sistema
- **Sistema Operacional:** Windows 10/11 (64-bit)
- **Memória RAM:** Mínimo 4 GB
- **Espaço em Disco:** 100 MB disponíveis
- **Conexão com Internet:** Necessária para sincronização

### Passos para Instalação

1. **Baixe o instalador** da [página de releases](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/releases/latest)

2. **Execute o arquivo** `.exe` baixado

3. **Siga o assistente de instalação:**
   - Aceite os termos de uso
   - Escolha o diretório de instalação (opcional)
   - Aguarde a conclusão da instalação

4. **Inicie a aplicação** através do atalho criado na área de trabalho ou menu iniciar

---

## ⚙️ Configuração

### Primeira Utilização

Ao abrir a aplicação pela primeira vez, você precisará configurar:

#### 1️⃣ **Credenciais Yampi**
```
- Acesse: Dashboard > Configurações
- Insira seu Token de API da Yampi
- Insira o Alias da sua loja
- Salve as configurações
```

#### 2️⃣ **Dados dos Correios**
```
- Acesse: Dashboard > Configurações
- Preencha:
  • Número do Contrato
  • Cartão Postagem
  • Usuário da API
  • Chave de Acesso
- Configure os dados do remetente
```

#### 3️⃣ **Sincronização**
```
- Retorne ao Dashboard principal
- Clique em "Sincronizar Pedidos"
- Aguarde o carregamento dos dados
```

---

## 📚 Guia de Uso

### Gerando Etiquetas de Envio

1. Acesse **Dashboard > Etiquetas**
2. Selecione os pedidos desejados
3. Escolha o tipo de serviço (PAC ou SEDEX)
4. Clique em "Gerar Etiquetas"
5. Aguarde o processamento
6. As etiquetas serão baixadas automaticamente em PDF

### Visualizando Detalhes do Pedido

1. Na lista de pedidos, clique sobre o pedido desejado
2. Visualize informações completas:
   - Dados do cliente
   - Endereço de entrega
   - Itens do pedido
   - Histórico de status
   - Código de rastreamento (se disponível)

---

## 🛠️ Tecnologias

Esta aplicação foi desenvolvida com:

- **[Tauri](https://tauri.app/)** - Framework desktop moderno e seguro
- **[Next.js](https://nextjs.org/)** - Framework React para interface
- **[Rust](https://www.rust-lang.org/)** - Backend de alta performance
- **[Tailwind CSS](https://tailwindcss.com/)** - Estilização moderna

---

## 🔒 Segurança e Privacidade

- ✅ Todas as credenciais são armazenadas localmente de forma criptografada
- ✅ Comunicação com APIs através de HTTPS
- ✅ Não há coleta de dados pessoais
- ✅ Código-fonte disponível para auditoria

---

## 📝 Changelog

### v0.1.0 (Release Inicial)
- ✨ Integração completa com Yampi API
- ✨ Integração com API dos Correios
- ✨ Geração de etiquetas PAC e SEDEX
- ✨ Dashboard de gerenciamento de pedidos
- ✨ Sistema de configurações persistentes
- ✨ Atualizações automáticas

---

## ❓ Suporte

### Problemas Conhecidos

**P: A aplicação não inicia**
> R: Verifique se o Windows Defender não está bloqueando o aplicativo. Adicione uma exceção se necessário.

**P: Erro ao gerar etiquetas**
> R: Verifique se suas credenciais dos Correios estão corretas e se o contrato está ativo.

**P: Pedidos não aparecem**
> R: Confirme se o Token da Yampi está válido e se você tem permissões adequadas.

### Entre em Contato

- 🐛 **Reportar Bug:** [Abrir Issue](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/issues)
- 💡 **Sugerir Funcionalidade:** [Abrir Issue](https://github.com/Heinrick-Senna/selene-ecommerce-helper-releases/issues)
- 📧 **Email:** suporte@selenetech.com.br

---

## 📄 Licença

Este projeto está licenciado sob a **MIT License** - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🙏 Agradecimentos

Desenvolvido com ❤️ pela equipe **Selenetech** para facilitar o dia a dia dos lojistas brasileiros.

---

<div align="center">

**[⬆ Voltar ao topo](#-selene-ecommerce-helper)**

---

Made with ❤️ in Brazil 🇧🇷

</div>
