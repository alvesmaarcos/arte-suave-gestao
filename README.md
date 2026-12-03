# Arte Suave Gestão - Projeto Integrado III

Repositório do sistema de gestão. Stack: NestJS (Backend) + React Native / Expo (Frontend).

## Rodando

```bash
./inicializar.sh   # ou: docker compose up -d --build
```

O banco usa **Prisma**. As migrations rodam sozinhas quando o backend sobe; não precisa fazer nada.

### Banco (Prisma)

Mudou o banco? Edite `backend/prisma/schema.prisma` e gere a migration:

```bash
docker compose exec backend npx prisma migrate dev --name o_que_mudou
```

Commite a pasta `backend/prisma/migrations` junto. Quem puxar só precisa subir o compose de novo.

Acessar o banco direto:

```bash
docker compose exec db psql -U postgres -d arte_suave_gestao
```

**Primeira vez depois da troca do TypeORM pelo Prisma:** rode `docker compose down -v` uma vez antes de subir. Isso recria o banco de dev e o volume de `node_modules`, que ainda tem as dependências antigas.

## Deploy Android por APK

1. No Neon, copie as conexões PostgreSQL com e sem pool, incluindo os parâmetros TLS.
2. No Render, crie um Web Service Docker no plano Free. Use `backend` como contexto e `backend/Dockerfile` como Dockerfile, ambos relativos à raiz do repositório. Configure `DATABASE_URL` (com pool), `DATABASE_URL_UNPOOLED` (direta), `JWT_SECRET` (valor aleatório), `SUPERADMIN_EMAIL` e `SUPERADMIN_PASSWORD`. O contêiner aplica as migrações ao iniciar. Confirme que `GET /health` retorna `{"status":"ok"}`.
3. Em `frontend`, configure `EXPO_PUBLIC_API_URL` com o endereço HTTPS do Render no ambiente de produção do projeto Expo. Execute `npx eas-cli build --platform android --profile apk` para gerar o APK assinado. Preserve a chave de assinatura para atualizar instalações existentes.
4. Para compartilhar pelo Android Developer Console, registre o pacote `br.com.artesuave.gestao` com o certificado da chave usada e distribua o APK aos dispositivos convidados.

O perfil `apk` usa a distribuição interna do Expo. A URL da API entra no APK durante o build. As credenciais do Neon ficam no Render.
