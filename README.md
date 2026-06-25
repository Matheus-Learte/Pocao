# Poções e Soluções

Site de vendas da loja de poções de Annabelle Merigold, desenvolvido como Atividade Prática 2 de SCC0219 - Introdução ao Desenvolvimento Web.

## Tecnologias

- **Node.js** com ES Modules
- **Express** — servidor web e API REST
- **Sequelize + SQLite** — banco de dados em memória
- **AJAX (fetch)** — comunicação assíncrona com a API

## Estrutura

```
.
├── server.js          # Servidor Express + API REST
├── package.json
└── public/
    ├── index.html     # Página pública (loja)
    └── admin.html     # Painel de administração
```

## Configuração e Execução

**Pré-requisito:** Node.js 18+

```bash
# Instalar dependências
npm install

# Iniciar servidor
npm start
```

Acesse em: [http://localhost:3000](http://localhost:3000)

> O banco de dados é reiniciado a cada execução (SQLite in-memory). As poções iniciais são cadastradas automaticamente ao subir o servidor.

## Páginas

- **`/`** — Página da loja com descrição, histórico (desde 1867), seção de produtos e rodapé de contato.
- **`/admin.html`** — Painel para cadastrar e remover poções.

## API

| Método   | Rota            | Descrição             |
|----------|-----------------|-----------------------|
| `GET`    | `/pocoes`       | Lista todas as poções |
| `POST`   | `/pocoes`       | Cadastra nova poção   |
| `DELETE` | `/pocoes/:id`   | Remove uma poção      |

### Campos de uma Poção

| Campo       | Tipo     | Obrigatório |
|-------------|----------|-------------|
| `nome`      | string   | ✅          |
| `descricao` | string   | ❌          |
| `imagem`    | string   | ❌          |
| `preco`     | number   | ✅          |

### Exemplo de requisição

```bash
# Listar poções
curl http://localhost:3000/pocoes

# Cadastrar poção
curl -X POST http://localhost:3000/pocoes \
  -H "Content-Type: application/json" \
  -d '{"nome": "Poção da Sorte", "preco": 250, "descricao": "Garante sorte por 1 dia.", "imagem": "https://exemplo.com/foto.jpg"}'

# Remover poção (id = 1)
curl -X DELETE http://localhost:3000/pocoes/1
```
