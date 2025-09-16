# 🌐 Tradução Automática de Artigos Técnicos com Azure AI

Este projeto demonstra como desenvolver uma **solução de tradução automática** de artigos técnicos utilizando os serviços do **Azure AI**, com foco em:

- **Precisão terminológica**
- **Preservação de contexto técnico**
- **Acessibilidade multilíngue a conteúdos especializados**

## 🚀 Objetivo

Facilitar o acesso a artigos técnicos em diferentes idiomas, garantindo que termos específicos de domínio (como engenharia, medicina, TI, etc.) sejam traduzidos corretamente, mantendo o sentido original e o contexto técnico.

## 🧠 Tecnologias Utilizadas

- **Azure AI Translator** (Cognitive Services)
- **Azure Functions** (para orquestração)
- **Azure Blob Storage** (armazenamento de artigos)
- **Azure Key Vault** (segurança de credenciais)
- **Azure Logic Apps / Durable Functions** (opcional para automação)
- **Azure DevOps** (CI/CD)
- **Python / Node.js** (linguagem da função, conforme preferência)

## 🗂️ Estrutura do Projeto

```
/src
  └── translator_function/
      ├── main.py
      ├── requirements.txt
      └── config.json
/articles
  └── input/
  └── output/
infra/
  └── bicep/terraform/arm-templates
README.md
```

## ⚙️ Funcionalidades

- Upload de artigos técnicos em `.txt`, `.docx` ou `.pdf`
- Detecção automática de idioma
- Tradução com preservação de termos técnicos
- Armazenamento da versão traduzida
- Logs e métricas via Azure Monitor

## 🧪 Como Executar Localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/azure-ai-translator.git
   cd azure-ai-translator
   ```

2. Configure as variáveis de ambiente:
   - `AZURE_TRANSLATOR_KEY`
   - `AZURE_TRANSLATOR_ENDPOINT`
   - `AZURE_STORAGE_CONNECTION_STRING`

3. Instale as dependências:
   ```bash
   pip install -r src/translator_function/requirements.txt
   ```

4. Execute a função localmente:
   ```bash
   func start
   ```

## ☁️ Deploy no Azure

Você pode usar o Azure CLI ou pipelines do Azure DevOps para fazer o deploy da função e dos recursos de infraestrutura. Um exemplo de script Bicep está disponível em `/infra`.

## 📌 Considerações Técnicas

- O projeto pode ser estendido com **glossários personalizados** no Azure Translator para melhorar a precisão terminológica.
- É possível integrar com **Azure OpenAI** para pós-processamento e refinamento da tradução.
- Suporte a múltiplos formatos de entrada pode ser adicionado com Azure Form Recognizer.

## 📄 Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
