# StarfinLicense (Spigot + Bungee) — Core de Licenciamento Starfin

O **StarfinLicense** é o plugin “core” do ecossistema Starfin que valida a licença do servidor no **backend (site)** e libera/nega o uso dos demais plugins Starfin (ex.: StarfinBans, StarfinSystem, etc.), com foco em **segurança**, **integridade** e **controle por produto (productId)**.

---

## Sumário
- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Funcionalidades do Plugin](#funcionalidades-do-plugin)
- [Funcionalidades do Backend (Site)](#funcionalidades-do-backend-site)
- [Segurança](#segurança)
- [Comandos e Permissões](#comandos-e-permissões)
- [Configuração](#configuração)
- [Fluxo de validação](#fluxo-de-validação)
- [Integração com Plugins Dependentes](#integração-com-plugins-dependentes)
- [Dependências](#dependências)
- [Build (Maven)](#build-maven)
- [Troubleshooting](#troubleshooting)

---

## Visão geral

- O StarfinLicense valida a licença do servidor no backend via HTTP.
- O backend retorna um “cartão” com informações da licença e **assinatura digital**.
- O core permite ou bloqueia plugins com base em:
  - Licença global válida (`valid=true`)
  - Produto autorizado por `productId` em `allowedPlugins`
  - (Opcional) validação de chave interna `STARFIN_KEY` no plugin dependente
  - (Opcional) assinatura/integridade do jar por arquivo interno

---

## Arquitetura

### Plugin (Spigot/Bukkit)
- Classe principal: `StarfinLicensePlugin`
- Gerenciador de licença: `LicenseManager`
- Atualizações: `UpdateManager`
- Comandos: `StarfinCommand`
- Segurança utilitária: `SecurityUtil`
- Modelo de resposta: `LicenseResponse`
- Evento: `LicenseValidatedEvent`
- API interna: `StarfinLicenseAPI`

### Plugin (BungeeCord)
Mesma arquitetura conceitual, porém adaptada para:
- `net.md_5.bungee.api.plugin.Plugin`
- `ProxyServer.getInstance().getScheduler()`
- `plugin.yml` → `bungee.yml` (ou `plugin.yml` conforme seu loader)
- Sem `Bukkit`, sem `JavaPlugin`, sem `PluginManager` do Bukkit

---

## Funcionalidades do Plugin

### 1) Validação de licença (online)
- Envia um POST para o backend com:
  - `licenseKey`
  - `fileHash` (hash do jar do core)
  - `pluginCore` (identificação do core)
  - `serverPort`, `serverName`, `platform`
  - opcional: `serverIp`
- Interpreta resposta do backend e atualiza estado interno.

### 2) Modo Strict Startup (bloqueia/permite no boot)
- `strict_startup=true`:
  - O core tenta validar **antes** de liberar o ecossistema Starfin.
  - Se falhar, o core desativa/bloqueia plugins Starfin (comportamento rígido).
- `strict_startup=false`:
  - Validação assíncrona (o banner aparece “VERIFICANDO...” e depois resultado).

### 3) Banner de inicialização (sem cores)
Exibe no console informações como:
- Versão do plugin
- Author / Website
- Dono da licença
- Plano
- Validade
- Lista de plugins disponíveis (nomes de exibição)
- Status: **SUCESSO** / **FALHA** (com motivo quando aplicável)

### 4) Controle de liberação de plugins dependentes (canStart)
Os plugins dependentes chamam o core para validar se podem iniciar.

- Checa:
  - licença global válida
  - `productId` autorizado
  - `STARFIN_KEY` presente e igual ao segredo interno (anti-clone simples)
- Método suportado (compatibilidade):
  - `canStart(Plugin plugin, String productId)` (assinatura que plugins dependentes procuram via Reflection)

### 5) Atualizações (UpdateManager)
- Faz GET no endpoint de versão mais recente do plugin.
- Se houver update:
  - pode notificar admins (clique para rodar comando update)
  - ou baixar direto para `plugins/update` (modo forçado)

### 6) Comandos (StarfinCommand)
- `/starfin update <pluginName> <downloadUrl>`
  - Inicia download do jar e salva em pasta de update (para aplicar no reboot)

### 7) Evento interno
- `LicenseValidatedEvent` é disparado quando a validação termina (sucesso/falha).

---

## Funcionalidades do Backend (Site)

### 1) Validação de licença (genérica)
- Endpoint: `POST /api/licenses/validate`
- Regras:
  - licença deve estar `active`
  - pode exigir match de `pluginId`/`userId` quando fornecidos
  - se licença possui IP vinculado:
    - exige IP no request
    - compara IP
- Resposta:
  - `{ valid: true/false, license }`

### 2) Verificação assinada (StarfinLicense)
- Endpoint: `POST /api/license/check`
- Objetivo:
  - retornar dados **assinados** para o core validar sem confiar cegamente no transporte.
- Regras de IP:
  - resolve IP real via headers (`X-Real-IP`, `X-Forwarded-For`, etc.) + socket/ip
  - exige IP configurado (global ou por produto)
  - bloqueia se IP não bater
- Monta “cartão”:
  - `valid`
  - `reason` (quando falha)
  - `licenseOwner`
  - `plan` (Pago/Free)
  - `expiresAt` (ISO ou null vitalício)
  - `allowedPlugins` (lista de IDs estáveis / productIds)
  - `allowedPluginNames` (nomes para exibição)
  - `ownsPlugin` (se o usuário possui o core consultado)
  - `signature` (assinatura RSA do payload estável)

### 3) Política de posse
- “Possui plugin” quando existe pedido `completed` do produto.
- Políticas:
  - `infinite` (vitalício)
  - `duration` (createdAt + months)
  - `date` (até expiresAt)

### 4) Vinculação de IP
- `PUT /api/licenses/:id/ip` (IP global)
- `PUT /api/licenses/:id/product-ip` (IPs por produto)

### 5) Chaves
- Backend guarda chave privada (assina respostas).
- Plugin embute chave pública (valida assinatura).

---

## Segurança

### Camadas já suportadas / recomendadas
1. **Assinatura RSA** do cartão:
   - O plugin valida `signature` com chave pública embutida.
   - Evita MITM “simples” alterando `allowedPlugins/plan/owner`.

2. **IP Binding**:
   - Backend bloqueia quando IP não está configurado ou não corresponde.
   - Dificulta reutilização de licença em outro servidor.

3. **Anti-clone simples (STARFIN_KEY)**:
   - Cada plugin Starfin possui no código:
     - `private static final String STARFIN_KEY = "<segredo interno>";`
   - O core lê via reflection e compara com `INTERNAL_SECRET_KEY`.

4. **Integridade do JAR (opcional)**
   - Arquivo interno `starfin.sig` dentro do jar
   - Verificação de assinatura do `plugin.yml` (ou manifest) para detectar jar alterado

> Observação: qualquer proteção client-side pode ser burlada por quem controla o servidor, mas o objetivo é elevar o custo/complexidade e manter validação real no backend.

---

## Comandos e Permissões

### Comandos
- `/starfin update <pluginName> <downloadUrl>`

### Permissões
- `starfin.admin` (receber alertas e rodar ações administrativas)

---

## Configuração

Exemplo `config.yml` (Spigot)
```yml
license_key: "SUA_LICENSE_KEY_AQUI"
strict_startup: true
debug: false

auto_update: true
force_download: false
