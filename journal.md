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
