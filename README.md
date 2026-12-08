# flutter-riverpod

Ejemplos de tipos de providers de Riverpod.

## Stack

- Flutter
- Dart SDK >=3.5.0 <4.0.0
- Riverpod 3.4.3
- go_router 17.3.0
- Dio 5.9.2

## Arquitectura

- `ProviderScope` en raíz; el router también es un provider (`@riverpod`).

### Estructura

| Ruta | Contenido |
|---|---|
| `lib/presentation/screens/` | Un ejemplo numerado por tipo de provider |
| `lib/presentation/providers/` | Providers |
| `lib/config/ · lib/domain/` | Router, tema, helpers, entidad Todo |

## Puesta en marcha

```bash
flutter pub get
dart run build_runner build
flutter run
```

## Scripts

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `dart run build_runner build --delete-conflicting-outputs` | Generar código |
| `flutter build apk` | Build Android |
