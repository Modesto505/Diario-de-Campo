# Diário de Campo

Aplicativo Android nativo (Kotlin) para registrar lugares visitados usando os recursos do próprio smartphone: **câmera, microfone, GPS, internet e giroscópio**. Cada registro guarda título, descrição, foto, áudio, coordenadas, endereço aproximado e uma leitura do giroscópio, tudo salvo localmente em SQLite.

## Objetivo do projeto

Trabalho acadêmico de desenvolvimento mobile, com foco em demonstrar o uso prático de hardware e software do aparelho (permissões em tempo de execução, ciclo de vida de Activities, sensores, mídia, rede e persistência), sem servidor próprio, login ou serviços pagos.

## Tecnologias utilizadas

| Item | Escolha |
|---|---|
| Linguagem | Kotlin 1.9.24 |
| Interface | XML + Activities + Material Components + ViewBinding |
| Banco de dados | SQLite com `SQLiteOpenHelper` |
| Rede | `HttpURLConnection` em thread de segundo plano (sem bibliotecas extras) |
| Serviço online | OpenStreetMap Nominatim (geocodificação reversa, gratuito) |
| Build | Gradle 8.7, Android Gradle Plugin 8.5.2, JDK 17 |
| SDK | `minSdk 26` (Android 8.0), `targetSdk` e `compileSdk 34` |

Dependências: `core-ktx`, `appcompat`, `material`, `recyclerview`. Nada além disso.

## Recursos do smartphone explorados

| Recurso | Como é usado | Classe |
|---|---|---|
| Câmera | `ACTION_IMAGE_CAPTURE` via `ActivityResultContracts.TakePicture` e `FileProvider`; a foto fica em `files/fotos/` (não precisa da permissão CAMERA) | `NovoRegistroActivity`, `FileUtils` |
| Microfone | `MediaRecorder` (AAC/.m4a) e `MediaPlayer`; arquivo em `files/audios/` | `AudioHelper` |
| GPS | `LocationManager` (GPS + rede), permissão em tempo de execução, timeout de 30 s | `LocationHelper` |
| Internet | Nominatim `/reverse` com `User-Agent` próprio | `GeocodingHelper` |
| Giroscópio | `SensorManager` + `Sensor.TYPE_GYROSCOPE`, valores X/Y/Z em rad/s em tempo real | `GyroscopeHelper` |
| Armazenamento | SQLite guarda só os **caminhos**; arquivos ficam no armazenamento interno privado | `DatabaseHelper` |

## Estrutura

```
app/src/main/
├── java/com/diariodecampo/
│   ├── MainActivity.kt                 lista de registros e botão "Novo Registro"
│   ├── activities/
│   │   ├── NovoRegistroActivity.kt     criação do registro (todos os recursos)
│   │   └── DetalhesRegistroActivity.kt detalhes, reprodução do áudio e exclusão
│   ├── adapters/RegistroAdapter.kt     cards da lista
│   ├── database/DatabaseHelper.kt      SQLiteOpenHelper (tabela "registros")
│   ├── models/Registro.kt              modelo de dados
│   └── utils/                          AudioHelper, GeocodingHelper, GyroscopeHelper,
│                                       LocationHelper, FileUtils, ImageUtils, FormatUtils
├── res/ (layout, drawable, values, xml, mipmap-anydpi-v26)
└── AndroidManifest.xml
```

Tabela `registros`: `id, titulo, descricao, data_hora, caminho_foto, caminho_audio, latitude, longitude, endereco, giroscopio_x, giroscopio_y, giroscopio_z`.

## Como abrir e executar no Android Studio

1. Instale o **Android Studio** (versão recente, com JDK 17 embutido).
2. `File > Open` e selecione a pasta `DiarioDeCampo` (a que contém `settings.gradle.kts`).
3. Aguarde o **Gradle Sync** (a primeira vez baixa o Gradle 8.7 e as dependências; precisa de internet). Se o Android Studio sugerir atualizar o Android Gradle Plugin, pode recusar ou aceitar.
4. Se pedir, instale o **Android SDK Platform 34** (`Tools > SDK Manager`).
5. Conecte um smartphone com **Depuração USB** ativada (ou crie um emulador) e clique em **Run ▶**.

Pelo terminal: `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`). O APK sai em `app/build/outputs/apk/debug/`.

## Como testar cada funcionalidade

1. **Novo registro**: na tela inicial, toque em *Novo Registro*.
2. **Câmera**: toque em *Tirar foto*, tire a foto e confirme. A prévia aparece na tela. Não é pedida permissão de câmera, pois o app de câmera do sistema faz a captura.
3. **Microfone**: toque em *Gravar* e aceite a permissão. Um ponto vermelho piscando indica gravação ativa. Toque em *Parar*, depois em *Ouvir gravação* para reproduzir antes de salvar.
4. **GPS + internet**: toque em *Obter localização atual* e aceite a permissão. As coordenadas aparecem e, em seguida, o endereço é buscado no Nominatim. Sem internet, o endereço falha com aviso, mas o registro ainda pode ser salvo.
5. **Giroscópio**: na seção *Sensor de movimento*, gire e incline o aparelho e veja X, Y e Z mudando (rad/s). Parado, os valores ficam perto de zero. Uma leitura é gravada ao salvar.
6. **Salvar**: preencha título e descrição (obrigatórios) e toque em *Salvar registro*. O card aparece na lista.
7. **Detalhes**: toque no card ou em *Detalhes*. Veja todos os dados e reproduza o áudio.
8. **Persistência**: feche o app por completo e abra de novo; os registros continuam lá.
9. **Exclusão**: nos detalhes, toque na lixeira e confirme. O registro, a foto e o áudio são apagados.

## Permissões e emuladores

- Declaradas: `INTERNET`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `RECORD_AUDIO`. Localização e microfone são pedidas **em tempo de execução**, com explicação e atalho para as configurações se forem negadas.
- Sem permissões de armazenamento externo: tudo fica em `context.filesDir`.
- **Localização no emulador**: o emulador não tem GPS real. Em *Extended controls (...) > Location*, defina um ponto e clique em *Set location*, depois toque no botão do app. Sem isso, o app mostra uma mensagem explicativa (nunca usa coordenadas inventadas).
- **Giroscópio no emulador**: use *Extended controls > Virtual sensors > Device Pose* para simular rotação. Em aparelho real, basta mexer o celular. Se o aparelho não tiver giroscópio, o app avisa.
- **Câmera no emulador**: funciona com a câmera virtual; é preciso ter um app de câmera instalado.
- **Microfone no emulador**: pode usar o microfone do computador (*Extended controls > Microphone*).

## Observações sobre o serviço Nominatim

O Nominatim é um serviço público e gratuito com [política de uso](https://operations.osmfoundation.org/policies/nominatim/): máximo de 1 requisição por segundo e `User-Agent` identificando o app. Este app faz **uma única consulta por localização obtida**, sem laços ou consultas automáticas repetidas. Se for publicar o app, edite a constante `USER_AGENT` em `GeocodingHelper.kt` incluindo um e-mail de contato.

## Limitações conhecidas

- Os dados da lista são lidos do SQLite na thread principal (consulta pequena, sem BLOBs). Para listas grandes, mover para segundo plano.
- Sair da tela de novo registro sem salvar descarta a foto e o áudio (os arquivos temporários são apagados).
- `onUpgrade` do banco recria a tabela; em uma versão futura seria preciso criar migrações para não perder dados.

## Publicar no GitHub

```bash
git init
git add .
git commit -m "Diário de Campo: versão inicial"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```
O `.gitignore` já exclui `build/`, `.gradle/`, `.idea/` e `local.properties`.
