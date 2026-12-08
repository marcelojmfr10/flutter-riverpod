# AGENTS.md — flutter-riverpod

Ejemplos de tipos de providers de Riverpod.

## Stack

- Flutter
- Dart SDK >=3.5.0 <4.0.0
- Riverpod 3.4.3
- go_router 17.3.0
- Dio 5.9.2

## Comandos

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `dart run build_runner build --delete-conflicting-outputs` | Generar código |
| `flutter build apk` | Build Android |

## Estructura

| Ruta | Contenido |
|---|---|
| `lib/presentation/screens/` | Un ejemplo numerado por tipo de provider |
| `lib/presentation/providers/` | Providers |
| `lib/config/ · lib/domain/` | Router, tema, helpers, entidad Todo |

## Arquitectura

- `ProviderScope` en raíz; el router también es un provider (`@riverpod`).

## Convenciones

- Ejemplo nuevo: carpeta `NN_nombre` + ruta.
- Usa codegen de Riverpod.
- `snake_case` en archivos, `PascalCase` en clases; barrel files donde existan.
- Lint con `flutter_lints` (`analysis_options.yaml`).

Más detalle en [README.md](./README.md).
