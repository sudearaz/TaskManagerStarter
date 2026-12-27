# ACM 431 – Task Manager Starter Project

## Start here

## 20231602022 Sude

This project is organized to match the five questions in the student examination paper. Work through the questions in order. Every student implementation point is marked with a `TODO Qx` label.

### Question-by-question roadmap

| Exam question | Open this file | What you implement |
|---|---|---|
| **Q1 – 20 points** | `ui/TaskScreen.kt` | Display tasks in a `LazyColumn`, reusing the supplied `TaskItem`. |
| **Q2 – 25 points** | `ui/TaskScreen.kt` | Add-button behavior, title validation, and checkbox callbacks. |
| **Q3 – 25 points** | `data/TaskRepository.kt`, then `viewmodel/TaskViewModel.kt` | In-memory add/update operations and ViewModel functions. |
| **Q4 – 20 points** | `data/TaskRepository.kt`, then `viewmodel/TaskViewModel.kt` | Expose the repository data as `Flow` and collect it in the ViewModel. |
| **Q5 – 10 points** | `ui/TaskScreen.kt` | Loading, empty, and content states. |

### Recommended working sequence

1. Open `ui/TaskScreen.kt` and complete **TODO Q1**.
2. In the same file, complete **TODO Q2**.
3. Open `data/TaskRepository.kt` and complete **TODO Q3**.
4. Open `viewmodel/TaskViewModel.kt` and complete **TODO Q3**.
5. Complete **TODO Q4** in the repository, then in the ViewModel.
6. Return to `ui/TaskScreen.kt` and complete **TODO Q5**.
7. Build and run the app, then commit and push your changes.

The roadmap follows the examination question numbers. Some later questions depend on functions completed in earlier questions.

## Project setup

- Open this folder in Android Studio.
- Allow Gradle to sync and download the declared dependencies.
- Run the `app` configuration on an emulator or Android device.
- The project uses Kotlin, Jetpack Compose, Material 3, Coroutines, and Flow.
- The application uses an **in-memory repository**. No Room database, remote API, or network access is required.

## Files already provided

| File | Provided content |
|---|---|
| `MainActivity.kt` | Application entry point and ViewModel connection |
| `data/Task.kt` | Complete task model; do not modify |
| `ui/TaskItem.kt` | Complete task-row composable; reuse it |
| `ui/theme/Theme.kt` | Basic Material 3 theme |
| `viewmodel/TaskUiState.kt` | UI state data class |
| Gradle files | Android and Kotlin plugin configuration and required dependencies |

## GitHub examination workflow

1. The instructor will provide the GitHub template repository URL.
2. Create your own individual repository from the supplied template.
3. Clone your individual repository and open it in Android Studio.
4. Complete the TODO sections.
5. Commit and push your work before the examination ends.
6. Submit your individual repository URL through the LMS.

Do not change the package name or Gradle dependencies unless instructed. The project intentionally contains incomplete functionality; the TODO sections are part of the examination.

## Viewing the UI with Compose Preview

Open `ui/TaskScreen.kt` and select `TaskScreenPreview` in Android Studio's Preview panel. The preview uses sample tasks and does not require a running ViewModel or repository. It is intended to help you inspect the screen layout while completing the exam TODOs. The preview callbacks are intentionally empty; interactive behavior must be implemented in the actual app.
