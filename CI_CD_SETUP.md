# Configuração de GitHub Actions para VAMBORA-

Esta configuração implementa um pipeline completo de Continuous Integration com as melhores práticas da indústria.

## 📋 Conteúdo

### Workflows Implementados

#### 1. **ci.yml** - Pipeline Principal de CI/CD
```
Build → Code Quality → Security → Deploy
```

**Componentes:**
- ✅ Multi-version Node.js testing (16.x, 18.x, 20.x)
- ✅ Dependency installation e caching
- ✅ Linting (ESLint, Prettier)
- ✅ Unit Tests
- ✅ Code Coverage
- ✅ Build verification
- ✅ SonarCloud integration
- ✅ OWASP Dependency Check
- ✅ Automatic deploy (main branch only)

#### 2. **security.yml** - Verificação de Segurança
- 🔒 Snyk vulnerability scanning
- 🔐 Secret detection (TruffleHog)
- 🛡️ CodeQL analysis
- 📅 Execução agendada (semanal)

## 🔧 Configuração Necessária

### Variáveis de Ambiente e Secrets

Configure os seguintes secrets no repositório (Settings → Secrets and variables → Actions):

1. **SONARCLOUD_TOKEN** - Para análise de qualidade de código
2. **SNYK_TOKEN** - Para scanning de vulnerabilidades (opcional)
3. **GITHUB_TOKEN** - Criado automaticamente

### Scripts Necessários em package.json

```json
{
  "scripts": {
    "test": "jest",
    "lint": "eslint . --fix",
    "build": "webpack --mode production",
    "coverage": "jest --coverage"
  }
}
```

## 📊 Tipos de Integração Utilizados

### 1. **Build & Test**
- Testes em múltiplas versões do Node.js
- Caching de dependências para performance
- Validação de código (lint)

### 2. **Code Quality**
- SonarCloud: Análise estática, cobertura, duplicação
- CodeQL: Análise de segurança e padrões

### 3. **Security**
- Snyk: Vulnerabilidades de dependências
- OWASP: Verificação de componentes vulneráveis
- TruffleHog: Detecção de secrets

### 4. **Deployment**
- Deploy automático na branch main
- Customizável para diferentes ambientes

## 🚀 Triggers

- **Push**: branches main e develop
- **Pull Requests**: branches main e develop
- **Agendado**: Segurança (semanalmente)

## 📈 Monitoramento

Acesse o dashboard de workflows em:
```
https://github.com/Lcbzinho/VAMBORA-/actions
```

## 📚 Ferramentas de CI Utilizadas

| Ferramenta | Função | Status |
|-----------|--------|--------|
| GitHub Actions | Orchestração | ✅ Ativo |
| SonarCloud | Qualidade | ⚙️ Configurar Token |
| Snyk | Segurança | ⚙️ Configurar Token |
| CodeQL | Análise Estática | ✅ Ativo |
| OWASP | Vulnerabilidades | ✅ Ativo |

## ✨ Próximos Passos

1. Fazer merge desta branch para main
2. Configurar os tokens necessários
3. Ajustar scripts do package.json conforme seu projeto
4. Customizar estratégia de deploy
5. Monitorar resultados nas Actions
