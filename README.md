# security-starter

Repositório base para **inicialização genérica do Keycloak** (via Docker Compose) e integração com **Spring Security (OAuth2 Resource Server)**.

A ideia é você clonar/forcar este projeto e reaproveitar:

- um **Keycloak pronto** (com realm importado) para desenvolvimento local;
- um exemplo mínimo de **Resource Server** validando JWT com `issuer-uri` configurável;
- um fluxo simples para **emitir token** (usuário/client de dev) e testar seus microserviços.

> **IMPORTANTE: é proposital neste repositório que o arquivo `.env` esteja versionado/subido no GitHub.**
> Ele existe para facilitar o *bootstrap* do Keycloak e deixar o setup “plug and play” em ambiente local.
> Em projetos reais, não versione segredos: use `.env` no `.gitignore`, Secret Manager e variáveis no CI/CD.

---

## O que tem aqui

- ✅ `docker-compose.yml` com **Keycloak + Postgres**
- ✅ Import automático de realm em `keycloak/realm.json`
- ✅ Configuração de **JWT Resource Server** em `src/main/resources/application.yaml`
- ✅ Regras de acesso em `SecurityConfig` (rotas públicas e protegidas)

## Stack

- Java **21**
- Spring Boot **4.0.5**
- Spring Security + OAuth2 Resource Server
- Keycloak **24.0.2** + Postgres **16** (Docker)

## Estrutura do repositório

- `docker-compose.yml` – infraestrutura local (Keycloak + Postgres)
- `keycloak/realm.json` – realm/client/usuário de dev
- `src/main/resources/application.yaml` – `issuer-uri` via env var
- `src/main/java/com/security_starter/SecurityConfig.java` – regras do SecurityFilterChain

---

## Subindo o Keycloak (Docker)

O Compose sobe o Keycloak com `start-dev --import-realm` e importa automaticamente `keycloak/realm.json`.

### 1) Criar o `.env`

O `docker-compose.yml` usa um arquivo `.env` na raiz do projeto. Crie com:

- `POSTGRES_DB=keycloak`
- `POSTGRES_USER=keycloak`
- `POSTGRES_PASSWORD=keycloak`
- `KEYCLOAK_ADMIN=admin`
- `KEYCLOAK_ADMIN_PASSWORD=admin`

> Dica: essas credenciais são apenas para **ambiente local**.

### 2) Subir os containers (Windows / PowerShell)

```powershell
cd D:\intelijprojects\security-starter

docker compose up -d

docker compose ps
```

- Console do Keycloak: http://localhost:8080

Logs:

```powershell
docker compose logs -f keycloak
```

Parar:

```powershell
docker compose down
```

---

## Realm de exemplo (importado)

Dados (ver `keycloak/realm.json`):

- **Realm**: `pedeai`
- **Roles**: `ADMIN`, `USER`
- **Client (confidential)**:
  - `clientId`: `backend`
  - `secret`: `7f2c0f9b5d4a2a8c3b`
  - `directAccessGrantsEnabled`: `true`
- **Usuário de desenvolvimento**:
  - `username`: `dev`
  - `password`: `dev`
  - `realmRoles`: `ADMIN`

---

## Integração com microserviços (issuer-uri)

A aplicação está configurada como **OAuth2 Resource Server**.

Em `application.yaml`:

- `spring.security.oauth2.resourceserver.jwt.issuer-uri: ${KEYCLOAK_ISSUER_URI}`

Para este repo (realm `pedeai`), normalmente:

- `KEYCLOAK_ISSUER_URI=http://localhost:8080/realms/pedeai`

> Em microserviços reais, você reaproveita esse mesmo padrão: cada serviço lê seu `issuer-uri` do ambiente.

---

## Regras de segurança (Spring)

Em `SecurityConfig`:

- Rotas públicas (sem autenticação):
  - `/actuator/**`
  - `/public/**`
- Qualquer outra rota: **JWT obrigatório**.

### Mapeamento de roles (JWT → Authorities)

O projeto configura:

- Prefixo das authorities: `ROLE_`
- Claim configurado: `realm_access.role`

> Nota: no Keycloak, o padrão costuma ser `realm_access.roles` (plural). Se você receber **403** mesmo com role no token, revise esse claim para bater com o payload do token.

---

## Rodando a aplicação (Windows / PowerShell)

Configure o issuer e suba a aplicação:

```powershell
cd D:\intelijprojects\security-starter

$env:KEYCLOAK_ISSUER_URI = "http://localhost:8080/realms/pedeai"

.\mvnw.cmd spring-boot:run
```

Rodando os testes:

```powershell
.\mvnw.cmd test
```

---

## Obtendo um token (Password Grant)

Como o client `backend` está com `directAccessGrantsEnabled=true`, você pode obter um token com o usuário `dev`.

Exemplo (PowerShell):

```powershell
$tokenResponse = Invoke-RestMethod -Method Post -ContentType "application/x-www-form-urlencoded" -Uri "http://localhost:8080/realms/pedeai/protocol/openid-connect/token" -Body @{
  client_id     = "backend"
  client_secret = "7f2c0f9b5d4a2a8c3b"
  grant_type    = "password"
  username      = "dev"
  password      = "dev"
}

$accessToken = $tokenResponse.access_token
$accessToken
```

Depois use `Authorization: Bearer <token>` nas suas rotas protegidas.

---

## Troubleshooting

- **Invalid issuer**: `KEYCLOAK_ISSUER_URI` precisa ser idêntico ao `iss` do token.
- **Porta 8080 em uso**: o Keycloak usa `8080:8080`. Se outro serviço usar a mesma porta, ajuste a porta no Compose.
- **403 mesmo com role**: confirme o claim de roles configurado no `JwtGrantedAuthoritiesConverter`.

## Referências

- `HELP.md`
- Spring Security OAuth2 Resource Server: https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html
- Keycloak: https://www.keycloak.org/documentation
