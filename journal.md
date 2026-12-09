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
No conflicts with base branch```
