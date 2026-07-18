# Desafios

Coding-challenges monorepo ("desafios"). Documentation: https://github.com/jean-lopes/desafios/wiki

Three independent challenge tracks (no shared backend, no database, no external services):

- `java/euler` — primary, most complete track. A Maven Java CLI test runner.
- `angular` — loose TypeScript exercises compiled ad hoc.
- `ionic` — legacy Ionic 3 / Angular 5 (2018) apps.

## Cursor Cloud specific instructions

Toolchains are already installed in the VM snapshot: JDK 21 (default), JDK 8, Maven, Node 22 (default), and Node 8 + Node 10 via `nvm`. The startup update script only refreshes the Maven dependencies for `java/euler`.

### java/euler (primary product)

- Must run on **JDK 8** (`/usr/lib/jvm/java-8-openjdk-amd64`). It fails on JDK 21 because `Problem.run()` calls `System.class.getResource("/problemas/...")`, which returns `null` under the Java 9+ module system.
- Do NOT use `mvn exec:java` — it fails even on JDK 8 because the app runs in an isolated classloader where `System.class.getResource` cannot see the classpath resources. Run with `java -cp` directly:
  ```bash
  export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
  cd java/euler
  mvn -q clean compile
  java -cp "target/classes:$(mvn -q dependency:build-classpath -Dmdep.outputFile=/dev/stdout 2>/dev/null)" euler.Main
  ```
  Maven selects the JVM from `JAVA_HOME`, so exporting it is enough.
- The runner IS the test harness + lint: for each `@ProblemAnnotation` class it runs `solve()` against the `src/main/resources/problemas/<Class>/<Test>/in.txt` fixtures and prints `PASSOU`/`FALHOU`. `euler.problems.base.p002.P002.T01` prints `FALHOU` by design (unsolved challenge content) — that is expected, not an environment problem.

### angular (loose TypeScript exercises)

- Just `.ts` files. Compile and run with the default Node 22:
  ```bash
  cd angular/problems/p001
  npx -y typescript ola.ts && node ola.js
  ```

### ionic (legacy Ionic 3 / Angular 5)

- Requires **Node 8** (`~/.nvm/versions/node/v8.17.0/bin`). Newer Node fails because the pinned `node-sass@4.7.2` has no prebuilt binary and needs python2 to compile from source.
- The system `node` at `/exec-daemon/node` (Node 22) takes PATH precedence over `nvm`, so prepend the Node 8 bin dir explicitly rather than relying on `nvm use`.
  ```bash
  export PATH="$HOME/.nvm/versions/node/v8.17.0/bin:$PATH"
  cd ionic/problems/p000/resolucao   # or p001/resolucao
  npm install
  npm run build                       # build once (also runs lint)
  npm run ionic:serve                 # dev server at http://localhost:8100
  ```
- `node_modules`, `package-lock.json`, and `www/` here are build artifacts (untracked); do not commit them.
- `p001` additionally targets native Android via Cordova (`ionic cordova run android`), which needs the Android SDK/emulator — not set up and optional; the browser/PWA build works without it.
