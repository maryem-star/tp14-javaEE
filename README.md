# ens-springbash

Ce projet permet d'automatiser le cycle de vie de l'application Spring Boot à l'aide de scripts Bash (construction, exécution, arrêt, déploiement).

## Scripts disponibles :
- `scripts/run.sh` : Exécute l'application en arrière plan via `mvn spring-boot:run`.
- `scripts/stop.sh` : Arrête le processus Spring Boot.
- `scripts/logs.sh` : Affiche les derniers logs.
- `scripts/deploy.sh` : Compile le projet avec Maven et l'exécute via le `.jar` généré.
