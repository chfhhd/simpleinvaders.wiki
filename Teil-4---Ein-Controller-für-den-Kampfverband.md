In der objektorientierten Programmierung stellt sich häufig die Frage, welches Objekt nun genau für welche Aufgaben zuständig ist. Ein wichtiges Prinzip um diese Frage im konkreten Fall zu beantworten ist die Trennung von Zuständigkeiten (Separation of Concerns). Alle Dinge, die in einen Aufgabenbereich fallen, sollen dabei im Idealfall von genau einer Klasse implementiert werden.

Voneinander unabhängige Aspekte der Software sollen sich dadurch unabhängig implementieren lassen. Ziele sind z.B., dass die Gesamtkomplexität der Anwendung möglichst niedrig bleibt, Softwarekomponenten unabhängig von einander entwickelt und gepflegt werden können, die Arbeitsteilung durch Spezialisierungen im Projektteam optimiert werden kann und mögliche Fehler sich nicht auf andere Bereiche der Software auswirken können.

Im konkreten Fall der Implementierung des gegnerischen Kampfverbandes könnte sich z.B. die Frage stellen, wo die Verantwortung der Steuerung der gegnerischen Raumschiffe implementiert wird. Grundsätzliche könnten sich die gegnerischen Schiffe durchaus im Sinne der Eigenverantwortlichkeit selbst steuern. Dann wird allerdings die Koordinierung der einzelnen Aktionen schwieriger. In diesem Fall mag also sinnvoll erscheinen, die gegnerischen Raumschiffe als ferngesteuerte Drohnen zu betrachten, die von außen gesteuert werden. Die Eigenverantwortlichkeit der Alienschiff-Objekte würde sich dadurch auf die Verwaltung rein interner Zustände reduzieren. 

In dieser Übung soll eine Klasse AlienShipController implementiert werden, welche in der Lage ist den gesamten Kampfverband zu steuern. Objekte vom Typ AlienShipController können einen Vector besitzen um die Alienschiffe zu verwalten, oder sie erhalten eine Referenz auf einen solchen Vector über den Konstruktor. Da die ggf. auch andere Teile der Anwendung Zugriff auf den Vector mit den Alienschiffobjekten benötigt (z.B. für die Treffererkennung von Schüssen), mag die zuletzt genannte Variante am sinnvollsten erscheinen. Nachfolgendes Beispiel zeigt entsprechend den grundsätzlichen Aufbau des Konstruktors:

```C
Game::AlienShipController::AlienShipController(std::vector<std::shared_ptr<Game::Sprite>> &alienShips) : alienShips(alienShips) {
    // Kampfverband erzeugen
}
```

Innerhalb des Konstruktors erfolgt nun das Erzeugen des Kampferbands (vgl. Teil 3).

In der Klassenbeschreibung können notwendige Werte zum Konfigurieren des Kampfverbandes zentral festgehalten werden, z.B.:

```C
// number of ships in alien fleet
const int shipsPerRow = 11;
const int numberOfRows = 5;

// horizontal and vertical margin between ships
const float marginHorizontal = 17.0;
const float marginVertical = 17.0;

// alien ship position (initialized with first ships position)
const Vector2 startPosition = {0.0f, 0.0f};
```

In einer Methode MoveShips können die Schiffe nun bewegt werden. Ein einfaches Bewegungsmuster könnte wie folgt aussehen:

```C
void Game::AlienShipController::MoveShips() {
    if (alienShips[shipsPerRow - 1]->pos.x >= (float) Game::ScreenWidth - (float) alienShips[shipsPerRow - 1]->texture.width || alienShips[0]->pos.x < 0.0)
        alienShipsSpeed.x *= -1.0f;

    for (auto &alienShip : alienShips) {
        alienShip->pos.x += alienShipsSpeed.x;
    }
}
```

In der GameScreen Klasse wird abschließend ein Objekt vom Typ AlienShipController erzeugt und die MoveShips Methode regelmäßig aufgerufen.