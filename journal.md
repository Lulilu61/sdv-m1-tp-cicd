## TP 07

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   |   14:54    | 30 secondes      | —           |
| 1er run |   14:55 | 29 secondes | https://github.com/Lulilu61/sdv-m1-tp-cicd/actions/runs/48075329585/workflow            |
| 2e run  |   14:59  | 19 secondes     |             |

**1er run :** maven cache is not found

**2eme run :** Cache restored from key

### Étape 7:
**Message d'erreur de la version 21 :**

```text
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< org.sebsy:demo-cicd >-------------------------
[INFO] Building demo-cicd 0.1.0-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- jacoco:0.8.15:prepare-agent (prepare-agent) @ demo-cicd ---
[INFO] argLine set to -javaagent:/home/runner/.m2/repository/org/jacoco/org.jacoco.agent/0.8.15/org.jacoco.agent-0.8.15-runtime.jar=destfile=/home/runner/work/sdv-m1-tp-cicd/sdv-m1-tp-cicd/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.4.0:resources (default-resources) @ demo-cicd ---
[INFO] skip non existing resourceDirectory /home/runner/work/sdv-m1-tp-cicd/sdv-m1-tp-cicd/src/main/resources
[INFO] 
[INFO] --- compiler:3.15.0:compile (default-compile) @ demo-cicd ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 2 source files with javac [debug release 25] to target/classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.032 s
[INFO] Finished at: 2026-12-08T14:26:27Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
Error: Process completed with exit code 1.
```
### Étape 9

``curl.exe localhost:8082/version``
→ ``{"version":"0.1.0-SNAPSHOT"}``

### Étape 10

Le job est vert malgré la modification de ci.yml.

Build(25) → Step "Publier le jar" → ``Warning: No files were found with the provided path: dossier-inexistant/demo-cicd-*.jar. No artifacts will be uploaded.``


## TP 08

| Moment  | Tests | Couverture `Version` | Couverture `App` |
| ------- | ----- | -------------------- | ---------------- |
| étape 2 | 4     | 72%              | 0%           |
| étape 6 | 7    | 72%                    | 0%                 |
| étape 8 | 10    | 96%                   | 0%               |

### Étape 7 :

**Prédiction :** Comme on a mis en paramètre `<minimum>0.80</minimum>` et que http://localhost:63342/sdv-M1-tp-cicd/demo-cicd/target/site/jacoco/org.sebsy.cicd/Version.html affiche 72%, on va avoir un BUILD FAILURE.

**Résultat :**
``Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.15:check (check) on project demo-cicd: Coverage checks have not been met. See log for details. -> [Help 1]``

### Étapes 12 et 13 :
**Modification de la méthode health() dans App.java**

**En local :**

`` >>> spotbugs:4.10.4.1:check``

``BugInstance size is 1
[INFO] Error size is 0
[INFO] Total bugs: 1
[ERROR] Low: Comparaison d'objets String utilisant == ou != dans org.sebsy.cicd.App.health(HttpExchange) [org.sebsy.cicd.App] At App.java:[line 39] ES_COMPARING_STRINGS_WITH_EQ``

``BUILD FAILURE``

**Après le push :**
- CI / build (21) (pull_request)Failing after 34s
- CI / build (25) (pull_request)Failing after 39s

**Details :**

→ Compiler et tester :

``>>> spotbugs:4.10.4.1:check``

``[INFO] BugInstance size is 1
[INFO] Error size is 0
[INFO] Total bugs: 1
[ERROR] Low: Comparison of String objects using == or != in org.sebsy.cicd.App.health(HttpExchange) [org.sebsy.cicd.App] At App.java:[line 39] ES_COMPARING_STRINGS_WITH_EQ``

### Étape 18 :

**Prédiction :**

On a enlevé un test donc la couverture de test risque de passer en dessous du seuil minimum, donc possiblement les checks ne passeront plus. Et avec la mise en place des ruleset le bouton fusion ne devrait plus être cliquable.

**Résultat :**

```text
All checks have failed
2 failing checks
CI / build (21) (pull_request) Failing after 10s
CI / build (25) (pull_request) Failing after 12s
No conflicts with base branch
```

## TP 09

| Mesure                                        | Valeur |
| --------------------------------------------- | ------ |
| taille de `demo-cicd:local` (étape 3)         |    443 MB disque / 109 MB compressé    |
| taille de `maven:3.9-eclipse-temurin-25`      |    694 MB disque / 181 MB compressé|
| contexte avant `.dockerignore` (étape 5)      |    10.14kB 0.0s done  |
| contexte après `.dockerignore`                |    91B 0.0s done   |
| premier build en CI (étape 7)                 |    60s|
| second build en CI                            |    33s  |
| visibilité du paquet à sa création (étape 12) |        |

### Étape 4:

**Prédiction :**
- **Modification App.java :** les dépendances ne seront pas retéléchargées donc la commande `docker build --progress=plain -t demo-cicd:local .` sera assez rapide dans son exécution.
- **Modification du pom.xml (dans la description) :** Maven retélécharge toutes les dépendances, le build sera plus long.

**Résultats :**

- **Modification App.java :**
```text
[build 1/6] FROM docker.io/library/maven:3.9-eclipse-temurin-25@sha256:93b8a14ea2f412782e4e842651273b4d903e35cc496284f178fbbe2d67d00976
#8 resolve docker.io/library/maven:3.9-eclipse-temurin-25@sha256:93b8a14ea2f412782e4e842651273b4d903e35cc496284f178fbbe2d67d00976 0.1s done
#8 DONE 0.1s

#6 [internal] load build context
#6 transferring context: 3.23kB 0.0s done
#6 DONE 0.0s

#9 [build 2/6] WORKDIR /app
#9 CACHED

#10 [build 3/6] COPY pom.xml .
#10 CACHED

#11 [build 4/6] RUN mvn -B dependency:go-offline
#11 CACHED

#12 [build 5/6] COPY src ./src
#12 DONE 0.1s

#13 [build 6/6] RUN mvn -B clean package -DskipTests
```

- **Moddification pom.xml :**
```text
#7 [build 1/6] FROM docker.io/library/maven:3.9-eclipse-temurin-25@sha256:93b8a14ea2f412782e4e842651273b4d903e35cc496284f178fbbe2d67d00976
#7 resolve docker.io/library/maven:3.9-eclipse-temurin-25@sha256:93b8a14ea2f412782e4e842651273b4d903e35cc496284f178fbbe2d67d00976 0.1s done
#7 DONE 0.1s

#8 [build 2/6] WORKDIR /app
#8 CACHED

#9 [build 3/6] COPY pom.xml .
#9 DONE 0.1s

#10 [build 4/6] RUN mvn -B dependency:go-offline
#10 DONE 53.9s

#11 [build 5/6] COPY src ./src
#11 DONE 0.3s

#12 [build 6/6] RUN mvn -B clean package -DskipTests
#12 7.852 [INFO] Replacing original artifact with shaded artifact.
#12 7.853 [INFO] ------------------------------------------------------------------------
#12 7.853 [INFO] BUILD SUCCESS
#12 7.853 [INFO] ------------------------------------------------------------------------
#12 7.857 [INFO] Total time:  4.496 s
#12 7.858 [INFO] Finished at: 2026-12-09T11:28:38Z
#12 7.858 [INFO] ------------------------------------------------------------------------
#12 DONE 8.0s
```

### Étape 9 : smoke test rouge

**Prédiction :** smoke test va être rouge donc le build ne va pas passer

**Résultat :**
```text
Run docker run -d --name app -p 8080:8080 -e HEALTH=down "$IMAGE:ci"
  docker run -d --name app -p 8080:8080 -e HEALTH=down "$IMAGE:ci"
  for i in $(seq 1 15); do curl -fs localhost:8080/health && break || sleep 1; done
  curl -fsS http://localhost:8080/health | grep -q '"UP"' \
    || { docker logs app; echo "::error::/health KO"; exit 1; }
  docker rm -f app
  shell: /usr/bin/bash -e {0}
  env:
    IMAGE: ghcr.io/lulilu61/sdv-m1-tp-cicd
30bdfbd33d60765218d8ef80956a00696725e75bfb9dddbbae273a6ff00b208c
curl: (22) The requested URL returned error: 503
Error: /health KO
Error: Process completed with exit code 1.
```

# TP 10

## Étape 1

```text
a9c7b0f06e461e9d4b4d1711f154ee024b8d7ab8        refs/tags/v0.36.0
ed142fd0673e97e23eac54620cfb913e5ce36c25        refs/tags/v0.36.0^{}
```

La ligne `^{}` (`ed142fd…`) désigne le commit : c'est elle qui va dans `uses:`.
La première désigne l'objet du tag annoté lui-même, pas le code.

## Étape 2

```text
org.apache.logging.log4j:log4j-core (app.jar) │ CVE-2021-44228 │ CRITICAL │ fixed │ 2.14.1 │ 2.15.0, 2.3.1, 2.12.2 │ log4j-core: Remote code execution in Log4j 2.x when logs …
Total: 3 (HIGH: 3, CRITICAL: 0)
Total: 3 (HIGH: 1, CRITICAL: 2)
```

6 vulnérabilités au total : 3 HIGH dans le système Ubuntu de l'image, 3 dans le jar (dont 2 CRITICAL, dans log4j-core).
Build, tests et smoke test étaient verts : aucune barrière ne regardait les failles connues des dépendances.
En mode bloquant (`exit-code: '1'`), le job échoue et l'image n'est pas publiée.

## Étape 5

**Prédiction :** le test ne va pas passer au vert pour autant car les 3 erreurs HIGH seront toujours là

```text
│ ghcr.io/lulilu61/sdv-m1-tp-cicd:ci (ubuntu 24.04) │ ubuntu │ 3 │
│ app/app.jar                                       │ jar    │ 0 │
│ libc-bin │ CVE-2026-136270 │ HIGH │ fixed │ 2.39-0ubuntu8.12 │ 2.39-0ubuntu8.13 │ The OUTPUT_CHARSET environment variable is not sanitized and …
```
## Étape 10

``git grep -n "uses:" -- .github/workflows``

```text
.github/workflows/ci.yml:24:        uses: actions/checkout@v5
.github/workflows/ci.yml:27:        uses: actions/setup-java@v5
.github/workflows/ci.yml:38:        uses: dorny/test-reporter@d1b5dff021aa968b288b02285a8bf47471c5928a  # v3.2.0
.github/workflows/ci.yml:46:        uses: actions/upload-artifact@v7
.github/workflows/image.yml:20:        uses: actions/checkout@v5
.github/workflows/image.yml:26:        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069  # v4.4.1
.github/workflows/image.yml:29:        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
.github/workflows/image.yml:47:        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25  # v0.36.0
.github/workflows/image.yml:59:        uses: github/codeql-action/upload-sarif@v4
.github/workflows/image.yml:65:        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25  # v0.36.0
.github/workflows/image.yml:75:        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550  # v4.8.0
.github/workflows/image.yml:83:        uses: docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302  # v6.2.0
.github/workflows/image.yml:92:        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
```

## Le SBOM

```text
target\bom.json:134:      "purl" : "pkg:maven/org.apache.logging.log4j/log4j-core@2.26.1?type=jar",
(Get-Content target/bom.json -Raw | ConvertFrom-Json).components.Count
2
Select-String -Path target/bom.json -Pattern "junit"   → aucune ligne
```

Le SBOM liste 2 composants (log4j-core et log4j-api) ; log4j-core y figure en 2.26.1 avec son purl.
JUnit en est absent : sa dépendance est en `<scope>test</scope>`, elle sert aux tests et n'est pas livrée dans le jar.

# TP 11

## Note 1 : versions calculées (étapes 4, 5 et 6)

| PR fusionnée | Version attendue (heure) | Version proposée |
| ------------ | ------------------------ | ---------------- |
| `fix: modification readme.md et journal.md` | 0.1.1 (10:50) | 0.1.1 |
| `feat: section d'utilisation dans le README` | 0.2.0 (11:41) | 0.2.0 |
| `feat!: changement incompatible pour le TP 11` | 1.0.0 (12:05) | 1.0.0 |

- Première PR feat! fusionnée sous le titre « Tp11 breaking » (#22) : sans type, ignorée par release-please ; refaite en #23 avec le bon titre.

## Note 2 : checks de la Release PR (étapes 7 et 8)

- 12:10 : 0 check sur la Release PR (2 workflows en attente d'approbation, aucun lancé), à cause de la règle anti-boucle du GITHUB_TOKEN. Prédiction après réouverture : 4 checks (CI / build (21), CI / build (25), Image / image, Code scanning results / Trivy).
- 15:48 : 4 checks réels après réouverture. Prédiction juste.

## Note 3 : première release (étape 9)

- Tag : v1.0.0
- Début du CHANGELOG :

```text
# Changelog
## 1.0.0 (2026-12-10)
### ⚠ BREAKING CHANGES
```

- image.yml lancé sur le tag v1.0.0 : non. Le tag a été poussé par release-please avec le GITHUB_TOKEN, qui ne déclenche aucun autre workflow.

## Note 4 : release à la main (étapes 13 et 14)

```text
What's Changed
* fix: précision dans le README by @Lulilu61 in #25
* chore(main): release 1.0.1 by @github-actions[bot] in #26
Full Changelog: v1.0.0...v0.0.1-test
```

- Le CHANGELOG porte un numéro de version calculé et daté, et range les changements par type (Bug Fixes, Features, Breaking changes). Les notes générées listent toutes les PR en vrac, y compris la PR de release.
- image.yml s'est lancé sur le tag v0.0.1-test : créé avec mon jeton (gh), pas avec le GITHUB_TOKEN.