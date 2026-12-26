# ScaleShifter

ScaleShifter is a Xamarin.Forms Android app for guitarists. It displays guitar-fretboard notes for a selected key and scale, lets users switch tunings and capo positions, plays individual notes and strums, and includes a microphone-based guitar tuner.

## Features

- Displays fretboard notes for a selected key and scale.
- Switches among database-backed tunings and scales.
- Adjusts individual strings or all strings.
- Supports capo positions and left/right-hand fretboard orientation.
- Plays individual notes and strums with bundled MIDI assets.
- Uses microphone input, audio analysis, and FFT frequency detection for tuning.
- Persists key, scale, tuning, capo, and display preferences between launches.

## Project structure

- `MyFirstMobileApp.sln` — Visual Studio solution containing the Android and shared Xamarin projects.
- `MyFirstMobileApp/MyFirstMobileApp/` — Shared Xamarin.Forms UI, models, and application logic targeting `netstandard2.0`.
  - `App.xaml.cs` — Shared application startup.
  - `View/` — XAML pages and code-behind for the fretboard, settings, tuner, and editors.
  - `ViewModels/` — ReactiveUI/ReactiveProperty binding logic.
  - `Module/` — Core domain and infrastructure code.
  - `Module/Model/Fretboard/` — Tuning, fret positions, scale/key calculations, and the Xamarin.Forms fretboard grid.
  - `Module/Model/DataBase/` — SQLite loading and CRUD operations.
  - `Module/Model/Properties/` — `Key`, `Scale`, `Tuning`, frequencies, and intervals.
  - `Module/Model/Tuner/` — Microphone recording, FFT, and frequency conversion.
  - `Module/Model/KeyPlayer/` — MIDI playback for individual notes and strumming.
- `MyFirstMobileApp/MyFirstMobileApp.Android/` — Android host project.
  - `MainActivity.cs` — Native Android entry point.
  - `Assets/` — SQLite databases and MIDI guitar sounds.
  - `Resources/` — Fretboard images, icons, themes, and Android layouts.

## Main entry flow

1. Android launches `MainActivity`, initializes Xamarin, requests microphone permission, and loads the shared app.
2. `App` constructs the central `Model` and makes `MainPage` the root page.
3. `Model` owns the fretboard, SQLite-backed data, UI grid, and reactive update subject.
4. `MainPage` displays the grid and opens tuning, key, scale, settings, and tuner popups.
5. `MainViewModel` converts UI commands into fretboard tuning and strumming operations.
6. `FretBoard` manages note layouts, while `FredBoardGrid` renders labels, colors, capo, orientation, and touch playback.

## Recommended reading path

1. `MyFirstMobileApp/MyFirstMobileApp/App.xaml.cs` — Shared startup.
2. `MyFirstMobileApp/MyFirstMobileApp/View/MainPage.xaml` and `ViewModels/MainViewModel.cs` — Primary UI and commands.
3. `MyFirstMobileApp/MyFirstMobileApp/Module/Model/Model.cs` — Central object relationships.
4. `Module/Model/Fretboard/FretBoard.cs` and `Module/Model/Fretboard/FredBoardGrid.cs` — Core fretboard behavior and rendering.
5. `Module/Model/DataBase/DataBaseHandler.cs` and `Module/AppPreferences.cs` — Persisted data and settings.
6. `Module/Model/KeyPlayer/KeyPlayer.cs` and `Module/Model/Tuner/GuitarTuner.cs` — Audio features.
