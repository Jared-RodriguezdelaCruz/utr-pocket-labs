# UTR Pocket Labs — Móvil

Sistema de Control de Laboratorios de Cómputo (**Proyecto C**) de la Universidad Tecnológica El Retoño (UTR). App Android en React Native + Expo para alumnos: ven el mapa de PCs, se asignan un equipo y lo liberan, con reporte de falla si hace falta. Consume la API REST del curso con doble JWT (`x-api-token` + `Authorization: Bearer`).

La versión web, que además tiene el panel de administración (C4), está en el repositorio independiente `utr-nexus-web`.

## Stack

| Herramienta | Versión |
|---|---|
| Expo SDK | 58 |
| React Native | 0.88 |
| React | 19 |
| React Navigation (native-stack + bottom-tabs, API estática) | 7 |
| expo-secure-store | 58 |
| axios | 1 |

Requisitos:
- Node.js LTS y npm (probado con Node 22).
- Para compilar el APK:
  - Android Studio con el Android SDK. Configura `ANDROID_HOME` (Windows: `%LOCALAPPDATA%\Android\Sdk`).
  - El JDK que trae Android Studio (`jbr`); el APK se compiló con su JDK 25.
  - CMake 4.x, desde Android Studio → Settings → Languages & Frameworks → Android SDK → SDK Tools → Show Package Details → CMake. El CMake 3.22.1 que viene por defecto no soporta rutas largas en Windows.

## Instalación

```bash
git clone https://github.com/Jared-RodriguezdelaCruz/utr-pocket-labs.git
cd utr-pocket-labs
npm install
cp .env.example .env      # PowerShell: Copy-Item .env.example .env
npx expo start
```

Escanea el QR con Expo Go o presiona `a` para abrirla en el emulador de Android.

## Variables de entorno

| Variable | Descripción |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | URL base de la API, incluye `/api` |
| `EXPO_PUBLIC_API_APP_TOKEN` | Token del equipo enviado en el header `x-api-token` |

- La API del curso está en `https://proyecto-idgs9-v1.onrender.com/api`, con Swagger en <https://proyecto-idgs9-v1.onrender.com/api/docs/>. Es pública y usa HTTPS, así que funciona igual en Expo Go, en el emulador y en el APK.
- El token del equipo lo da el docente. Va solo en `.env`, que está en `.gitignore`; únicamente se versiona `.env.example`.
- Todo lo que empieza con `EXPO_PUBLIC_` queda dentro del APK. El token identifica a la app, no es un secreto.
- Si cambias `.env`, reinicia Metro con `npx expo start --clear`.

## Pantallas

| Pantalla | Qué hace | Endpoints |
|---|---|---|
| Iniciar sesión | Correo y contraseña con validación. Rechaza las cuentas ADMIN: la administración es solo web. | `POST /auth/login` |
| Crear cuenta | Nombre, matrícula de 4 dígitos, correo `@utr.edu.mx` y contraseña. La cuenta se crea como USER. | `POST /auth/register` |
| C1 Mapa | Laboratorios en una fila horizontal y PCs en `FlatList`, con filtro por estatus y los colores del kit. | `GET /labs/computers` |
| C2 Asignar equipo | Hoja inferior sobre el mapa: horas de uso y materia. Al asignar abre Mi sesión. | `POST /labs/assignments` |
| C3 Mi sesión | Equipo asignado, liberar y reportar falla (mínimo 5 caracteres). Estado vacío si no hay equipo. | `GET /labs/assignments`, `PATCH /labs/assignments/:id/release` |

Todas las pantallas con datos tienen estado de carga, error con "Reintentar" y vacío. Los botones se deshabilitan y muestran un spinner mientras hay una petición.

## Arquitectura

```
App.js                SafeAreaProvider > AppNavigator
src/
├── navigation/       AppNavigator (stack raíz: Login, Register, Main, AssignComputer)
│                     MainTabs (pestañas Mapa y Mi sesión)
├── screens/          LoginScreen, RegisterScreen, LabsGridScreen (C1),
│                     AssignComputerScreen (C2), ActiveSessionScreen (C3)
├── components/       PrimaryButton, StatusBadge, ErrorState, HeaderBrand, LogoutButton
├── services/         apiClient (único cliente HTTP), authService, labService
└── utils/            constants, session (expo-secure-store), httpErrors, styles
```

- Las pantallas no importan `axios`: toda petición pasa por `src/services/`.
- La app siempre arranca en `Login`. Si ya hay sesión guardada pasa directo a las pestañas con `navigation.replace('Main')`.
- C2 se abre como `transparentModal` encima del mapa, para que se vea como hoja inferior.

### Seguridad (doble JWT)

- `apiClient` agrega `x-api-token` a todas las peticiones y `Authorization: Bearer <token>`, leído de `expo-secure-store`.
- **401** (salvo en `/auth/*`, donde significa credenciales inválidas): se borra la sesión y la pantalla regresa a Login.
- **403**: `Alert.alert('Acceso restringido', ...)`.
- **404 / 409 / 500 / sin red**: mensaje legible con `getErrorMessage()` de `utils/httpErrors.js`.
- Las cuentas ADMIN no pueden entrar; si había una sesión ADMIN guardada se borra al abrir la app.

## Compilación local del APK (sin EAS)

```bash
# 1. generar el proyecto nativo android/ (está en .gitignore)
npx expo prebuild --platform android

# 2. compilar el APK release
cd android && ./gradlew assembleRelease
# PowerShell: cd android; .\gradlew.bat assembleRelease
```

El APK queda en `android/app/build/outputs/apk/release/app-release.apk`. Instálalo con `adb install android/app/build/outputs/apk/release/app-release.apk` o arrastrándolo al emulador.

Notas:
- El `.env` se lee al compilar: revísalo antes de generar el APK.
- El APK release se firma con la keystore de debug de la plantilla. Sirve para la evaluación, no para publicar en Play Store.
- Si cambias `app.json` o agregas un módulo nativo, vuelve a ejecutar `npx expo prebuild --platform android --clean`.
- `prebuild` cambia los scripts `android` e `ios` de `package.json` a `expo run:*`. No los subas: `git restore package.json`.

### En Windows

La parte nativa (CMake + ninja) falla si la ruta del proyecto es larga, como `C:\Users\<usuario>\Documents\...\utr-pocket-labs`. CMake mete la ruta completa dentro de la de cada archivo compilado y supera el límite de 260 caracteres de Windows. Lo que funciona es compilar una copia en una ruta corta, con CMake 4.x. Desde PowerShell:

```powershell
# 1. variables de la terminal (para dejarlas fijas: setx ANDROID_HOME "$env:LOCALAPPDATA\Android\Sdk")
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"

# 2. revisar antes de compilar, desde el repo
npx expo-doctor
npx expo export --platform android

# 3. copiar el proyecto a una ruta corta (incluye node_modules y .env)
robocopy . C:\upl /E /MT:16 /XD .git android .expo

# 4. generar android/ en la copia
cd C:\upl
npx expo prebuild --platform android --clean

# 5. usar CMake 4.x (ajusta la versión a la que instalaste)
Set-Content android\local.properties "cmake.dir=C\:\\Users\\<usuario>\\AppData\\Local\\Android\\Sdk\\cmake\\4.1.2" -Encoding ascii

# 6. compilar (la primera vez tarda unos 8 minutos)
cd android
.\gradlew.bat assembleRelease
```

El APK queda en `C:\upl\android\app\build\outputs\apk\release\app-release.apk`. Para instalarlo en el teléfono (con depuración USB) o en el emulador:

```powershell
adb devices
adb install -r C:\upl\android\app\build\outputs\apk\release\app-release.apk
```

Para comprobarlo: `alumno@equipo-c2.utr` entra al mapa y `admin@equipo-c2.utr` se rechaza.

- En `robocopy`, `/XD` excluye la carpeta en todos los niveles. No agregues `dist` ni otros nombres comunes: también se excluirían dentro de `node_modules` y faltarían archivos de los paquetes.
- Si cambias algo en `src/`, vuelve a copiar (paso 3) y repite el paso 6. Si cambias `app.json` o un módulo nativo, repite también los pasos 4 y 5.
- `C:\upl` es solo para compilar: los cambios se hacen y se suben desde el repo.

## Cuentas de prueba

| Correo | Rol | Resultado en la app |
|---|---|---|
| `alumno@equipo-c2.utr` | USER | Entra al mapa |
| `admin@equipo-c2.utr` | ADMIN | Se rechaza con "Las cuentas de administrador entran por la versión web." |

Las contraseñas las da el docente; no se escriben en el repositorio.

## GitFlow

| Rama | Uso |
|---|---|
| `main` | Versión entregable (APK final). Solo recibe PR desde `develop`. |
| `develop` | Integración del equipo. |
| `feature/<nombre>` | Nueva funcionalidad, nace de `develop`. |
| `fix/<nombre>` | Corrección, nace de `develop`. |

```bash
git switch develop
git pull origin develop
git switch -c feature/<nombre>
# commits atómicos
git push -u origin feature/<nombre>
# Pull Request: feature/<nombre> → develop
```

- Nunca hay commits directos a `main` ni a `develop`.
- Conventional Commits con la descripción en español: `feat(auth): conectar login con authService`.

## Notas de la API

- `GET /labs/assignments` manda `userId`. C3 toma como sesión activa la asignación `ASIGNADA` del usuario que inició sesión.
- No hay un endpoint de laboratorios en el contrato: la lista sale de los laboratorios de `GET /labs/computers`, sin repetidos.
- Al liberar con `reporteFalla: true`, la API pide `descripcionFalla` de al menos 5 caracteres y la PC pasa a Mantenimiento.

## Solución de problemas

**`npx expo ...` o `npm run ...` fallan en Windows con "Cannot find module ...\expo\bin\cli"**: la ruta del proyecto contiene `&` (por ejemplo `Web&Mobil`). Los scripts de npm pasan por `cmd.exe`, que toma `&` como separador de comandos. Mueve o renombra la carpeta a una ruta sin `&`. Mientras tanto puedes llamar la CLI directo: `node node_modules/expo/bin/cli start`.

**`gradlew assembleRelease` falla con `ninja: error: manifest 'build.ninja' still dirty after 100 tries` o `Filename longer than 260 characters`**: la ruta del proyecto es muy larga. Compila desde una copia en ruta corta con CMake 4.x (ver "En Windows"). Borrar las carpetas `.cxx` de `node_modules` no lo arregla, porque se vuelven a generar con la misma ruta.

**Falla con `ninja: error: mkdir(...safeareacontext...): No such file or directory`**, incluso en `C:\upl`: se está usando CMake 3.22.1, cuyo ninja (1.10.2) no admite rutas largas. Instala CMake 4.x y apúntalo con `cmake.dir` en `android\local.properties` (paso 5).

**`subst` (una unidad virtual) no sirve como ruta corta**: Node resuelve la ruta real (`C:\Users\...`) y los módulos nativos se compilan otra vez en la ruta larga. Con el proyecto en la raíz de la unidad, además, el autolinking de Expo falla con `Couldn't find "package.json"`.

**`npx expo prebuild` falla con `Cannot find module ...\node_modules\<paquete>\dist\...`**: la copia quedó incompleta. Vuelve a copiar `node_modules` sin exclusiones: `robocopy <repo>\node_modules C:\upl\node_modules /E`.

**La primera petición tarda o marca "sin conexión"**: la API está en Render y se duerme si nadie la usa. La app espera hasta 30 s; si falla, usa "Reintentar".
