# Task app — algoriza-client-work

Known earlier as **flutter_intership** (still the Android label) and **untitled** (still the package name).

A Flutter to-do app built during work with **Algoriza**: tasks with a date timeline, favourites, notifications, and onboarding/auth screens.

## What it does

- **Tasks** (`home_page`, `task_tile`, `task_tile_done`, `task_tile_favorite`): the task list, with done and favourite states.
- **Add task** (`add_task_bar`): the input bar for a new task.
- **Date timeline**: `date_picker_timeline` across the top of the task list.
- **Notifications** (`notification_page`, `services/notification_service`): local notifications scheduled with `flutter_local_notifications` and `flutter_native_timezone`.
- **Onboarding and auth demos**: `on_boarding_screen`, `demo_login_screen`, `demo_register_screen`.
- **Local cache**: `shared_preferences` through `CacheHelper` (theme choice is stored there).
- **Theme**: light/dark switch kept in a Cubit (`app_main_cubit`).

## Stack

| Concern | Used |
|---|---|
| Framework | Flutter / Dart |
| State | `bloc` / `flutter_bloc` + a Cubit |
| Storage | `shared_preferences`, `sqflite` |
| Notifications | `flutter_local_notifications`, `flutter_native_timezone`, `rxdart` |
| UI | `date_picker_timeline`, `smooth_page_indicator`, `flutter_staggered_animations`, `font_awesome_flutter`, `country_code_picker` |

## Run

```bash
flutter pub get
flutter run
```

## Structure

```
lib/
  componnents/   # form field, buttons, shared widgets, colors, theme
  services/      # notification service
  shared/        # cache helper
  ui/            # cubit, screens, task widgets
```

## State

- Last commit July 2022. Not maintained since.
- No tests, not published.
- The package name is still `untitled` and the login/register screens are demos; it was client work, kept here as a reference.
