# LAB11 - Projeto Cloud

One-page da Cooperativa CaféSerra (Case 2) publicada em uma EC2 na AWS.

- **index.html**: a página
- **Dockerfile**: imagem com nginx servindo a página
- **.github/workflows/ci-cd.yml**: pipeline que faz o build, testa e publica na EC2 a cada push na main

Rodar local:

```
docker build -t cafeserra .
docker run -d -p 8080:80 cafeserra
```

Dupla:
- Guilherme Melo Freitas - RA 26175093
- Caio Cabral Pinto
