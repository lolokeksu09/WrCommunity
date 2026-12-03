# WrCommunity — карта репозитория

Локальный Android 3D Editor для моделей GLB. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Импорт и проверка модели | [GlbFileImporter.kt](app/src/main/java/com/wrcommunity/editor/GlbFileImporter.kt) → [GlbIntegrity.kt](app/src/main/java/com/wrcommunity/editor/GlbIntegrity.kt) → [GlbValidation.kt](app/src/main/java/com/wrcommunity/editor/GlbValidation.kt) |
| Выбор части модели касанием | [PartTapGesture.kt](app/src/main/java/com/wrcommunity/editor/PartTapGesture.kt) → [GlbSurfacePicker.kt](app/src/main/java/com/wrcommunity/editor/GlbSurfacePicker.kt) → [GlbSurfacePickerTest.kt](app/src/test/java/com/wrcommunity/editor/GlbSurfacePickerTest.kt) |
| Хранение проектов | [EditorSessionStore.kt](app/src/main/java/com/wrcommunity/editor/EditorSessionStore.kt) → [EditorProjectArchive.kt](app/src/main/java/com/wrcommunity/editor/EditorProjectArchive.kt) → [EditorProjectArchiveTest.kt](app/src/test/java/com/wrcommunity/editor/EditorProjectArchiveTest.kt) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
- [app/src/](app/src)
  - [main/java/com/wrcommunity/editor/](app/src/main/java/com/wrcommunity/editor)
    - [EditorProjectArchive.kt](app/src/main/java/com/wrcommunity/editor/EditorProjectArchive.kt)
    - [EditorSessionStore.kt](app/src/main/java/com/wrcommunity/editor/EditorSessionStore.kt)
    - [GlbFileImporter.kt](app/src/main/java/com/wrcommunity/editor/GlbFileImporter.kt)
    - [GlbIntegrity.kt](app/src/main/java/com/wrcommunity/editor/GlbIntegrity.kt)
    - [GlbSurfacePicker.kt](app/src/main/java/com/wrcommunity/editor/GlbSurfacePicker.kt)
    - [GlbValidation.kt](app/src/main/java/com/wrcommunity/editor/GlbValidation.kt)
    - [PartTapGesture.kt](app/src/main/java/com/wrcommunity/editor/PartTapGesture.kt)
  - [test/java/com/wrcommunity/editor/](app/src/test/java/com/wrcommunity/editor)
    - [EditorProjectArchiveTest.kt](app/src/test/java/com/wrcommunity/editor/EditorProjectArchiveTest.kt)
    - [GlbSurfacePickerTest.kt](app/src/test/java/com/wrcommunity/editor/GlbSurfacePickerTest.kt)
- [PROJECT.md](PROJECT.md)
- [README.md](README.md)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- app/src/main/java/com/wrcommunity/editor
```

Структура сверена с коммитом `47b540b8d372`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M 47b540b8d372 HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
