Erstelle eine Klasse (oder Struktur) namens "Sprite". 

Objekte vom Typ Sprite sollen eine Textur vom Typ Texture2D, sowie für die Position auf dem Bildschirm einen Vector2 speichern. Weitere Attribute, wie "visible", "active", o.ä., vom Typ bool können hinzugefügt werden, über die später geprüft wird, ob ein Sprite gezeichnet werden soll, aktiv ist, ist usw.

Erstelle einen Konstruktor, welchem Du eine Texture2D übergeben kannst. 

```C
explicit Sprite(Texture2D texture) : texture(texture) {}
```

Der leere Standardkonstruktor ist damit automatisch ungültig. Wenn er dennoch vorhanden sein soll, musst Du ihn wieder hinzufügen:

```C
Sprite() = default;
```

Zu beachten ist, dass die Attribute für die Position und auf für die Textur der Klasse voinitialisiert werden müssen:

```C
Vector2 pos = {0.0f, 0.0f};
Texture2D texture {};
```

Erstelle zudem einen Konstruktor, der die Attribute mit den Konstruktorparametern initialisiert:

```C
Sprite(Texture2D texture, Vector2 pos, bool visible) : texture(texture), pos(pos), visible(visible) {}
```

Objekte vom Typ Texture2D speichern übrigens die Textur nicht selbst, sondern nur eine ID der Textur, die sich ihrerseits im VRAM befindet. Wenn ein Objekt vom Typ Sprite gelöscht wird und kein anderes Sprite dieselbe Textur mehr nutzt, sollte die Textur aus dem VRAM gelöscht werden.

Deine Sprite Klasse, bzw. Struktur könnte nun z.B. wie folgt aussehen:

```C
namespace Game {
    struct Sprite {
        Vector2 pos = {0.0f, 0.0f};
        Texture2D texture {};
        bool active = true;

        Sprite() = default;

        explicit Sprite(Texture2D texture) : texture(texture) {}

        Sprite(Texture2D texture, Vector2 pos, bool visible) : texture(texture), pos(pos), active(visible) {}
    };
}
```

Erzeuge nun zum Testen noch ein Programm, welches ein paar Objekte vom Typ Sprite anlegt und diese auf dem Bildschirm mit der Raylib Funktion DrawTexture anzeigt:

Die Signatur von DrawTexture ist:

```C
void DrawTexture(Texture2D texture, int posX, int posY, Color tint); 
```