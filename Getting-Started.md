# Getting Started

This page walks you through adding SystemTrayFX to your project and creating your first system tray icon.

## Prerequisites

- JDK 25 or later
- JavaFX 25 or later
- A Windows operating system (macOS and Linux are not currently supported)

---

## Installation

### Maven
**PLACEHOLDER**

### Gradle
**PLACEHOLDER**

---

## Basic Setup

### 1. Prepare Your Tray Icon

SystemTrayFX accepts a standard JavaFX `Image` as the tray icon. It is recommended to use a `.png` file with transparency support.

```java
Image icon = new Image(getClass().getResourceAsStream("/icons/tray.png"));
```

### 2. Create the SystemTrayFX Instance

Instantiate `SystemTrayFX` in your JavaFX `start()` method after the primary stage has been initialized.

```java
@Override
public void start(Stage primaryStage) {
    // Build your scene as usual...

    Image icon = new Image(getClass().getResourceAsStream("/icons/tray.png"));

    // minimizeToTray = true: closing the window hides it to the tray instead of exiting
    SystemTrayFX tray = new SystemTrayFX(primaryStage, "My App", icon, true);

    tray.addEntry(
        new TrayMenuItem("Show Window", e -> Platform.runLater(() -> {
            primaryStage.show();
            primaryStage.toFront();
        })),
        new Separator(),
        new TrayExitMenuItem()
    );

    primaryStage.show();
}
```

### 3. Always Include a TrayExitMenuItem

When `minimizeToTray` is `true`, the window's close button hides the app rather than exiting it. A `TrayExitMenuItem` gives users a way to fully quit and ensures all resources are properly disposed.

```java
tray.addEntry(new TrayExitMenuItem("Quit"));
```

---

## Minimal Complete Example

```java
import javafx.application.Application;
import javafx.application.Platform;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.image.Image;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;
import systemtrayfx.core.*;

public class App extends Application {

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setScene(new Scene(new StackPane(new Label("Hello!")), 400, 300));
        primaryStage.setTitle("SystemTrayFX Demo");

        Image icon = new Image(getClass().getResourceAsStream("/icons/tray.png"));
        SystemTrayFX tray = new SystemTrayFX(primaryStage, "SystemTrayFX Demo", icon, true);

        tray.addEntry(
            new TrayMenuItem("Open", e -> Platform.runLater(() -> {
                primaryStage.show();
                primaryStage.toFront();
            })),
            new Separator(),
            new TrayCheckMenuItem("Enable Notifications"),
            new Separator(),
            new TrayExitMenuItem()
        );

        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```