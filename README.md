# Prova do 3º bimestre — ScreenMatch fullstack

Prova prática do 3º bimestre (curso de Java da Alura): transformar o ScreenMatch —
antes só console — em uma API REST com Spring Boot e conectá-la ao front-end
HTML/CSS/JS do curso. O repositório reúne os dois subprojetos.

## O que é

- **`3356-java-screenmatch-web-main/`** — a API REST (Spring Boot 3.1.1, Java 17):
  séries salvas no PostgreSQL via Spring Data JPA, com rotas
  `GET /series`, `/series/top5`, `/series/lancamentos` e `/series/{id}`,
  configuração de CORS e integração com a API OMDB (`ConsumoApi`, `ConverteDados`)
  e um serviço de consulta ao ChatGPT (`ConsultaChatGPT`, `openai-gpt3-java`).
  O `principal/Principal.java` mantém a versão antiga de console do projeto.
- **`3356-java-web-front-main/`** — o front-end do curso (desenvolvido por
  Monica Hillman): `index.html` (lançamentos, top 5, título por categoria) e
  `detalhes.html`. Os `scripts/` buscam os dados da API em `localhost:8080`
  (`getDados.js`) e montam as listas.

## Como rodar

**API** (requer PostgreSQL com o banco `series` e credenciais em
`src/main/resources/application.properties`):

```bash
cd 3356-java-screenmatch-web-main/3356-java-screenmatch-web-main
./mvnw spring-boot:run
```

**Front**: abra a pasta `3356-java-web-front-main/` no VS Code com a extensão
Live Server e abra o `index.html` — ou sirva a pasta estática de qualquer jeito.

## Estrutura

```
Prova_3BI/
├── 3356-java-screenmatch-web-main/
│   └── 3356-java-screenmatch-web-main/   # projeto Maven
│       └── src/main/java/br.com.screenmatch/
│           ├── controller/   # SerieController
│           ├── service/      # ConsultaChatGPT, ConsumoApi, SerieService…
│           ├── model/        # Serie, Episodio, Categoria, DTOs da OMDB
│           ├── repository/   # SerieRepository (JPA)
│           └── dto/          # SerieDTO
└── 3356-java-web-front-main/
    ├── index.html / detalhes.html
    ├── css/
    └── scripts/              # getDados.js, index.js, series.js
```