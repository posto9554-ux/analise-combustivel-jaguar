# Análise de Combustível Jaguar

App profissional para análises de Gasolina, Etanol e Diesel com painel admin e Firebase.

## Acessos iniciais

- Admin: `admin` / `jaguar123`
- Postos: `correntao`, `perine`, `marques`, `sampaio`, `embaixador`, `itamaraty`, `mb`, `betel`, `primavera`, `armando`
- Senha dos postos: `1234`

## Como publicar no Vercel

1. Envie todos os arquivos para o repositório GitHub.
2. No Vercel, importe o repositório.
3. Framework: Vite.
4. Build Command: `npm run build`.
5. Output Directory: `dist`.
6. Clique em Deploy.

## Firebase

O Firebase já está configurado em `src/firebase.js`.
Crie/ative o Cloud Firestore e deixe as regras em modo teste durante a implantação.

## Testes

```bash
npm install
npm test
```
