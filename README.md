# 📚 LiterAlura - Catálogo de Livros com Java e Gutendex API  

Criei um catálogo digital de livros em Java que busca dados de uma API gratuita (Gutendex) e armazena no PostgreSQL. O programa tem um menu 
interativo para pesquisar livros, listar autores e filtrar por idioma ou ano. Foi desafiador integrar a API com o banco de dados, mas o
resultado ficou como uma estante virtual organizada!

**Um projeto Java com Spring Boot que consome a API Gutendex para criar um catálogo de livros, com persistência em PostgreSQL e menu interativo no terminal.**  

---

## ✨ Funcionalidades  

✅ **Buscar livro por título** (via API Gutendex)  
✅ **Listar livros registrados** (do banco de dados)  
✅ **Listar autores** (com anos de nascimento/falecimento)  
✅ **Filtrar autores por ano** (ex: autores vivos em 1800)  
✅ **Filtrar livros por idioma** (pt, en, es, fr, etc.)  
⭐ **Extras**: Top 10 livros mais baixados  

---

## 🛠 Tecnologias  

| **Tecnologia**       | **Descrição**                                  |
|----------------------|-----------------------------------------------|
| Java 17              | Linguagem principal                           |
| Spring Boot 3.2      | Framework para aplicação web                  |
| PostgreSQL           | Banco de dados relacional                    |
| Gutendex API         | Fonte de dados de livros gratuitos           |
| Gradle               | Gerenciamento de dependências                |

---

## 🚀 Como Executar  

### Pré-requisitos  
- Java 17+  
- PostgreSQL instalado  
- IntelliJ IDEA (ou outra IDE)  

### Passo a Passo  
1. **Clone o repositório**:  
   ```bash
   git clone (https://github.com/Soso18887/Catalogo-de-Livros)
   ```

2. **Configure o banco de dados**:  
   - Crie um banco chamado `literalura_db` no PostgreSQL  
   - Atualize as credenciais em `src/main/resources/application.properties`:  
     ```properties
     spring.datasource.username=sssOPHI
     spring.datasource.password=Gdrfa8794T9ashhj
     ```

3. **Execute a aplicação**:  
   - Rode `LiteraluraApplication.java`  
   - O menu interativo aparecerá no console!  

---

## 📸 Demonstração  

### Menu Principal  
```bash
=== CATÁLOGO LITERALURA ===
1 - Buscar livro por título
2 - Listar livros registrados
3 - Listar autores
4 - Buscar autores por ano
5 - Buscar livros por idioma
0 - Sair


---

## 📌 Estrutura do Código  

```
src/
├── main/
│   ├── java/
│   │   └── com.catalogodelivros.literalura/
│   │       ├── model/       # Entidades (Autor, Livro)
│   │       ├── repository/  # Interfaces JPA
│   │       ├── service/     # Lógica de negócio
│   │       ├── dto/         # Objetos para a API
│   │       └── controller/  # Menu interativo
│   └── resources/
│       └── application.properties
```

---

## 💡 Aprendizados  

- **Consumo de API REST** com Spring Boot  
- **Persistência de dados** com JPA e PostgreSQL  
- **Design de entidades** relacionais (1:N entre Autor e Livro)  
- **Tratamento de erros** em requisições externas  


--- 

Feito com ❤️ por SOPHIA =)  
🔗 [LinkedIn] (https://www.linkedin.com/in/sophia-mendes-sampaio-023990236/)      |    🌐 [Portfólio] (https://github.com/Soso18887)

--- 
✍️ Autoria

• Desenvolvido por Sophia Mendes Sampaio, estudante da Formação Back-End da Alura 👩‍💻
• Siga-me no GitHub: https://github.com/Soso18887
• Obrigada por chegar até aqui =) 😊


_______________________________________________________________________________________________
    ⭐ O desafio foi criar um catálogo de livros digital usando Java, onde eu pude
    buscar informações de livros através da API Gutendex (que tem dados gratuitos
    do Projeto Gutenberg) e salvar esses dados num banco de dados PostgreSQL. ⭐

📌Basicamente, eu fiz um programa de linha de comando que:
- Pede pro usuário digitar o nome de um livro,
- Busca os detalhes desse livro na internet (título, autor, idioma e quantas vezes foi baixado),
- Guarda tudo num banco de dados organizadinho,
- E ainda deixa a pessoa explorar os livros cadastrados de várias formas - filtrando por idioma,
 vendo autores de uma determinada época, etc.

     A parte mais legal 😊 foi aprender a conectar o Java com uma API de verdade e fazer ele "conversar" 👩‍💻
    com o banco de dados. No final, ficou tipo uma estante virtual bem organizada, onde dá pra
      encontrar livros de um jeito super fácil!** ⭐
