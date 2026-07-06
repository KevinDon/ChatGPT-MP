# AGENTS.md

## Cursor Cloud specific instructions

This repo (`ChatGPT-MP`) is a monorepo with two subprojects:

- `aezo-chat-gpt-api` — Spring Boot 2.2.4 backend (REST + WebSocket), **Java 8 only**. This is the core runnable/testable service.
- `aezo-chat-gpt-m` — uni-app / Vue 2 client, built with the HBuilderX GUI IDE (see below).

### Backend (`aezo-chat-gpt-api`) — required service

- **Must build/run with JDK 8.** The VM default `java` is 21, which is incompatible with Spring Boot 2.2.4. Always export `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64` for `mvn` and `java` commands. Maven itself is installed system-wide (the `./mvnw` wrapper is incomplete — no `.mvn/wrapper` dir — so use the system `mvn`).
- **MySQL is required and must be started manually** (service startup is not in the update script): `sudo service mysql start`. Data persists in the VM snapshot, so the `aezo-chat-gpt` schema, seed data, and the `testuser` account below survive across sessions; you normally only need to (re)start the service.
- **DB access:** root password is `root`. Connect over **TCP** (`mysql -uroot -proot -h127.0.0.1`) — the local unix socket is not readable by the `ubuntu` user. The app connects via `jdbc:mysql://localhost/aezo-chat-gpt` (root/root), configured in `src/main/resources/application-dev.yml`.
- **First-time DB load** (only if the DB is missing): create schema `aezo-chat-gpt` (charset utf8mb4, collate utf8mb4_bin) and load `aezo-chat-gpt-api/doc/aezo-chat-gpt.sql` over TCP.
- **Build:** `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn -f aezo-chat-gpt-api/pom.xml clean package -DskipTests` → produces `target/aezo-chat-gpt-api-0.0.1.jar` (a repackaged fat jar).
- **Run:** `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 /usr/lib/jvm/java-8-openjdk-amd64/bin/java -jar target/aezo-chat-gpt-api-0.0.1.jar`. Listens on **port 6501**, context path **`/api`** (base URL `http://localhost:6501/api`).
- **No automated tests exist** (`src/test` is empty and `pom.xml` sets `skipTests=true`). There is no backend lint config.
- **OpenAI-dependent chat won't work without a real key.** `sq-mini-tools.openai.api-key` is a placeholder, so `POST /api/tools/chat/sendMsg` and the WebSocket chat will fail at the OpenAI call. The rest of the stack (auth, quotas, user data) works without it.

### Verifying the backend end-to-end (no OpenAI needed)

A seed test account exists: username `testuser`, password `123456` (password hash = `sha1(aesEncrypt("aezo-chat-gpt", password))`). Flow that exercises HTTP → sa-token auth → MySQL read/write:

1. `POST /api/core/user/login?loginType=PWD` with body `{"username":"testuser","password":"123456"}` → returns a `tokenValue`.
2. Send that token as header `SQ-ACCESS-TOKEN: <tokenValue>` to `POST /api/core/user/info` and `POST /api/tools/chat/getUserChatAsset` (the latter auto-creates chat quota rows in `mt_user_asset`).

### Frontend (`aezo-chat-gpt-m`)

- It is a **HBuilderX / uni-app (Vue 2)** project. `package.json` has **no dev/build scripts** and no `@dcloudio` CLI deps, so there is **no `npm run dev` H5 server** — building/running requires the HBuilderX GUI IDE (not available headless in this VM). Treat the frontend as not runnable here; use the backend API for end-to-end verification.
- The `npm test` script (`eslint . --fix`) **fails out-of-the-box**: the repo ships no ESLint config file. This is a pre-existing repo limitation, not an environment issue.
- `common/config.js` points the client at `http://localhost:6501/api` in development.
