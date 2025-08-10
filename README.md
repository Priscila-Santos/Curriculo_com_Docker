# Projeto Docker Compose para Currículo Online em Apache

Este projeto demonstra como servir uma aplicação HTML estática usando o container oficial do Apache (httpd) orquestrado pelo Docker Compose. A aplicação exibe um currículo online estiloso de uma desenvolvedora, com informações de portfólio, ferramentas, formação, projetos e contato.

---

## Sumário

- [Requisitos](#requisitos)  
- [Estrutura do Projeto](#estrutura-do-projeto)  
- [Arquivo `docker-compose.yml`](#arquivo-docker-composeyml)  
- [Conteúdo da Aplicação](#conteúdo-da-aplicação)  
- [Como Executar](#como-executar)  
- [Acessando a Aplicação](#acessando-a-aplicação)  
- [Tecnologias Utilizadas](#tecnologias-utilizadas)  
- [Autor](#autor)  

---

## Requisitos

- Docker Desktop instalado no sistema operacional.  
- Versão mínima do Docker Compose 3.8.  
- Conexão com a internet para baixar a imagem do Apache.  

---

## Estrutura do Projeto

A seguir a hierarquia de diretórios e arquivos do repositório:

```
resume-apache/
│
├── docker-compose.yml
└── app/
    ├── index.html
    └── styles.css
```

- A pasta `app/` contém todos os arquivos da aplicação estática.  
- O arquivo `docker-compose.yml` define o serviço Apache e como montar os volumes.  

---

## Arquivo `docker-compose.yml`

```yaml
version: '3.8'

services:
  web:
    image: httpd:2.4
    container_name: resume_apache
    ports:
      - "8080:80"
    volumes:
      - ./app:/usr/local/apache2/htdocs/
```

- A imagem `httpd:2.4` inicia um servidor Apache atualizado.  
- A porta 80 do container é exposta na porta 8080 do host.  
- O volume monta o conteúdo de `./app` para o diretório padrão do Apache.  

---

## Conteúdo da Aplicação

Dentro de `app/` há dois arquivos principais:

- `index.html`: página HTML com as seções de portfólio, ferramentas, educação, projetos e contato.  
- `styles.css`: estilos CSS para layout responsivo, tipografia e design limpo.  

---

## Como Executar

1. Abra um terminal na pasta raiz `resume-apache`.  
2. Execute o comando abaixo para subir o serviço em segundo plano:  
   
   ```bash
   docker compose up -d
   ```  
3. Aguarde até que o container seja iniciado e esteja em execução.  

---

## Acessando a Aplicação

Após subir o container, abra o navegador e acesse:

```
http://localhost:8080
```

Você verá o currículo online estilizado da desenvolvedora.

---

## Tecnologias Utilizadas

- Docker Compose (orquestração de containers)  
- Apache HTTP Server (`httpd:2.4`)  
- HTML5 e CSS3  

---

## Autor

Priscila Santos  
 

- [GitHub](https://www.linkedin.com/in/priscilasdsantos/)
- [LinkedIn](https://github.com/Priscila-Santos/)



