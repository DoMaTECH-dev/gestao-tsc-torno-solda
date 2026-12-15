# TSC Torno e Solda Cirilo — site + painel

Mesmo padrão da Mec Cantele, identidade preto/vermelho/prata.
Página pública em `index.html`, painel do dono em `admin/` (splash com a logo
animada antes do login), dados no Firebase (Firestore, coleção `registros`).

## Para colocar no ar

1. Criar o projeto no Firebase (Authentication e-mail/senha + Firestore).
2. Preencher `admin/firebase-config.js` (trocar os `TODO_FIREBASE_CONFIG`
   e o `TODO_ADMIN_EMAIL` pelo e-mail do dono criado no Authentication).
3. Publicar `firestore.rules` no projeto (regras: só usuário autenticado).
4. Atualizar `.firebaserc` com o ID do projeto, se for usar Firebase Hosting.
5. Subir esta pasta no GitHub e ativar o GitHub Pages (ou Firebase Hosting).

Enquanto o `firebase-config.js` estiver com placeholder, o painel abre a
tela de login com aviso de configuração pendente e não tenta conectar.

## Observações

- O painel começa vazio, sem clientes/dados de outra oficina.
- Dados padrão da empresa (nome, CNPJ, telefone, endereço) já vêm
  preenchidos e podem ser editados em Configurações.
- `logo-animada.mp4` é a logo animada (solda no C + engrenagem girando),
  sem áudio, usada na página pública e no splash do admin.
