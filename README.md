# WpfAvaloniaConverter
Local signing script for Mac: xattr -cr ~/Downloads/WpfAvaConverter.app


# WPF ↔ Avalonia Konverter / Converter

[🇭🇺 Magyar](#magyar) | [🇬🇧 English](#english)

---

<a name="magyar"></a>
## 🇭🇺 Magyar

Egy C# (.NET) alapú, grafikus felülettel rendelkező, kétirányú fordítóprogram **WPF (Visual Studio / Windows)** és **Avalonia UI (macOS / cross-platform)** projektek között. Elsősorban iskolai szoftverfejlesztési feladatokhoz készült, hogy a macOS-en Avaloniában megírt projektek később könnyen átfordíthatók legyenek Visual Studiós WPF verzióra, és fordítva.

### Főbb funkciók
* **Kétirányú konverzió:** `WPF → Avalonia` és `Avalonia → WPF` irányok támogatása.
* **XAML / AXAML feldolgozás:** XML-fa alapú (`System.Xml.Linq`) névtér-, kiterjesztés- és attribútumcsere (pl. `Visibility` ↔ `IsVisible`, `ToolTip` ↔ `ToolTip.Tip`, `Grid` definíciók kibontása).
* **Code-behind (`.cs`) átalakítás:** A `using` névterek és a gyakori API-eltérések (`Visibility.Hidden`, `MessageBox.Show`, `Dispatcher`, egér/pointer események) automatikus kezelése vagy megjelölése.
* **Automatikus figyelmeztető megjegyzések:** A nem 1:1-ben fordítható vagy Avaloniában korlátozottan befolyásolható elemeknél (pl. `Visibility="Hidden"`, `ResizeMode`, `WindowStyle`, `Triggers`) a program közvetlenül a generált fájlokba szúr be `[WPFAVA-FIGYELEM]` kommenteket.
* **Projektváz generálás:** Automatikusan létrehozza a célplatform `.csproj` fájlját (megtartva a nem-UI NuGet csomagokat), valamint az indítási fájlokat (`App.axaml` + `Program.cs` vagy `App.xaml`).
* **Grafikus felület (Avalonia):** Egyszerű mappaválasztás, élő naplózás és szűrés csak a figyelmeztetésekre/hibákra.

### Projektfelépítés
* `WpfAvaConverter.Core` — Platformfüggetlen .NET osztálykönyvtár, amely a teljes fordítómotort tartalmazza (`XamlConverter`, `CodeBehindConverter`, `ProjectScaffoldConverter`, `ConversionOrchestrator`).
* `WpfAvaConverter.Avalonia` — A macOS-en (és más rendszereken) futtatható grafikus asztali alkalmazás.

### Követelmények és futtatás
* [.NET 8 SDK](https://dotnet.microsoft.com/download) (vagy újabb)

```bash
# Projekt fordítása
dotnet build

# Grafikus alkalmazás indítása
dotnet run --project WpfAvaConverter.Avalonia
```

### Korlátok
A fordító az iskolai projektekben leggyakrabban használt alapkontrollokra és elrendezésekre (`Grid`, `StackPanel`, `Button`, `TextBox`, `TextBlock`, `ListBox`, `ComboBox`, alap események és adatkötések) van optimalizálva. Összetettebb WPF-specifikus elemek (pl. egyedi `ControlTemplate`, animációk, `Triggers`, `DependencyProperty`) kézi utómunkát igényelhetnek — ezeket a generált `[WPFAVA-FIGYELEM]` megjegyzésekre keresve gyorsan megtalálhatod.

---

<a name="english"></a>
## 🇬🇧 English

A C# (.NET) desktop application for bidirectional conversion between **WPF (Visual Studio / Windows)** and **Avalonia UI (macOS / cross-platform)** projects. Primarily designed for school and learning projects, allowing macOS developers to work in Avalonia and convert their projects back to Visual Studio-compatible WPF solutions (and vice versa).

### Key Features
* **Bidirectional Conversion:** Supports both `WPF → Avalonia` and `Avalonia → WPF`.
* **XAML / AXAML Processing:** XML-tree based (`System.Xml.Linq`) namespace, file extension, and attribute conversion (e.g., `Visibility` ↔ `IsVisible`, `ToolTip` ↔ `ToolTip.Tip`, expanding Avalonia `Grid` shorthand definitions).
* **Code-Behind (`.cs`) Mapping:** Converts `using` directives and flags or maps common API differences (`Visibility.Hidden`, `MessageBox.Show`, `Dispatcher`, mouse/pointer events).
* **Inline Warning Comments:** For features that cannot be mapped 1:1 or behave differently in Avalonia (e.g., `Visibility="Hidden"`, `ResizeMode`, `WindowStyle`, `Triggers`), the converter inserts `[WPFAVA-FIGYELEM]` comments directly into the generated `.axaml` and `.cs` files.
* **Project Scaffolding:** Automatically generates the target `.csproj` file (preserving non-UI NuGet packages) along with platform startup files (`App.axaml` + `Program.cs` or `App.xaml`).
* **Desktop GUI (Avalonia):** Folder pickers, live conversion log, and a filter toggle for warnings and errors.

### Solution Structure
* `WpfAvaConverter.Core` — UI-agnostic .NET class library containing the conversion engine (`XamlConverter`, `CodeBehindConverter`, `ProjectScaffoldConverter`, `ConversionOrchestrator`).
* `WpfAvaConverter.Avalonia` — Cross-platform Avalonia desktop frontend.

### Prerequisites & Running
* [.NET 8 SDK](https://dotnet.microsoft.com/download) (or newer)

```bash
# Build the solution
dotnet build

# Run the Avalonia GUI
dotnet run --project WpfAvaConverter.Avalonia
```

### Scope & Limitations
This tool targets the core controls and layouts commonly used in school assignments (`Grid`, `StackPanel`, `Button`, `TextBox`, `TextBlock`, `ListBox`, `ComboBox`, basic events, and data bindings). Advanced WPF features (such as custom `ControlTemplate`s, animations, `Triggers`, or `DependencyProperty` definitions) may require manual adjustments—search for `[WPFAVA-FIGYELEM]` in the output project to locate them quickly.
