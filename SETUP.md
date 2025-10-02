## 📦 Instalação Rápida

<details>
<summary>📥 Como instalar o NodeJS?</summary>

- [COMO INSTALAR NODE JS NO WINDOWS?](https://youtu.be/-jft_9PlffQ)
</details>

```bash
npm i -g raveninsta          # ✅ Recomendado
npm install -g raveninsta    # ✅ Completo

# Após instalação, use em qualquer lugar:
raveninsta --help
```
<details>
<summary>📥 Instalação inicial (GIF)</summary>
 
![Raveninsta](https://github.com/ravenastar-js/raveninsta/blob/main/media/raveninsta.gif)
</details>

## 🔍 VERIFICAR INSTALAÇÃO
```bash
npm ls -g raveninsta         # ✅ Listar pacote
npm list -g raveninsta       # ✅ Completo
raveninsta --version         # ✅ Versão instalada
```

## 🗑️ DESINSTALAR GLOBALMENTE
```bash
npm un -g raveninsta         # ✅ Recomendado  
npm uninstall -g raveninsta  # ✅ Completo
npm remove -g raveninsta     # ✅ Alternativo
```

**💡 Dica:** Com a instalação global, você pode usar `raveninsta` de qualquer diretório no seu sistema.

> [!IMPORTANT]
> As pastas `📁 auth/` e `📁 perfis/` e seus respectivos `📄 arquivos` serão criados **no diretório atual** onde o comando for executado.
>
> 🔐 **Para sessões existentes:** Se você já fez login anteriormente, execute os comandos no mesmo diretório onde estão os arquivos de sessão para reutilizá-los.

## 🔑 Configuração Inicial

### Primeiro Uso - Login Necessário

```bash
raveninsta login
```

📝 **Processo de login:**
1. O navegador será aberto automaticamente na página de login do Instagram
2. **Faça o login manualmente** no navegador que abriu
3. Aguarde o redirecionamento para o feed principal
4. O navegador fechará automaticamente após o login ser detectado
5. Sua sessão será salva com criptografia AES-256

💡 **Dica:** Use uma conta alternativa do Instagram dedicada para a ferramenta

### 🔒 Arquivos de Sessão

Após o login, são gerados na pasta `📁 auth/`:
- `🔐 session_data.json` - Cookies e dados de sessão criptografados
- `🔑 session_key.bin` - Chave de criptografia AES-256

**ℹ️ Importante:** Esses arquivos contêm tokens de acesso à sua conta. Mantenha-os seguros e não compartilhe.

## 🛠️ Como Usar

### Comandos Principais

```bash
# Busca por username ou ID (detecção automática)
raveninsta buscar usuario123
raveninsta buscar 123456789

# Opções adicionais
raveninsta buscar usuario123 --no-screenshot
raveninsta buscar usuario123 -o ./investigacoes

# Gerenciamento de sessão
raveninsta status
raveninsta sair

# Ajuda e informações
raveninsta --help
raveninsta --version
```

## ⚠️ Recomendações de Segurança

- **🔒 Use conta alternativa** - Crie uma conta específica para a ferramenta
- **🚫 Evite conta pessoal** - Não use sua conta principal com dados sensíveis
- **🛡️ Proteja a pasta `📁 auth/`** - Contêm tokens de acesso
- **🔐 Não compartilhe com ninguém** - Quem tiver os arquivos pode acessar a conta vinculada
- **🧹 Limpe após uso** - Execute `raveninsta sair` para remover tokens
- **⏰ Sessão temporária** - Tokens têm validade limitada pelo Instagram

## 🎯 Fluxo de Trabalho Recomendado

```bash
# 1. Instalar a ferramenta
npm install -g raveninsta

# 2. Fazer login uma vez
raveninsta login

# 3. Verificar sessão
raveninsta status

# 4. Investigar perfis
raveninsta buscar usuario-alvo
raveninsta buscar 123456789 -o ./minha-investigacao

# 5. Limpar sessão ao finalizar
raveninsta sair
```

---

<details>
<summary>📁 Estrutura do Projeto</summary>


```
raveninsta 📦
├── 📂 bin/
│   └── 🔧 raveninsta.js                 # Ponto de entrada principal da CLI
├── 📂 lib/
│   ├── 🔐 session.js                    # Gerenciador de sessão e criptografia (lazy loading)
│   ├── 🌐 instagram-api.js              # Integração com API do Instagram (classe)
│   ├── 🕷️ scraper.js                    # Coleta de dados e screenshots
│   └── 📂 commands/                     # COMANDOS MODULARIZADOS
│       ├── ❓ ajuda.js                  # Comando de ajuda
│       ├── 🔍 buscar.js                 # Comando de busca de perfis
│       ├── 🗺️ graph.js                  # Gerar mapa interativo do perfil
│       ├── 🔐 login.js                  # Comando de autenticação
│       ├── 📊 status.js                 # Comando de verificação de sessão (não-invasivo)
│       ├── 🚪 sair.js                   # Comando de limpeza de sessão
│       └── 
├── 📦 package.json                      # Configurações e dependências do pacote
└── 📖 README.md                         # Documentação do projeto

# Estrutura gerada durante uso:
📂 [diretório-atual]/
├── 📂 auth/
│   ├── 🔐 session_data.json             # Sessão criptografada (gerado no login)
│   └── 🔑 session_key.bin               # Chave de criptografia (gerado no login)
└── 📂 perfis/ (ou pasta especificada)
    └── 📂 [ID]/
        ├── 🖼️ perfil.png                # Screenshot do perfil
        ├── 📄 relatorio.txt             # Relatório formatado
        └── 📊 dados.json                # Dados completos em JSON (com histórico)
```

</details>