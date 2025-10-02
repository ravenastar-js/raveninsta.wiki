## ❓ FAQ

<details>
<summary>🤔 Por que preciso fazer login?</summary>

O Instagram requer autenticação válida para acessar dados via API, mesmo os públicos. O login fornece os tokens de sessão necessários.

</details>

<details>
<summary>🔄 Como funciona o mapeamento bidirecional?</summary>

O sistema detecta automaticamente se a entrada é:
- **Username** (texto): Busca o ID numérico correspondente
- **ID** (numérico): Busca o username atual do perfil

A conversão é feita automaticamente em ambas as direções.

</details>

<details>
<summary>🆔 Qual e a importância dos IDs de Usuário?</summary>

O **ID de usuário** em plataformas digitais é um identificador numérico único atribuído a uma conta no momento de sua criação. Diferentemente do nome de usuário, que pode ser alterado, o ID permanece constante, servindo como uma referência fixa para identificar a conta.

### ✅ Benefícios de obter o ID de usuário:

- **Rastreamento consistente** - Permite acompanhar contas mesmo após alterações no nome de usuário
- **Identificação precisa** - Facilita a identificação exata em análises técnicas ou investigações
- **Documentação confiável** - Auxilia na geração de relatórios consistentes para fins legais ou forenses
- **Integração de dados** - Possibilita o cruzamento de informações entre diferentes sistemas ou plataformas
- **Monitoramento eficiente** - É fundamental para o acompanhamento e análise de contas em ferramentas especializadas

> 💡 **Dica profissional**: Em investigações digitais, sempre registre o ID junto com o username para garantir rastreabilidade a longo prazo.

</details>

<details>
<summary>📦 Qual a vantagem de instalar via npm?</summary>

- ✅ **Instalação rápida** - Um comando simples
- ✅ **Atualizações fáceis** - `npm update -g raveninsta`
- ✅ **Uso global** - Funciona em qualquer diretório
- ✅ **Gerenciamento centralizado** - Via npm
- ✅ **Versões organizadas** - Controle de releases

</details>

<details>
<summary>📸 Para que serve a screenshot?</summary>

É uma captura visual da página do perfil no momento da análise, útil para documentação. Pode ser desativada com `--no-screenshot`.

</details>

<details>
<summary>🚫 O que a ferramenta NÃO faz?</summary>

- ❌ Não coleta mensagens ou dados privados  
- ❌ Não interage com outros usuários
- ❌ Não realiza ações na plataforma
- ❌ Não burla limitações do Instagram
- ❌ Não acessa informações de seguidores individuais

</details>

<details>
<summary>🐛 Problemas comuns e soluções</summary>

**Sessão inválida ou expirada:**
```bash
raveninsta sair
raveninsta login
```

**Erro de instalação:**
```bash
npm uninstall -g raveninsta
npm install -g raveninsta
```

**Login não detectado:**
- Aguarde o redirecionamento completo para o feed
- Verifique se bloqueadores de pop-up estão desativados
- Certifique-se de que o login foi bem-sucedido

**Problemas de screenshot:**
- Use `--no-screenshot` para desativar a captura
- Verifique se o perfil não é privado

</details>