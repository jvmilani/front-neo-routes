# neo-routes — Frontend (Vue 3 + Pinia)

Frontend em Vue 3 com Pinia (estado), Vue Router e mapa Leaflet (OpenStreetMap, gratuito).

## Requisitos

- Node 18+
- Backend rodando em `http://localhost:8080` (ou configure `VITE_API_URL`)

## Instalação e execução

```bash
cd frontend
npm install
npm run dev
```

Abre em **http://localhost:5173**. O Vite faz proxy de `/api` para o backend (ver `vite.config.js`).

## Variáveis de ambiente

| Variável        | Descrição                    | Default (dev)     |
|-----------------|------------------------------|-------------------|
| `VITE_API_URL`  | URL base da API do backend   | `''` (usa proxy)  |

Para apontar para outro host: crie `.env` com `VITE_API_URL=http://localhost:8080`.

## Funcionalidades

- **Registrar**: nome, e-mail e senha (mín. 6 caracteres).
- **Entrar**: e-mail e senha; retorna JWT; token guardado em Pinia + localStorage.
- **Mapa**: definir origem (lat/lon), distância em km e **Planejar rota**; ver sugestões e desenhar no mapa (Leaflet + OpenStreetMap).
- **Salvar rota**: logado, escolher uma sugestão e salvar (opcional: nome da rota).
- **Minhas rotas**: listar rotas salvas do usuário (requer login).

## Stack

- **Vue 3** (Composition API)
- **Pinia** (store: auth, routes)
- **Vue Router** (rotas protegidas para Minhas rotas)
- **Leaflet** + **OpenStreetMap** (mapa gratuito, sem API key)
- **Vite** (build e dev server com proxy para o backend)
# front-neo-routes
