# GitHub Actions - Configuração de Continuous Integration

Este diretório contém as configurações de CI/CD para o projeto VAMBORA-.

## Arquivos de Workflow

### `ci.yml`
Pipeline completo de integração contínua que inclui:

- **Build Job**: 
  - Testa em múltiplas versões do Node.js (16.x, 18.x, 20.x)
  - Instala dependências
  - Executa linting
  - Roda testes unitários
  - Constrói o projeto
  - Verifica cobertura de testes

- **Code Quality Job**:
  - Integração com SonarCloud para análise estática
  - Verifica qualidade e duplicação de código

- **Security Job**:
  - Verifica vulnerabilidades de dependências
  - OWASP Dependency Check

- **Deploy Job**:
  - Executa apenas em push para a branch `main`
  - Deploy automático para produção

## Como Ativar os Workflows

1. **SonarCloud**: Configure o token `SONARCLOUD_TOKEN` nos secrets do repositório
2. **Dependências**: O `GITHUB_TOKEN` é criado automaticamente
3. **Deploy**: Customize o script de deploy conforme necessário

## Triggers

Os workflows são acionados por:
- Push nas branches `main` e `develop`
- Pull Requests para `main` e `develop`

## Status dos Workflows

Você pode visualizar o status dos workflows em:
```
https://github.com/Lcbzinho/VAMBORA-/actions
```

## Requisitos do Projeto

Para que os workflows funcionem corretamente, o `package.json` deve incluir:
- `npm test` - Script de testes
- `npm run lint` - Script de linting (opcional)
- `npm run build` - Script de build (opcional)
- `npm run coverage` - Script de cobertura (opcional)
