# Autenticação Firebase no Android

App Android em Java com cadastro, login e logout de usuários por e-mail e senha usando o Firebase Authentication.

![Demonstração do app](demonstracao.gif)

## Funcionalidades

- Cadastro de usuário com e-mail e senha, com aviso de sucesso ou erro
- Login: se der certo, abre a tela inicial (o erro só aparece no Logcat)
- Logout na tela inicial

## Tecnologias

- Java
- Android SDK (mínimo 24, alvo 33)
- Firebase Authentication 22
- Firebase Realtime Database (dependência configurada)
- AndroidX AppCompat, Material Components e ConstraintLayout

## Telas

| Activity | Função |
|---|---|
| `MainActivity` | Login |
| `Cadastro` | Criação de conta |
| `Home` | Tela do usuário logado, com logout |

## Como rodar

1. Clone o repositório e abra a pasta no Android Studio.
2. Crie um projeto no [Firebase](https://console.firebase.google.com/), ative o login por **E-mail/senha** e registre um app Android com o pacote `com.danrley.projetofirebase`.
3. Baixe o `google-services.json` do seu projeto e coloque em `app/` (o arquivo não vai para o repositório: está no `.gitignore`).
4. Rode em um emulador ou celular.

## O que eu aprendi

- Integrar o Firebase a um app Android
- Usar callbacks assíncronos (`addOnCompleteListener`) para tratar sucesso e erro
- Navegar entre Activities

## Próximos passos

- Mostrar na tela o erro de login (hoje só vai para o Logcat)
- Abrir direto a tela inicial quando o usuário já estiver logado
