# Chroma DB

Chroma DB on port 11400
```bash
docker run -d --name chroma -p 11400:8000 -v chroma:/chroma/chroma --restart unless-stopped --env=IS_PERSISTENT=TRUE --health-cmd="curl -f http://localhost:8000/api/v1/heartbeat" --health-interval=30s --health-start-period=90s --health-timeout=10s --health-retries=3 chromadb/chroma
```

```bash
npx repomix --remote 'https://github.com/spring-projects/spring-ai/tree/2.0.0-M4' --style markdown --remove-comments --remove-empty-lines --include '*/**/*.adoc' --ignore '.github, .mvn, */**/test/**/*, */**/tokenizer.json, */**/*.svg, */**/META-INF/**/*, */**/*.jpg, */**/*.jpeg, */**/*.png'
```