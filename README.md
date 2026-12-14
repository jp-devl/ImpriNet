# ImpriNet

Sistema web de gestão do parque de impressoras Brother do DETRAN-TO.

- **Consulta pública (somente leitura):** busca de equipamentos por fabricante,
  modelo, setor, subsetor e situação, com fichas resumidas de manutenção.
  Número de série, endereço IP e MAC **não** são publicados na consulta pública.
- **Área administrativa:** login com Firebase Authentication e perfil `admin`
  no Firestore. Permite cadastrar setores, subsetores e impressoras
  (fabricante, modelo, número de série, IP, MAC e situação), acompanhar o
  histórico de alterações e gerar o relatório técnico para a prestadora.

## Stack

- HTML/CSS/JavaScript em arquivo único: `public/index.html`
  (Tailwind via CDN, Three.js para elementos decorativos 3D).
- Firebase Hosting servindo a pasta `public/` (ver `firebase.json`).
- Firebase Authentication (e-mail/senha) e Cloud Firestore para os dados.
- Sem etapa de build e sem dependências instaláveis: não há `package.json`.

> Atenção: `index.html` e `assets/` na raiz do repositório são **legado** e
> não são o que o Firebase Hosting publica. O código vigente é o de `public/`.

## Rodar localmente

Sirva a pasta `public/` com qualquer servidor estático, por exemplo:

```bash
npx serve public
# ou
python3 -m http.server 8000 --directory public
```

Em `localhost`/`127.0.0.1`, o app tenta usar os emuladores do Firebase
(Auth na porta 9099 e Firestore na porta 8080). Para isso, instale a
Firebase CLI e suba os emuladores em outro terminal:

```bash
npm install -g firebase-tools
firebase emulators:start --only auth,firestore,hosting
```

Nos emuladores, crie um usuário no Auth e o documento `userRoles/{uid}`
com `role: "admin"` no Firestore emulado para acessar a área administrativa.
Sem os emuladores rodando, a consulta pública e o login não carregam dados.

## Publicar

```bash
firebase deploy --only hosting
```

## Cuidados de segurança

- A configuração web do Firebase no código identifica o projeto; ela não é
  uma senha. A proteção real dos dados são as **regras do Firestore** e do
  Authentication — revise-as no console antes de publicar mudanças e
  restrinja a chave de API por referenciadores HTTP no Google Cloud.
- Nunca grave senhas, tokens ou chaves privadas neste repositório.
- Dados internos (número de série, IP, MAC) devem ficar apenas no documento
  administrativo e na tela logada — nunca no documento de consulta pública.
- Faça backup/exportação do Firestore antes de mudanças estruturais ou
  migrações de dados.
