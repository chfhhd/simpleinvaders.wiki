In diesem Teil des Tutorials erstellen wir eine Klasse Bullet für die Geschosse des Players und der Alienschiffe. Die Bullet-Klasse kann von der Sprite-Klasse abgeleitet werden. Objekte dieses Typs haben eine Geschwindigkeit und eine Bewegungsrichtung. Eine Methode move soll das Projektil bewegen können.

Zudem soll eine Methode IsOutOfScreen implementiert werden, um festzustellen, ob ein Projektil den Bildschirm verlassen hat. Ist dies der Fall, soll ein weiteres Attribut active auf false gesetzt werden. Nicht aktive Geschosse sollen nicht mehr bewegt werden. Hintergrund ist, dass beim Feuern des Players oder der Alienschiffe nicht ständig neue Bullet-Objekte erzeugt werden sollen. Stattdessen werden eine Reihe von Bullet-Objekten vorab in einem Vektor angelegt. Fällt ein Schuss, muss nach dem nächsten inaktiven Bullet-Objekt gesucht werden.

Die Beschreibung der Bullet-Klasse könnte demnach wie folgt aussehen:

```C
namespace Game {
    struct Bullet : public Sprite {
        using Sprite::Sprite;

        float speed = 10.0;
        Vector2 direction = {0.0, -1.0};

        bool IsOutOfScreen();

        void move();
    };
}
```

In der GameScreen Klasse wird ein Vector mit vordefinierten Bullets (z.B. 100 Stück) erstellt. Der Bullet-Vector wird als Attribut in der GameScreen.h hinzugefügt:

```C
const int numberOfBullets = 100;
std::vector<std::shared_ptr<Game::Bullet>> bullets;
Eine Methode InitBullets, welche im Konstruktor von GameScreen aufgerufen wird, könnte z.B. wie folgt die Bullet-Objekte anlegen:

void Game::GameScreen::InitBullets() {
    Vector2 position{-100.0, -100.0};

    for (int n = 0; n < numberOfBullets; n++) {
        bullets.push_back(std::make_shared<Game::Bullet>(bulletTexture,
                                                         position,
                                                         false));
    }
}
```

Implementiere nun noch die Move- und IsOutOfScreen-Methoden von Bullet. Nachfolgend findest Du mögliche Lösungen. Versuche es aber erst einmal selbst!

Im nächsten Teil lassen wir die Bullets fliegen...

```C
bool Game::Bullet::IsOutOfScreen() {
    if (this->pos.y<0 || this->pos.y>(float) Game::ScreenHeight || this->pos.x<0 || this->pos.y>(float)
    ScreenWidth)
    return true;

    return false;
}

void Game::Bullet::move() {
    if (IsOutOfScreen()) {
        active = false;
    }

    if (direction.y > 0)
        pos.y = (pos.y + direction.y + speed);
    else
        pos.y = (pos.y - direction.y - speed);
}
```