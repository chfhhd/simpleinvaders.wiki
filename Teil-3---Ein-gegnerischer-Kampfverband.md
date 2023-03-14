Es soll ein Kampfverband gegnerischer Raumschiffe angelegt werden. Nutze hierzu zwei verschachtelte Schleifen. Die innere Schleife zeichnet die Reihen (Gegnerschiffe 1 bis x) und passt den jeweiligen horizontalen Wert des neu zu zeichnenden Sprites an, die äußere Schleife ändert entsprechend den vertikalen Wert.

Der Kampfverband soll entsprechend wie folgt aussehen:

![space-invaders](https://user-images.githubusercontent.com/19432004/225006750-d10cdd97-f80b-4f9c-9a17-d0fefe4f5e51.png)

Als Pseudocode sieht das Ganze dann in etwa so aus:

```C
Vector2 position = {0.0f, 0.0f};

for (int row = 0; row <= 4; row++) {
 for (int column = 0; column <= 9; column++) {
     // Einem Vector ein neues Alien Ship
     // mit der Position 'position' hinzufügen

     // Den x-Wert von position erhöhen
 }
 // Den x-Wert von position wieder auf die Ausgangsbasis, ganz links einstellen
 // Di y-Wert von position erhöhen
}
```

**Hinweis 1:** Im Idealfall legst Du Werte für den vertikalen und horizontalen Abstand zueinander fest, der unabhängig von der Höhe und Breite der Textur ist (die Gegnerschiffe werden i.d.R. alle die gleiche Höhe und Breite besitzen). D.h.,, auf die Werte für den Abstand sind die Werte für die Höhe und Breite der Texturen hinzuzurechnen.

**Hinweis 2:** Das Anlegen und das Darstellen der Sprites sollte in zwei Schritten geschehen. Zuerst werden die Sprites erzeugt (z.B. beim Initialisieren des Game-Screens) und in einem Vector abgespeichert. Gezeichnet werden sie dann innerhalb einer Schleife in der Draw-Methode des Game-Screens.

**Erweiterung 1:** Nicht alle Raumschiffe haben die selbe Textur. Denkbar wäre, beim Anlegen der Raumschiffe über eine Regel im Code festzulegen, welche Texturen angewandt werden. Alternativ könnte dies auch durch eine Leveldatei konfigurierbar gemacht werden. Als einfache Übung kannst Du hier aber auch gerne einfach die Texture nachträglich beliebig im Code anpassen.

**Erweiterung 2:** Ggf. haben nicht alle Raumschiffe die selben Eigenschaften. Es mag also Sinn machen, diese Eigenschaften (z.B. Schaden bei Treffer, Trefferpunkte für den Player bei Vernichtung o.ä.) in einer von Sprite abgeleiteten Klasse zu hinerlegen.

**Erweiterung 3:** Bewege die gegnerischen Raumschiffe als geschlossenen Verband. Z.B. könnte der Verband langsam weiter nach unten wandern und dabei auch die horizontale Position ändern. Die jeweils äußeren Raumschiffe sollten dabei den darstellbaren Bereich nicht verlassen.

**Eine mögliche Lösung der Aufgabenstellung**

Bevor Du Dir diese mögliche Lösung genauer ansiehst, versuche bitte, das Problem selbst zu lösen. 

1. In der Datei GameScreen.h legen wir einen C++ Vector mit der Bezeichnung alienShips zur Speicherung der gegnerischen Raumschiffe an. Zudem legen wir Werte für die Geschwindigkeit des Flottenverbands, den vertikalen Abstand zwischen den Schiffen und die Startposition des ersten Schiffs an. Die Werte, die nicht geändert werden sollen sind const. Der Wert für die Geschwindigkeit der Schiffe definieren wir nicht als const, da diese sich ggf. mit längerer Spieldauer steigern könnte. Das Attribut alienTexturewird für die Texture der Alienraumschiffe verwendet.

```C
namespace Game {
    class GameScreen : public Screen {
    private:
        std::vector<Sprite> alienShips;
        Vector2 alienShipsSpeed = {2.0f, 2.0f};
        Texture2D alienTexture;
        // horizontal and vertical margin between ships
        const float margin_x = 55.0;
        const float margin_y = 55.0;

        // Alien ship position (initialized with first ships position)
        const Vector2 startPosition = {0.0f, 0.0f};
```

2. Im Konstruktor (GameScreen.cpp) laden wir zuerst eine Textur für die Raumschiffe. In diesem Beispiel haben alle Schiffe zuerst die selbe Textur. In zwei verschachtelten for-Schleifen werden nun die Schiffe mit den gewünschten Schiffspositionen erzeugt. Die emplace_back Methode Konstruiert dabei neue Objekte vom Typ Sprite und fügt sie direkt dem Vector alienShips hinzu. 

```C
Game::GameScreen::GameScreen() {
    // Load alien ship texture
    alienTexture = LoadTexture("assets/graphics/alien.png");

    Vector2 position = startPosition;
    for (int row = 0; row <= 4; row++) {
        for (int column = 0; column <= 9; column++) {
            this->alienShips.emplace_back(alienTexture, position, true);
            position.x += margin_x;
        }
        position.x = startPosition.x;
        position.y += margin_y;
    }
}
```

3. In der Update() Methode ändern wir die Position der Schiffe. Wenn die äußerst rechten Schiffe den Bildschirmrand erreichen, sowie wenn die äußerst linken Schiffe den Bildschirmrand erreichen, drehen wir die Bewegungsrichtung um. Im Codebeispiel wird dies mit dem ersten und letzten Schiff der ersten Reihe geprüft. Der Wert 960 entspricht hier der Breite des Screens, davon abgezogen wird mit dem Wert 36 die breite der Textur. (Es empfiehlt sich, diese Werte nicht fest zu kodieren, sondern an geeigneter Stelle Variable vorzuhalten um sie einfacher anzupassen.)


```C
void Game::GameScreen::Update() {
    if ((alienShips[9].pos.x >= (960 - 36)) || (alienShips[0].pos.x < 0))
        alienShipsSpeed.x *= -1.0f;

    for (auto &sprite : this->alienShips)
        sprite.pos.x += alienShipsSpeed.x;
}
```

4. Zuletzt werden in der Draw() Methode alle Raumschiffe gezeichnet:

```C
void Game::GameScreen::Draw() {
    // Your drawing code here...
    ClearBackground(RAYWHITE);

    for (const auto &sprite : this->alienShips) {
        if (sprite.visible)
            DrawTexture(sprite.texture, (int) sprite.pos.x, (int) sprite.pos.y, RAYWHITE);
    }
}
```

5. Im Destruktor entladen wir zuletzt noch die Raumschifftextur aus dem VRAM der GPU:

```C
Game::GameScreen::~GameScreen() {
    UnloadTexture(alienTexture);
}
```