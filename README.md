# WpfAvaConverter

[Magyar](#magyar) | [English](#english)

---

## Magyar

Asztali segédprogram WPF XAML kódok gyors és automatikus Avalonia UI (AXAML) formátumra történő konvertálásához. Önálló (*self-contained*) csomagként érhető el, így a futtatásához egyik rendszeren sem szükséges külön .NET futtatókörnyezet telepítése.

### Főbb funkciók

- **WPF XAML → Avalonia AXAML konvertálás:** A beillesztett vagy megnyitott WPF felületleíró kód azonnali átalakítása Avalonia kompatibilis XAML formátumra.
- **Névterek és fejlécek frissítése:** A WPF-specifikus `xmlns` definíciók automatikus cseréje az Avalonia UI szabványos névtereire.
- **Vezérlők és tulajdonságok megfeleltetése:** A gyakori WPF elemek, elrendezések, események és attribútumok átírása az Avalonia megfelelőire.
- **Stílusok és adatkötések kezelése:** A `StaticResource`, `DynamicResource` és `Binding` kifejezések igazítása az Avalonia szintaxisához.
- **Natív, keresztplatformos működés:** Ugyanaz a gyors, telepítést nem igénylő felület érhető el macOS-en és Windowson is.

### Letöltés

A legfrissebb verziók a jobb oldali **Releases** menüpontból tölthetők le:

- **macOS (Apple Silicon):** `WpfAvaConverter-Mac.zip`
- **Windows (64-bit):** `WpfAvaConverter-Win64.zip`

### Telepítés és indítás

#### macOS

1. Csomagold ki a letöltött `WpfAvaConverter-Mac.zip` fájlt, és húzd át a `WpfAvaConverter.app` alkalmazást az **Alkalmazások** (*Applications*) mappába.
2. Mivel az alkalmazás nem fizetős Apple fejlesztői tanúsítvánnyal van aláírva, a macOS az első indításkor karanténba helyezi. A feloldáshoz és indításhoz másold be az alábbi szkriptet a **Terminálba**, majd nyomj **Entert**:

```bash
#!/bin/bash
APP_PATH="/Applications/WpfAvaConverter.app"

if [ ! -d "$APP_PATH" ]; then
  APP_PATH="$HOME/Downloads/WpfAvaConverter.app"
fi

xattr -cr "$APP_PATH"
chmod +x "$APP_PATH/Contents/MacOS/WpfAvaConverter.Avalonia"
open "$APP_PATH"
```

*(A szkript automatikusan megtalálja az alkalmazást akkor is, ha az **Alkalmazások** mappába húztad, és akkor is, ha a **Letöltések** mappában hagytad, eltávolítja a letöltési zárolást, majd elindítja a programot.)*

#### Windows

1. Csomagold ki a letöltött `WpfAvaConverter-Win64.zip` fájlt egy tetszőleges mappába, és indítsd el a `WpfAvaConverter.exe` fájlt.
2. Ha a Windows SmartScreen figyelmeztető ablaka megjelenik, kattints a **További információ** (*More info*), majd a **Futtatás mindenképp** (*Run anyway*) gombra.

---

## English

A lightweight desktop utility for quickly converting WPF XAML code into Avalonia UI (AXAML) format. Distributed as a self-contained package, so no separate .NET runtime installation is required on either platform.

### Key Features

- **WPF XAML → Avalonia AXAML Conversion:** Instantly transforms pasted or loaded WPF markup into Avalonia-compatible XAML.
- **Namespace & Header Updates:** Automatically replaces WPF-specific `xmlns` declarations with standard Avalonia UI namespaces.
- **Control & Property Mapping:** Converts common WPF controls, layouts, events, and attributes to their Avalonia equivalents.
- **Styles & Data Bindings:** Adjusts `StaticResource`, `DynamicResource`, and `Binding` expressions to match Avalonia syntax.
- **Cross-Platform & Self-Contained:** Runs natively on both macOS and Windows with zero external dependencies.

### Download

Download the latest release from the **Releases** section on the right side of this page:

- **macOS (Apple Silicon):** `WpfAvaConverter-Mac.zip`
- **Windows (64-bit):** `WpfAvaConverter-Win64.zip`

### Installation & First Launch

#### macOS

1. Extract `WpfAvaConverter-Mac.zip` and drag `WpfAvaConverter.app` into your **Applications** folder.
2. Since the app is locally signed without a paid Apple Developer certificate, macOS Gatekeeper will quarantine it on first launch. Paste the following script into **Terminal** and press **Enter** to unblock and launch the app:

```bash
#!/bin/bash
APP_PATH="/Applications/WpfAvaConverter.app"

if [ ! -d "$APP_PATH" ]; then
  APP_PATH="$HOME/Downloads/WpfAvaConverter.app"
fi

xattr -cr "$APP_PATH"
chmod +x "$APP_PATH/Contents/MacOS/WpfAvaConverter.Avalonia"
open "$APP_PATH"
```

*(The script automatically locates the app in either **Applications** or **Downloads**, removes the quarantine flag, and launches it.)*

#### Windows

1. Extract `WpfAvaConverter-Win64.zip` to any folder and run `WpfAvaConverter.exe`.
2. If Windows SmartScreen displays a warning, click **More info**, then click **Run anyway**.
