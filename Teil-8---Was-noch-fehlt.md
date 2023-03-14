Was noch fehlt ist die Implementierung des eigentlichen Gameplays, also alles das, was in der Update Methode von GameScreen passieren soll. Dazu zählt:

* Die Eingabesteuerung des Player Objekts aufrufen.
* Das AlienShipController Objekt updaten.
* Prüfen, ob ein gegnerischer Schuss den Player getroffen hat.
* Prüfen ob ein Alienraumschiff getroffen wurde

Du wirst feststellen, dass dieses äußere Gameplay nun sehr schnell umzusetzen ist. Hier eine beispielhafte Implementierung, aber probiere es erst mal selbst. (Gerne können die letzten beiden Schritte in eigene Funktionen ausgelagert werden, um den Code überschaubarer zu halten.)

```C
void Game::GameScreen::Update() {
    // Die Eingabesteuerung des Player Objekts aufrufen.
    player->ProcessInput();

    // Das AlienShipController Objekt updaten.
    alienShipController->Update();

    // Prüfen, ob ein gegnerischer Schuss den Player getroffen hat.
    Rectangle collRectangle;
    for (auto &bullet : this->bullets) {
        bullet->move();
        if (bullet->active) {
            collRectangle = {player->pos.x, player->pos.y, (float) player->texture.width, (float) player->texture.height};
            if(CheckCollisionPointRec(bullet->pos, collRectangle)) {
                player->lives--;
            }

            // Prüfen ob ein Alienraumschiff getroffen wurde
            for (const auto &alienShip : this->alienShips) {
                if (!alienShip->destroyed) {
                    collRectangle = {alienShip->pos.x, alienShip->pos.y, (float) alienShip->texture.width,
                                     (float) alienShip->texture.height};

                    if (CheckCollisionPointRec(bullet->pos, collRectangle)) {
                        alienShip->destroyed = true;
                        bullet->active = false;
                    }
                }
            }
        }
    }
}
```