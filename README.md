# SavePoint

**Sua biblioteca. Seu progresso. Seu próximo jogo.**

SavePoint é um aplicativo Android desenvolvido em Kotlin com Jetpack Compose. O projeto permite organizar uma biblioteca de jogos, acompanhar o progresso e conectar uma conta Steam para consultar os jogos associados ao perfil.

O aplicativo utiliza persistência local com Room, preferências com DataStore e comunicação com serviços externos. A autenticação Steam é intermediada por uma API própria em Spring Boot.

## Funcionalidades

- **Explorar:** pesquisar jogos e consultar informações disponíveis por meio de serviços externos.
- **Biblioteca:** organizar os jogos cadastrados e consultar seus detalhes.
- **Backlog:** acompanhar os jogos que o usuário pretende jogar.
- **Perfil:** visualizar informações do perfil e recursos relacionados à conta Steam.
- **Integração com Steam:** iniciar a autenticação Steam e consultar a biblioteca de jogos da conta conectada.
- **Capas de jogos:** obter imagens por meio da integração com a SteamGridDB.
- **Persistência local:** armazenar dados dos jogos com Room.
- **Preferências e sessão:** utilizar DataStore para armazenar preferências e dados da sessão do usuário.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Kotlin | Linguagem principal |
| Jetpack Compose | Construção das interfaces |
| Material Design 3 | Componentes e padrões visuais |
| Navigation Compose | Navegação entre telas |
| ViewModel | Gerenciamento de estado da interface |
| Room | Persistência local |
| DataStore Preferences | Preferências e dados da sessão |
| Ktor Client | Comunicação HTTP com APIs |
| Kotlin Coroutines | Operações assíncronas |
| Kotlin Serialization | Serialização de dados |
| Coil | Carregamento de imagens |
| Gradle | Automação e gerenciamento do build |
| KSP | Geração de código para Room |

## Arquitetura e organização

O aplicativo separa a interface, o gerenciamento de estado e o acesso aos dados. A organização principal do código está distribuída em:

```text
app/
└── src/main/java/br/unasp/savepoint/
    ├── data/
    │   ├── dao/
    │   ├── database/
    │   ├── local/
    │   ├── model/
    │   ├── preferences/
    │   ├── remote/
    │   └── repository/
    ├── ui/
    │   ├── navigation/
    │   ├── screens/
    │   └── theme/
    ├── viewmodel/
    ├── MainActivity.kt
    └── SavePointApplication.kt
```

### Responsabilidades

- **Data:** reúne modelos, DAOs, banco de dados, fontes de dados locais e remotas e repositórios.
- **UI:** contém as telas, os componentes visuais, o tema e a navegação.
- **ViewModel:** gerencia o estado apresentado pelas telas e coordena as operações solicitadas pela interface.
- **Repository:** centraliza o acesso às fontes de dados e abstrai a origem local ou remota das informações.

## Integração com a API SavePoint

O aplicativo se comunica com o backend próprio do SavePoint:

- **Repositório:** [SavePoint-API](https://github.com/jesmuniz/SavePoint-API)
- **URL base de produção:** `https://savepoint-api-tif2.onrender.com/`

A API foi desenvolvida com Java e Spring Boot. Ela intermedeia o processo de autenticação com a Steam, emite tokens JWT e disponibiliza a consulta à biblioteca de jogos do usuário autenticado.

### Fluxo de autenticação Steam

1. O aplicativo inicia o processo de login abrindo o endpoint `GET /api/steam/auth/login` no backend.
2. O backend conduz a autenticação OpenID com a Steam e valida a resposta recebida.
3. Após a autenticação, o backend gera um código temporário de uso único e redireciona o usuário para o aplicativo por meio do deep link `br.unasp.savepoint://auth/callback`.
4. O aplicativo recebe o código de autenticação e envia esse código ao endpoint `POST /api/auth/exchange`.
5. O backend valida e consome o código temporário e retorna um token de acesso JWT, o identificador interno do usuário e o Steam ID.
6. O aplicativo armazena os dados da sessão localmente. O token é criptografado antes de ser persistido pelo componente de armazenamento da sessão.
7. Nas chamadas protegidas, o aplicativo utiliza o token de acesso no formato Bearer.

O token JWT possui validade definida pelo backend. Quando a sessão é encerrada no aplicativo, os dados locais da sessão são removidos.

### Configurações de privacidade da Steam

Para que a integração com a Steam consiga sincronizar corretamente os jogos e as informações de tempo de jogo, é necessário configurar a privacidade da conta.

**Atenção:** deixar apenas o perfil público não é suficiente. A opção de privacidade dos jogos também precisa permitir o acesso público às informações.

Acesse:

**Perfil Steam → Editar perfil → Configurações de privacidade**

Recomenda-se utilizar as seguintes configurações:

- **Privacidade do perfil:** Pública.
- **Privacidade de jogos:** Pública. (Opcional)
- **Não exibir o meu tempo em jogos para outros usuários:** desmarcada.

![Configurações de privacidade da Steam](screenshots/steam-privacy-settings.png)

A opção *Privacidade de jogos* controla a visibilidade da lista de jogos, conquistas e tempo de jogo. Quando essas informações estão restritas a amigos ou privadas, o SavePoint pode não conseguir recuperar todos os dados da biblioteca.

A opção de ocultar o tempo de jogo também pode impedir que essa informação seja disponibilizada.

**Importante:** essas configurações são controladas pela própria Steam, não pelo SavePoint. Caso os jogos ou as horas jogadas não apareçam após conectar a conta, verifique as configurações de privacidade e tente atualizar a consulta.

### Endpoints utilizados pelo aplicativo

| Método | Endpoint | Finalidade |
|---|---|---|
| `GET` | `/api/steam/auth/login` | Iniciar autenticação Steam |
| `POST` | `/api/auth/exchange` | Trocar o código temporário por token JWT |
| `GET` | `/api/steam/games` | Consultar a biblioteca Steam do usuário autenticado |

A consulta à biblioteca exige autenticação. A API também disponibiliza `GET /` e `GET /api/health` para verificação de disponibilidade.

## Requisitos

- Android Studio compatível com a configuração Gradle do projeto.
- JDK 25, conforme o ambiente utilizado para a configuração atual do projeto.
- Android SDK 37.
- Dispositivo ou emulador Android com API 26 ou superior.
- Conexão com a internet para autenticação e recursos que dependem de serviços externos.

## Configuração e execução

1. Clone o repositório:

   ```bash
   git clone https://github.com/jesmuniz/SavePoint.git
   ```

2. Abra a pasta do projeto no Android Studio.

3. Aguarde a sincronização do Gradle.

4. Na raiz do projeto, configure a chave da SteamGridDB no arquivo `local.properties`:

   ```properties
   STEAMGRIDDB_API_KEY=SUA_CHAVE_AQUI
   ```

5. Sincronize o projeto e execute o aplicativo em um dispositivo ou emulador Android.

### Gerar o APK de debug

No terminal, na raiz do projeto, execute:

```bash
./gradlew assembleDebug
```

No Windows PowerShell, utilize:

```powershell
.\gradlew.bat assembleDebug
```

O APK de debug é gerado em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

> **Atenção às credenciais:** não envie `local.properties` nem chaves de API ao GitHub. A chave configurada no aplicativo é incorporada ao BuildConfig durante a compilação e pode ser extraída de um APK; portanto, essa configuração evita expor a chave no repositório, mas não a transforma em um segredo seguro para distribuição pública. Para proteção mais forte, considere intermediar chamadas que exigem credenciais por um backend.

## 📸 Screenshots

As imagens abaixo estão organizadas em pares para facilitar a visualização das principais áreas do aplicativo.

### Tela de exploração

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/explorar-1.png" width="100%" alt="Tela de exploração 1">
    </td>
    <td align="center" width="50%">
      <img src="screenshots/explorar-2.png" width="100%" alt="Tela de exploração 2">
    </td>
  </tr>
</table>

### Biblioteca

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/biblioteca-1.png" width="100%" alt="Biblioteca 1">
    </td>
    <td align="center" width="50%">
      <img src="screenshots/biblioteca-2.png" width="100%" alt="Biblioteca 2">
    </td>
  </tr>
</table>

### Backlog

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/backlog-1.png" width="100%" alt="Backlog 1">
    </td>
    <td align="center" width="50%">
      <img src="screenshots/backlog-2.png" width="100%" alt="Backlog 2">
    </td>
  </tr>
</table>

### Detalhes do jogo

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/detalhes-jogo-1.png" width="100%" alt="Detalhes do jogo 1">
    </td>
    <td align="center" width="50%">
      <img src="screenshots/detalhes-jogo-2.png" width="100%" alt="Detalhes do jogo 2">
    </td>
  </tr>
</table>

### Perfil

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/perfil-1.png" width="100%" alt="Perfil 1">
    </td>
    <td align="center" width="50%">
      <img src="screenshots/perfil-2.png" width="100%" alt="Perfil 2">
    </td>
  </tr>
</table>

## Repositórios relacionados

- [SavePoint — Aplicativo Android](https://github.com/jesmuniz/SavePoint)
- [SavePoint-API — Backend](https://github.com/jesmuniz/SavePoint-API)

## Contexto acadêmico

Projeto desenvolvido como parte das atividades acadêmicas do curso de Ciência da Computação do Centro Universitário Adventista de São Paulo (UNASP).
