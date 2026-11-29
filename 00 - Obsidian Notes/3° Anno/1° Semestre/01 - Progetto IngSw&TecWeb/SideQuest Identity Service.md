# SideQuest — Identity Service
### Documento di Allineamento Tecnico · `@sidequest/identity`

> [!NOTE]
> Questo documento descrive **tutto** quello che è stato progettato e implementato nel microservizio di identità del progetto **SideQuest**. Include architettura, framework, pattern, snippet di codice e flussi completi.

---

## Indice

1. [Cos'è il progetto](#1-cosè-il-progetto)
2. [Stack tecnologico](#2-stack-tecnologico)
3. [Struttura delle cartelle](#3-struttura-delle-cartelle)
4. [Architettura dei moduli NestJS](#4-architettura-dei-moduli-nestjs)
5. [Database — Prisma & PostgreSQL](#5-database--prisma--postgresql)
6. [Autenticazione & Autorizzazione](#6-autenticazione--autorizzazione)
7. [Gestione Token JWT / Refresh / JWKS](#7-gestione-token-jwt--refresh--jwks)
8. [Verifica email](#8-verifica-email)
9. [Validazione input con Zod](#9-validazione-input-con-zod)
10. [Gestione errori RFC 9457 (Problem+JSON)](#10-gestione-errori-rfc-9457-problemjson)
11. [Rate Limiting](#11-rate-limiting)
12. [Configurazione dell'ambiente](#12-configurazione-dellambiente)
13. [OpenAPI / Swagger](#13-openapi--swagger)
14. [Testing](#14-testing)
15. [Script di utilità](#15-script-di-utilità)
16. [Flussi end-to-end](#16-flussi-end-to-end)
17. [Variabili d'ambiente](#17-variabili-dambiente)

---

## 1. Cos'è il progetto

**SideQuest** è una piattaforma (applicazione monorepo) il cui servizio `identity` si occupa di:

- **Registrazione** di nuovi utenti con password
- **Login** e **logout** basati su cookie `HttpOnly`
- **Access token** JWT firmati RSA-256 (durata 10 minuti)
- **Refresh token** con rotazione e revoca, persistiti in PostgreSQL
- **Verifica email** tramite link usa-e-getta
- **JWKS endpoint** pubblico (`/.well-known/jwks.json`) affinché gli altri microservizi verifichino i JWT **localmente**, senza contattare il servizio identity a ogni richiesta
- **Gestione utenti** (profilo, eliminazione, cambio di stato per admin)

---

## 2. Stack tecnologico

| Categoria | Tecnologia / Libreria | Versione | Ruolo |
|---|---|---|---|
| **Runtime** | Node.js | ≥ 22 | Esecuzione server |
| **Linguaggio** | TypeScript | 6.x | Tipizzazione statica |
| **Framework HTTP** | NestJS (`@nestjs/core`, `@nestjs/platform-express`) | 12.x | IoC, decoratori, pipeline HTTP |
| **HTTP Layer** | Express.js | (via NestJS) | Server web sottostante |
| **ORM / DB Client** | Prisma | 7.x | Query builder type-safe + migrazioni |
| **Database** | PostgreSQL | 17 | Persistenza dati |
| **Driver PG** | `@prisma/adapter-pg` + `pg` | — | Connessione native a Postgres |
| **Autenticazione** | `@nestjs/authentication` | 0.1.x | JWT, refresh token, email verification |
| **Autorizzazione** | `@nestjs/authorization` | 0.1.x | Guard e policy RBAC |
| **Mail** | `@nestjs/mail` | 0.0.x | Invio email con template HTML |
| **Validazione** | Zod | 4.x | Schema validation type-safe |
| **Hashing password** | Argon2 (`argon2` + `argon2id`) | 0.45.x | Hashing sicuro delle password |
| **Throttling** | `@nestjs/throttler` | 6.x | Rate limiting per route |
| **Config** | `@nestjs/config` | 12.x | Gestione env validata con Zod |
| **Documentazione API** | `@nestjs/swagger` | 12.x | Generazione OpenAPI 3.x |
| **Test** | Vitest | 4.x | Runner + unit test |
| **Test HTTP** | Supertest | 7.x | Test di integrazione HTTP |
| **Test DB** | Testcontainers (`@testcontainers/postgresql`) | 12.x | DB PostgreSQL effimero nei test |
| **Linting** | oxlint | 1.x | Linting veloce tipo-aware |
| **Formatter** | Prettier | 3.x | Formattazione codice |
| **Build** | NestJS CLI (`nest build`) | — | Compilazione TypeScript → dist/ |
| **Module system** | ESM (`"type": "module"`) | — | Native ES Modules |

---

## 3. Struttura delle cartelle

```
apps/services/identity/
├── prisma/
│   ├── schema.prisma          # Modelli DB (User, Session, RefreshToken, EmailToken)
│   ├── seed.ts                # Seed dati demo (admin, moderator, author, explorer)
│   ├── migrations/
│   │   ├── 20261123101855_init_identity/migration.sql
│   │   └── 20261123104340_email_tokens/migration.sql
│   └── migration_lock.toml
├── public/
│   └── verify-email.html      # Pagina SPA di sviluppo per verifica email
├── scripts/
│   └── generate-keys.mjs      # Genera la coppia di chiavi RSA PEM
├── src/
│   ├── main.ts                # Entrypoint: bootstrap dell'app
│   ├── app.module.ts          # Modulo radice (imports globali)
│   ├── app.setup.ts           # Pipeline HTTP condivisa (prefisso, CSRF, header sicurezza)
│   ├── auth/
│   │   ├── auth.module.ts
│   │   ├── auth.controller.ts # POST /register, /login, /refresh, /logout
│   │   ├── auth.service.ts    # Orchestrazione sign-up / login / refresh / logout
│   │   ├── auth.schemas.ts    # Schemi Zod per input (signUp, signIn)
│   │   ├── credentials.service.ts  # Hashing/verifica password Argon2id
│   │   ├── jwt-auth.provider.ts    # Provider JWT (da cookie o header)
│   │   ├── jwks.controller.ts      # GET /.well-known/jwks.json
│   │   └── jwks.module.ts
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.controller.ts  # GET /me, DELETE /me, DELETE /admin/users/:id
│   │   ├── users.service.ts     # Logica business: delete, changeStatus
│   │   ├── users.repository.ts  # Accesso al DB via PrismaService
│   │   └── user.ts              # Interfaccia dominio User
│   ├── mail/
│   │   ├── email-verification.controller.ts  # POST /email/verify, POST /email/verification
│   │   ├── email-verification.mailer.ts      # Mailable + EmailVerificationHandler
│   │   ├── email-verification.schemas.ts     # Schema Zod token verifica
│   │   ├── assets/logo.jpeg
│   │   └── templates/verify-email.html       # Template email HTML
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   ├── prisma.service.ts               # PrismaClient NestJS-aware
│   │   ├── prisma.refreshtoken.store.ts    # Implementazione RefreshTokenStore
│   │   └── prisma.email-token.store.ts     # Implementazione EmailTokenStore
│   ├── config/
│   │   └── env.schema.ts        # Schema Zod per le env variables
│   ├── health/
│   │   └── health.controller.ts # GET /health → { status: 'ok' }
│   ├── common/
│   │   └── problem-details.filter.ts  # Exception filter RFC 9457
│   └── openapi/
│       ├── openapi.ts           # buildOpenApiDocument()
│       └── generate.ts          # Script: scrive openapi.json senza DB
├── test/
│   ├── auth.int-spec.ts                  # Test di integrazione completo
│   ├── refresh-token-store.int-spec.ts   # Contract test store refresh token
│   ├── email-token-store.int-spec.ts     # Contract test store email token
│   └── setup/global-setup.ts             # Avvio container PostgreSQL + migrazioni
├── .env.example
├── nest-cli.json
├── package.json
├── prisma.config.ts
├── tsconfig.json
├── vitest.config.ts              # Unit test
└── vitest.config.integration.ts  # Integration test
```

---

## 4. Architettura dei moduli NestJS

NestJS organizza l'applicazione in **moduli** (`@Module`). Il grafo delle dipendenze è:

```mermaid
graph TD
    AppModule --> ThrottlerModule
    AppModule --> AuthenticationModule
    AppModule --> AuthorizationModule
    AppModule --> MailModule
    AppModule --> ConfigModule
    AppModule --> PrismaModule
    AppModule --> UsersModule
    AppModule --> AuthModule
    AppModule --> JwksModule
    AuthModule --> UsersModule
    UsersModule --> PrismaModule
```

### `AppModule` — modulo radice

```typescript
// src/app.module.ts
@Module({
  imports: [
    ThrottlerModule.forRoot([{ ttl: 60_000, limit: 100 }]),
    AuthenticationModule.forRootAsync({ useFactory: (config) => ({
      accessToken: { key, alg: 'RS256', kid, issuer, audience, ttl: '10m' },
      refreshToken: { ttl: '30d', absoluteTtl: '90d' },
      emailVerification: { url, ttl: '24h' },
    }), inject: [ConfigService] }),
    MailModule.forRootAsync({ ... }),
    AuthorizationModule.forRoot(),
    PrismaModule,
    UsersModule,
    AuthModule,
    JwksModule,
    ConfigModule.forRoot({ isGlobal: true, validate: (config) => envSchema.parse(config) }),
  ],
  providers: [
    PrismaRefreshTokenStore,
    PrismaEmailTokenStore,
    { provide: APP_GUARD, useClass: ThrottlerGuard },
    { provide: APP_FILTER, useClass: ProblemDetailsFilter },
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

### `app.setup.ts` — pipeline HTTP condivisa

Questa funzione viene usata **sia in `main.ts` che nei test di integrazione**, garantendo che i test eseguano con la stessa configurazione di produzione:

```typescript
// src/app.setup.ts
export function configureApp(app: NestExpressApplication): NestExpressApplication {
  app.set('trust proxy', config.get('TRUST_PROXY', false));
  app.enableCsrfProtection({ trustedOrigins: config.get('TRUSTED_ORIGINS', []) });
  app.useSecurityHeaders();           // Helmet-like headers
  app.enableShutdownHooks();
  app.setGlobalPrefix('api/identity', {
    // JWKS vive fuori dal prefisso: /.well-known/jwks.json
    exclude: [{ path: '.well-known/jwks.json', method: RequestMethod.GET }],
  });
  app.useGlobalPipes(new StandardSchemaValidationPipe({ exceptionFactory: ... }));
  return app;
}
```

---

## 5. Database — Prisma & PostgreSQL

### Schema Prisma

Il file [`prisma/schema.prisma`](file:///home/fede/Scrivania/ed/GitHub/SideQuest/apps/services/identity/prisma/schema.prisma) definisce 4 modelli:

```prisma
// prisma/schema.prisma

enum Role { USER  MODERATOR  ADMIN }
enum UserStatus { ACTIVE  SUSPENDED  DISABLED }

model User {
  id            String     @id @default(uuid())
  username      String     @unique
  email         String     @unique
  emailVerified Boolean    @default(false)
  passwordHash  String?               // null se autenticazione esterna
  role          Role       @default(USER)
  status        UserStatus @default(ACTIVE)
  createdAt     DateTime   @default(now())
  updatedAt     DateTime   @updatedAt
  @@map("users")
}

// Una Session = una famiglia di refresh token = una sessione di login
model Session {
  id        String         @id
  userId    String?
  expiresAt DateTime?
  revokedAt DateTime?
  tokens    RefreshToken[]
  @@index([userId])
  @@index([expiresAt])
  @@map("sessions")
}

model RefreshToken {
  id        String    @id      // SHA-256 del token grezzo
  sessionId String
  userId    String
  createdAt DateTime
  expiresAt DateTime
  usedAt    DateTime?
  claims    Json?
  session   Session   @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  @@index([sessionId])
  @@map("refresh_tokens")
}

// Token usa-e-getta per link email (verifica). id = SHA-256, mai il token grezzo.
model EmailToken {
  id          String   @id
  purpose     String
  userId      String
  email       String
  fingerprint String?
  createdAt   DateTime
  expiresAt   DateTime
  @@index([userId, purpose])
  @@index([expiresAt])
  @@map("email_tokens")
}
```

> [!IMPORTANT]
> `userId` in `Session` **non è una foreign key** verso `User` di proposito: il contratto dello store richiede che accetti qualsiasi userId, e l'eliminazione account revoca prima le sessioni.

### PrismaService

```typescript
// src/prisma/prisma.service.ts
@Injectable()
export class PrismaService extends PrismaClient
  implements OnModuleInit, OnModuleDestroy {

  constructor(private readonly config: ConfigService) {
    super({ adapter: new PrismaPg({ connectionString: config.getOrThrow('DATABASE_URL') }) });
  }

  async onModuleInit()    { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}
```

Viene usato il **driver nativo `pg`** tramite l'adapter `@prisma/adapter-pg` invece del driver Prisma integrato, per migliori performance e supporto alle transazioni.

### Migrazioni

```
prisma/migrations/
  20261123101855_init_identity/   → crea users, sessions, refresh_tokens
  20261123104340_email_tokens/    → aggiunge email_tokens
```

Le migrazioni vengono eseguite con:
```bash
npx prisma migrate deploy
```

### Seed

```typescript
// prisma/seed.ts — crea 4 account demo con password "Password123!"
const DEMO_USERS = [
  { username: 'admin',     email: 'admin@sidequest.local',     role: Role.ADMIN },
  { username: 'moderator', email: 'moderator@sidequest.local', role: Role.MODERATOR },
  { username: 'author',    email: 'author@sidequest.local',    role: Role.USER },
  { username: 'explorer',  email: 'explorer@sidequest.local',  role: Role.USER },
];
```

---

## 6. Autenticazione & Autorizzazione

### `@nestjs/authentication`

Libreria custom che gestisce:
- **JWT access token** (firma RS256)
- **Refresh token** (rotazione + revoca per famiglia)
- **Email verification tokens** (link usa-e-getta)

#### `AuthenticationModule` — configurazione globale

```typescript
AuthenticationModule.forRootAsync({
  useFactory: (config: ConfigService) => ({
    accessToken: {
      key: readFileSync(config.getOrThrow('JWT_PRIVATE_KEY_FILE'), 'utf8'),
      alg: 'RS256',
      kid: config.getOrThrow('JWT_KEY_ID'),
      issuer: config.getOrThrow('JWT_ISSUER'),
      audience: config.getOrThrow('JWT_AUDIENCE'),
      ttl: '10m',   // durata access token
    },
    refreshToken: {
      ttl: '30d',         // durata sliding di ogni token nella famiglia
      absoluteTtl: '90d', // scadenza assoluta della sessione
    },
    emailVerification: {
      url: config.getOrThrow('EMAIL_VERIFICATION_URL'),
      ttl: '24h',
    },
  }),
  inject: [ConfigService],
})
```

#### `JwtAuth` — provider custom

Estende `JwtBearerProvider` per supportare l'estrazione del token **sia dall'header `Authorization: Bearer`** che dal **cookie `sq_access`**:

```typescript
// src/auth/jwt-auth.provider.ts
@Injectable()
export class JwtAuth extends JwtBearerProvider<User> {
  constructor(usersRepository: UsersRepository, registry: AuthenticationRegistry) {
    super({ realm: 'identity' });
    registry.registerProvider(this);
  }

  override authenticate(context: ExecutionContext) {
    if (context.getType() === 'http') {
      const req = context.switchToHttp().getRequest<Request>();
      if (!req.headers.authorization) {
        const sqAccess = extractCookie(req.headers.cookie, 'sq_access');
        if (sqAccess) {
          req.headers.authorization = `Bearer ${sqAccess}`;
        }
      }
    }
    return super.authenticate(context);
  }

  async validate({ sub }: JwtClaims) {
    if (!sub) return null;
    const user = await this.usersRepository.findById(sub);
    return user?.status === 'ACTIVE' ? user : null;
  }
}
```

### `@nestjs/authorization`

Usato per il controllo accessi con il decoratore `@Can`:

```typescript
// Chiunque sia autenticato (anche senza ruoli specifici)
@Can.Anyone()
@Get('me')
getMe(@CurrentUser() currentUser: User) { ... }
```

> [!NOTE]
> `@Public()` da `@nestjs/authentication` bypassa completamente l'autenticazione. `@Can.Anyone()` richiede una sessione valida. Per route admin il controllo viene fatto **nel service** verificando `currentUser.roles.includes('admin')`.

---

## 7. Gestione Token JWT / Refresh / JWKS

### Cookie Strategy

```typescript
// src/auth/auth.controller.ts
// Access token: httpOnly, path=/api, maxAge=10 min
this.accessCookieOpts = {
  httpOnly: true,
  secure: NODE_ENV === 'production',
  sameSite: 'strict',
  path: '/api',
  maxAge: 10 * 60 * 1000,
};

// Refresh token: httpOnly, path=/api/identity, maxAge=30 giorni
this.refreshCookieOpts = {
  httpOnly: true,
  secure: NODE_ENV === 'production',
  sameSite: 'strict',
  path: '/api/identity',
  maxAge: 30 * 24 * 60 * 60 * 1000,
};
```

> [!IMPORTANT]
> Il **path ristretto** del refresh cookie (`/api/identity`) è una misura di sicurezza: il browser non invia il cookie di refresh a nessun altro endpoint, limitando la superficie di attacco.

### Rotazione Refresh Token

Il `TokenService` (da `@nestjs/authentication`) implementa la **Token Family Rotation**: ogni utilizzo di un refresh token genera un nuovo token e invalida il vecchio. Se un token già usato viene presentato di nuovo, **tutta la famiglia viene revocata** (prevenzione replay attack).

### `PrismaRefreshTokenStore`

Implementa il contratto `RefreshTokenStore` richiesto dalla libreria:

```typescript
// src/prisma/prisma.refreshtoken.store.ts
@Injectable()
export class PrismaRefreshTokenStore implements RefreshTokenStore {
  constructor(prisma: PrismaService, storage: AuthenticationStorage) {
    storage.registerSource({ refreshTokens: this }); // auto-registrazione
  }

  async saveRefreshToken(record: RefreshTokenRecord): Promise<void> {
    await this.prisma.$transaction(async (tx) => {
      await tx.session.upsert({ ... });     // crea/aggiorna la famiglia
      await tx.refreshToken.create({ ... }); // salva il token specifico
      // Pulizia automatica: elimina sessioni scadute
      await tx.session.deleteMany({ where: { expiresAt: { lt: record.createdAt } } });
    });
  }

  async markRefreshTokenUsed(id: string, at: Date): Promise<boolean> {
    // Atomic: solo la prima chiamata concorrente restituisce count=1
    const { count } = await this.prisma.refreshToken.updateMany({
      where: { id, usedAt: null },
      data: { usedAt: at },
    });
    return count === 1;
  }

  async revokeRefreshTokenFamily(familyId: string): Promise<void> {
    await this.prisma.session.upsert({
      where: { id: familyId },
      create: { id: familyId, revokedAt: new Date() },
      update: { revokedAt: new Date() },
    });
  }
  // ... getRefreshToken, isRefreshTokenFamilyRevoked, revokeUserRefreshTokens
}
```

### JWKS Endpoint

```typescript
// src/auth/jwks.controller.ts
// Esposto a /.well-known/jwks.json (fuori dal prefisso api/identity)
@Public()
@Controller('.well-known')
export class JwksController {
  private readonly document: JwksDocument;

  constructor(config: ConfigService) {
    // Deriva la chiave pubblica dalla privata: una sola fonte di verità
    const privateKeyPem = readFileSync(config.getOrThrow('JWT_PRIVATE_KEY_FILE'), 'utf8');
    const jwk = createPublicKey(privateKeyPem).export({ format: 'jwk' });
    this.document = {
      keys: [{ ...jwk, kid: config.getOrThrow('JWT_KEY_ID'), use: 'sig', alg: 'RS256' }],
    };
  }

  @Get('jwks.json')
  @Header('Cache-Control', 'public, max-age=300') // cacheable 5 minuti
  getJwks(): JwksDocument { return this.document; }
}
```

---

## 8. Verifica email

Il flusso completo di verifica email è implementato con due componenti principali:

### Flusso

```
1. Registrazione → AuthService.signUp() → emailVerificationService.send()
2. La libreria genera il token (SHA-256 salvato in email_tokens), chiama EmailVerificationMailer.send()
3. EmailVerificationMailer invia la mail via @nestjs/mail
4. L'utente clicca il link → apre /verify-email?token=...
5. La pagina SPA fa POST /api/identity/email/verify con { token }
6. EmailVerificationController → emailVerificationService.verify(token)
7. La libreria consuma il token (delete atomico), chiama markVerified()
8. UsersRepository.markEmailVerified() aggiorna emailVerified=true nel DB
```

### `EmailVerificationMailer`

```typescript
// src/mail/email-verification.mailer.ts
@Injectable()
export class VerifyEmailMail implements Mailable<EmailVerificationLink> {
  render({ url }: EmailVerificationLink) {
    return {
      subject: 'Your SideQuest adventure starts here ✨',
      template: 'verify-email',
      context: { url },
      attachments: [{ filename: 'logo.jpeg', cid: 'logo', path: '...' }],
    };
  }
}

@Injectable()
export class EmailVerificationMailer extends EmailVerificationHandler {
  constructor(usersRepository: UsersRepository, mailer: Mailer, registry: AuthenticationRegistry) {
    super();
    registry.registerHandler('emailVerification', this); // auto-registrazione
  }

  async send(link: EmailVerificationLink) {
    await this.mailer.send(VerifyEmailMail, { to: link.email, data: link });
  }

  markVerified(userId: string, email: string) {
    return this.usersRepository.markEmailVerified(userId, email);
  }
}
```

### Template Email

Il template [`verify-email.html`](file:///home/fede/Scrivania/ed/GitHub/SideQuest/apps/services/identity/src/mail/templates/verify-email.html) è un'email HTML table-based ottimizzata per tutti i client di posta, con:
- Logo CID inline (`cid:logo`)
- Pulsante CTA `{{url}}` (sintassi Mustache/Handlebars)
- Link di fallback testuale
- Design dark (`#101925` background, `#F2BD7B` accent)
- Note di scadenza e sicurezza

### `markEmailVerified` — Scrittura condizionale

```typescript
// src/users/users.repository.ts
// Verifica solo se l'email è ANCORA quella dell'utente (link vecchi non contano)
async markEmailVerified(id: string, email: string): Promise<boolean> {
  const { count } = await this.prisma.user.updateMany({
    where: { id, email: normalizeEmail(email) }, // condizione atomica
    data: { emailVerified: true },
  });
  return count === 1;
}
```

### Configurazione Mail (dev vs prod)

```typescript
// In AppModule: se SMTP_URL è assente, le email vengono scritte nel log
transport: smtpUrl
  ? new SmtpTransport({ url: smtpUrl })
  : new LogMailTransport(),   // utile per sviluppo locale
```

---

## 9. Validazione input con Zod

Tutti gli input HTTP vengono validati tramite **Zod** usando il decoratore `@Body({ schema: ... })` di NestJS 12 (integrazione `StandardSchemaValidationPipe`).

### Schema registrazione

```typescript
// src/auth/auth.schemas.ts
export const signUpSchema = z.object({
  username: z.string().min(3).max(64),
  email: z.email(),
  password: z.string()
    .min(12)
    .max(128)
    .regex(
      /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z\d]).+$/,
      { message: 'Password must contain at least one lowercase letter, one uppercase letter, one number and one special character' }
    ),
}).strict(); // .strict() rifiuta campi extra (es. { role: 'ADMIN' } non passa)

export type SignUpDto = z.infer<typeof signUpSchema>;
```

### Schema login

```typescript
export const signInSchema = z.object({
  email: z.email(),
  password: z.string(),
}).strict();

export type SignInDto = z.infer<typeof signInSchema>;
```

### Schema variabili d'ambiente

```typescript
// src/config/env.schema.ts
export const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_PRIVATE_KEY_FILE: z.string().min(1).default('keys/private.pem'),
  JWT_KEY_ID: z.string().min(1),
  JWT_ISSUER: z.string().min(1),
  JWT_AUDIENCE: z.string().min(1),
  TRUSTED_ORIGINS: z.string().default('http://localhost:3000')
    .transform((val) => val.split(',').map((o) => o.trim())),
  EMAIL_VERIFICATION_URL: z.string().url().default('http://localhost:5173/verify-email'),
  SMTP_URL: z.preprocess(
    (v) => (v === '' ? undefined : v),   // stringa vuota → undefined
    z.string().url().optional()
  ),
  MAIL_FROM: z.string().min(1).default('SideQuest <no-reply@sidequest.local>'),
  TRUST_PROXY: z.string().default('false').transform((val) => {
    if (val === 'false' || val === '') return false;
    if (val === 'true') return true;
    return val.split(',').map((p) => p.trim()).filter(Boolean);
  }),
});
```

---

## 10. Gestione errori RFC 9457 (Problem+JSON)

Tutti gli errori HTTP vengono restituiti nel formato [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) `application/problem+json`:

```typescript
// src/common/problem-details.filter.ts
@Catch()  // cattura TUTTO
export class ProblemDetailsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost): void {
    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const problem: ProblemDetails = {
      type: 'about:blank',
      title: STATUS_CODES[status] ?? 'Error',
      status,
      instance: request.originalUrl,
    };
    // Errori inattesi (500): loggati ma NON esposti al client
    if (!(exception instanceof HttpException)) {
      this.logger.error(exception instanceof Error ? exception.stack : String(exception));
    }
    response.status(status).type('application/problem+json').json(problem);
  }
}
```

### Esempio risposta 400 con errori di validazione

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "instance": "/api/identity/register",
  "detail": "Validation failed",
  "errors": [
    { "path": "username", "message": "String must contain at least 3 character(s)" },
    { "path": "email",    "message": "Invalid email" },
    { "path": "password", "message": "String must contain at least 12 character(s)" }
  ]
}
```

---

## 11. Rate Limiting

Configurato con `@nestjs/throttler` a due livelli:

| Livello | Limite | Applica a |
|---|---|---|
| **Globale** | 100 req / 60 s per IP | Tutte le route |
| **`/register`** | 10 req / 60 s | `@Throttle({ default: { limit: 10, ttl: 60_000 } })` |
| **`/login`** | 5 req / 60 s | `@Throttle({ default: { limit: 5, ttl: 60_000 } })` |
| **`/refresh`** | 10 req / 60 s | `@Throttle({ default: { limit: 10, ttl: 60_000 } })` |
| **`/email/verify`** | 10 req / 60 s | `@Throttle({ default: { limit: 10, ttl: 60_000 } })` |
| **`/email/verification`** (resend) | 3 req / 60 s | `@Throttle({ default: { limit: 3, ttl: 60_000 } })` |

---

## 12. Configurazione dell'ambiente

```typescript
// In AppModule: ConfigModule validato con Zod
ConfigModule.forRoot({
  isGlobal: true,
  validate: (config) => envSchema.parse(config),
})
```

Il modulo è `isGlobal: true`, quindi il `ConfigService` è disponibile ovunque senza importarlo esplicitamente.

---

## 13. OpenAPI / Swagger

La documentazione API viene generata automaticamente:

```typescript
// src/openapi/openapi.ts
export function buildOpenApiDocument(app: INestApplication): OpenAPIObject {
  const config = new DocumentBuilder()
    .setTitle('SideQuest Identity Service')
    .setDescription('Accounts, sessions and access tokens. Errors use RFC 9457 problem+json.')
    .setVersion('1.0')
    .addCookieAuth('sq_access')
    .build();
  return SwaggerModule.createDocument(app, config);
}
```

- In **development**: Swagger UI disponibile su `GET /api/identity/docs`
- **Generazione statica** (`npm run openapi:generate`): avvia l'app in modalità `preview` (senza DB né chiavi) e scrive `openapi.json`

---

## 14. Testing

### Strategia a due livelli

```
test/
  *.int-spec.ts     → integrazione: AppModule reale + PostgreSQL reale
src/
  *.spec.ts         → unit: logica pura, mock dei collaboratori
```

### Unit test

```bash
npm test               # vitest run (src/**/*.spec.ts)
npm run test:watch     # modalità watch
npm run test:cov       # con coverage
```

**Cosa viene testato con mock:**
- `auth.schemas.spec.ts` — tutti i casi limite di Zod (boundary, regex password)
- `credentials.service.spec.ts` — hashing Argon2id, gestione conflitti DB
- `users.service.spec.ts` — deleteUserById, changeStatus con RBAC
- `env.schema.spec.ts` — parsing env con default, trasformazioni, errori

Esempio unit test con Vitest:

```typescript
// src/auth/auth.schemas.spec.ts
describe('signUpSchema', () => {
  it.each([
    ['username', 'abc',              true],
    ['username', 'ab',               false],  // min 3
    ['password', pwd(12),            true],
    ['password', pwd(11),            false],  // min 12
  ])('%s di lunghezza %#: boundary %s', (field, value, expected) => {
    expect(ok({ ...valid, [field]: value })).toBe(expected);
  });

  it.each([
    ['no uppercase', 'abcdefgh12!x'],
    ['no lowercase', 'ABCDEFGH12!X'],
    ['no digit',     'Abcdefghij!x'],
    ['no symbol',    'Abcdefgh12xx'],
  ])('rifiuta password con %s', (_, password) => {
    expect(ok({ ...valid, password })).toBe(false);
  });
});
```

### Integration test

```bash
npm run test:integration   # vitest --config vitest.config.integration.ts
```

**Setup automatico** (`test/setup/global-setup.ts`):

```typescript
export default async function setup(project: TestProject) {
  let container: StartedPostgreSqlContainer | undefined;
  let databaseUrl = process.env.TEST_DATABASE_URL;

  if (!databaseUrl) {
    // Avvia un container Docker PostgreSQL 17-alpine effimero
    container = await new PostgreSqlContainer('postgres:17-alpine').start();
    databaseUrl = container.getConnectionUri();
  }

  // Applica le migrazioni sul DB di test
  execFileSync('npx', ['prisma', 'migrate', 'deploy'], {
    env: { ...process.env, DATABASE_URL: databaseUrl },
  });

  project.provide('databaseUrl', databaseUrl);
  return async () => { await container?.stop(); };
}
```

**`auth.int-spec.ts`** — test di integrazione HTTP completo:

```typescript
// Override del trasporto mail con InMemoryMailTransport
const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
  .overrideProvider(MailTransport)
  .useValue(mailbox)  // cattura le email in memoria
  .compile();

// Pulizia rate limit tra i test
beforeEach(() => {
  storage.storage.clear();
  storage.hitExpirations?.clear();
});

// Esempio test:
it('201 con il profilo pubblico: niente password, niente hash', async () => {
  const res = await http().post('/api/identity/register').send(newAccount()).expect(201);
  expect(res.body).toMatchObject({ roles: ['user'], status: 'ACTIVE' });
  expect(JSON.stringify(res.body)).not.toMatch(/password|hash|argon/i);
});
```

**Contract test** per gli store (testano il contratto della libreria):

```typescript
// test/refresh-token-store.int-spec.ts
const cases = authenticationStoreContract(
  () => ({ refreshTokens: new PrismaRefreshTokenStore(prisma, storage) }),
  { contracts: ['refreshTokens'], concurrent: true }, // test di concorrenza
);
for (const c of cases) {
  it(c.name, () => c.run());
}
```

---

## 15. Script di utilità

### Generazione chiavi RSA

```bash
npm run keys:generate
# → genera keys/private.pem (chmod 0600) e keys/public.pem
```

```javascript
// scripts/generate-keys.mjs
const { privateKey, publicKey } = generateKeyPairSync('rsa', {
  modulusLength: 2048,
  publicKeyEncoding:  { type: 'spki',   format: 'pem' },
  privateKeyEncoding: { type: 'pkcs8',  format: 'pem' },
});
writeFileSync('keys/private.pem', privateKey, { mode: 0o600 });
writeFileSync('keys/public.pem',  publicKey,  { mode: 0o644 });
```

### Generazione OpenAPI

```bash
npm run openapi:generate
# → compila + esegue src/openapi/generate.ts → openapi.json
```

---

## 16. Flussi end-to-end

### Registrazione

```
POST /api/identity/register
  Body: { username, email, password }
  ↓
  signUpSchema (Zod) — valida input, rifiuta extra fields
  ↓
  AuthService.signUp()
    → CredentialsService.register()
        → usersRepository.findByEmail()     (conflitto email → 409)
        → usersRepository.findByUsername()  (conflitto username → 409)
        → argon2.hash(password, { type: argon2id })
        → usersRepository.create()
    → emailVerificationService.send()
        → genera token, salva SHA-256 in email_tokens
        → EmailVerificationMailer.send()
            → mailer.send(VerifyEmailMail, { to: email, data: { url } })
  ↓
  Response 201: { id, username, email, emailVerified, status, roles }
  (passwordHash MAI esposto)
```

### Login

```
POST /api/identity/login
  Body: { email, password }
  ↓
  signInSchema (Zod)
  ↓
  AuthService.login()
    → CredentialsService.verify(email, password)
        → usersRepository.findCredentialsByEmail(email)
        → se user non trovato: argon2.verify(dummyHash, password)  ← timing attack prevention
        → argon2.verify(hash, password)
        → se hash necessita aggiornamento: usersRepository.updatePasswordHash()
        → controlla user.status === 'ACTIVE'
    → tokenService.issue(userId, { method: 'password', claims: { roles } })
        → genera accessToken (JWT RS256, 10min) + refreshToken
        → salva refreshToken in DB via PrismaRefreshTokenStore
  ↓
  Set-Cookie: sq_access=<JWT>; HttpOnly; SameSite=Strict; Path=/api; MaxAge=600
  Set-Cookie: sq_refresh=<token>; HttpOnly; SameSite=Strict; Path=/api/identity; MaxAge=2592000
  Response 200: { ok: true }
```

### Refresh token

```
POST /api/identity/refresh
  Cookie: sq_refresh=<token>
  ↓
  AuthService.refresh(refreshToken)
    → tokenService.refresh(refreshToken)
        → verifica token non scaduto
        → PrismaRefreshTokenStore.markRefreshTokenUsed() — atomico
        → se già usato → revoca tutta la famiglia → 401
        → genera nuova coppia di token
        → PrismaRefreshTokenStore.saveRefreshToken()
  ↓
  Set-Cookie: sq_access=<nuovo JWT>; ...
  Set-Cookie: sq_refresh=<nuovo token>; ...
  Response 200: { ok: true }
```

### Logout

```
POST /api/identity/logout
  Cookie: sq_refresh=<token>
  ↓
  @Public() + @Can.Anyone() — funziona anche senza sessione valida
  ↓
  AuthService.logout(refreshToken)
    → tokenService.revoke(refreshToken)
        → PrismaRefreshTokenStore.revokeRefreshTokenFamily(familyId)
  ↓
  res.clearCookie('sq_access')
  res.clearCookie('sq_refresh')
  Response 204: (no content)
```

### Verifica email

```
POST /api/identity/email/verify
  Body: { token: "..." }
  ↓
  verifyEmailSchema (Zod)
  ↓
  emailVerificationService.verify(token)
    → PrismaEmailTokenStore.consumeEmailToken(sha256(token), 'verify-email')
        → findFirst + deleteMany atomico (concurrent-safe)
        → se già consumato o non trovato → undefined
    → EmailVerificationMailer.markVerified(userId, email)
        → usersRepository.markEmailVerified(id, email)
            → updateMany WHERE id=? AND email=? — link vecchi non contano
  ↓
  Response 200: { email, emailVerified: true }
```

---

## 17. Variabili d'ambiente

Tutte le variabili sono validate da Zod al bootstrap. Copiare `.env.example` in `.env`:

| Variabile | Default | Descrizione |
|---|---|---|
| `NODE_ENV` | `development` | `development` / `production` / `test` |
| `PORT` | `3000` | Porta HTTP del servizio |
| `DATABASE_URL` | — | URL PostgreSQL (`postgresql://user:pass@host:port/db`) |
| `JWT_PRIVATE_KEY_FILE` | `keys/private.pem` | Path della chiave RSA privata PKCS8 PEM |
| `JWT_KEY_ID` | — | `kid` usato nel JWT e nel JWKS |
| `JWT_ISSUER` | — | `iss` del JWT (es. `sidequest-identity`) |
| `JWT_AUDIENCE` | — | `aud` del JWT (es. `sidequest-api`) |
| `TRUSTED_ORIGINS` | `http://localhost:3000` | Lista CSV di origini CSRF fidate |
| `EMAIL_VERIFICATION_URL` | `http://localhost:5173/verify-email` | URL della SPA che riceve `?token=` |
| `SMTP_URL` | *(vuoto = log)* | URL SMTP completo; se vuoto le email vanno nel log |
| `MAIL_FROM` | `SideQuest <no-reply@sidequest.local>` | Mittente email |
| `TRUST_PROXY` | `false` | `false`, `true`, o CSV di IP proxy fidati |

### Comandi principali

```bash
# Sviluppo
npm run start:dev        # watch mode
npm run keys:generate    # genera RSA keys/

# Database
npx prisma migrate deploy   # applica migrazioni
npx prisma db seed          # seed account demo

# Test
npm test                     # unit test
npm run test:integration     # integration test (avvia Docker se necessario)
npm run test:cov             # coverage

# Build
npm run build
npm run openapi:generate     # genera openapi.json
```

---

*Documento generato il 23 Novembre 2026 — `@sidequest/identity` v0.0.1*
