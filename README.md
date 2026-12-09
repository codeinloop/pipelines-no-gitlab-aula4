# Aula 4 - Cache

Código da aula 4 do curso [Pipelines no GitLab: Do Zero ao Deploy](https://gitlab.com/codeinloop/pipelines-no-gitlab-do-zero-ao-deploy).

Vídeo: [GitLab #04 — Acelerando sua CI com Cache](https://www.youtube.com/watch?v=FtX-fY6WjX8&list=PLK0fVySRgvBnhMsFpWc74QJEMK4wNJ0U-)

## O que a pipeline mostra

- Um cache padrão em `default:`, com a chave calculada a partir de `file.lock` (`key: files_commits`), `when: always` e `policy: pull`.
- `consome_cache` desliga o cache com `cache: []`.
- `consome_cacheb` herda o cache padrão e termina com `exit 1`, um job que falha de propósito.

## Como usar

1. Faça um fork e rode a pipeline.
2. Altere `file.lock` e rode de novo para ver a chave do cache mudar.
3. Troque `policy` e `when` e compare os logs dos jobs.

## Dúvidas

Abra uma issue neste repositório.
