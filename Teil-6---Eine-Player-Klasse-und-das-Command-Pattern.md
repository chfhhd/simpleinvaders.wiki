Als nächstes legen wir eine von Sprite abgeleitete Klasse für den Player an. Die Klasse kann Sprite um Attribute für die Anzahl der Leben, oder die maximale Bewegungsgeschwindigkeit erweitern. Eine Methode ProcessInput fragt die Tastatureingaben ab, damit der Player horizontal bewegt werden kann.

Der Aufbau der Klasse ist wie folgt:

```C
namespace Game {
    struct Player : public Sprite {
    public:
        using Sprite::Sprite;

        std::unique_ptr<FireCommand> fireCommand = nullptr;

        int lives = 3;
        int speed = 5;

        void ProcessInput();
    };
}
```

Ein Player Objekt wird in GameScreen initiiert und die ProcessInput Methode in jedem Update Zyklus aufgerufen. Die Implementierung der Methode ProcessInput sieht beispielsweise wie folgt aus:

```C
void Game::Player::ProcessInput() {
    if (IsKeyDown(KEY_LEFT)) {
        if(pos.x >= 0)
            pos.x -= (float) this->speed;
    }
    if (IsKeyDown(KEY_RIGHT)) {
        if(pos.x <= (float) Game::ScreenWidth - (float) texture.width)
            pos.x += (float) this->speed;
    }
}
```

Damit der Spieler nun auch schießen kann, müsste der ProcessInput Methode Zugriff die den Bullet-Vector aus GameScreen gewährt werden, d.h. eine Referenz auf diesen Vector müsste als Parameter übergeben werden, was eine zusätzliche Kopplung in unserer Softwarearchitektur schaffen würde. Zudem müsste die Player Klasse genaue Kenntnisse darüber besitzen, wie Schüsse abgefeuert werden. Wir wollen in diesem Beispiel daher nicht diesen Weg gehen und implementieren alternativ eine lose gekoppelte und flexible Alternative indem wir das Schussverhalten in eine eigene Klasse auslagern. Auf diese Weise können sogar sowohl die Gegnerschiffe, wie auch das Player Objekt das selbe Verhalten nutzen. Unser Entwurf basiert auf der Idee des Command Pattern. Ein Softwareentwurfsmuster aus dem Bereich der Verhaltensmuster. Mehr zum Command Pattern findest Du z.B. hier: [https://gameprogrammingpatterns.com/command.html](https://gameprogrammingpatterns.com/command.html)

Wir legen uns hierzu eine Klasse Command an, sowie eine konkrete Implementierung FireCommand:

```C
class Command {
public:
    virtual void Execute(Game::Sprite* sprite) = 0;
};
```

FireCommand erbt von Command und bekommt Zugriff auf den Bullet-Vector. Außerdem kann eine Flugrichtung des Projektils mit angegeben werden:

```C
class FireCommand : public Command {
public:
    explicit FireCommand(std::vector<std::shared_ptr<Game::Bullet>> &bullets, Vector2 defaultBulletDirection) : bullets(bullets),
                                                                                                                defaultBulletDirection(defaultBulletDirection) {}

    void Execute(Game::Sprite* source) override;

private:
    std::vector<std::shared_ptr<Game::Bullet>> &bullets;
    Vector2 defaultBulletDirection = {0.0, 0.0};
};
```

Die Methode Execute wird aufgerufenen, wenn das Kommando, in diesem Fall also das Projektil abgefeuert werden soll. Zuerst muss im Bullet-Vector ein inaktives Projektil gesucht werden. Dann wird die Ausgangsposition und die Bewegungsrichtung festgelegt. 

Das Bewegen der aktiven Kugeln geschieht in der GameScreen:

```C
void Game::GameScreen::Update() {
...
...
...

    for (auto &bullet : this->bullets) {
        bullet->move();
...
...
...
```

Das folgende Beispiel erhält eine mögliche Implementierung zum Abfeuern einer Bullet. 

```C
void FireCommand::execute(Game::Sprite* source) {
    for (const auto &bullet : this->bullets) {
        if (!bullet->active) {
            bullet->active = true;
            bullet->pos.x = source->pos.x + (float) source->texture.width / 2 - (float) bullet->texture.width / 2;
            bullet->direction = defaultBulletDirection;

            if (bullet->direction.y > 0)
                bullet->pos.y = source->pos.y + source->texture.height;
            else
                bullet->pos.y = source->pos.y;
            return;
        }
    }
}
```

Nun müssen wir die Player Klasse um ein FireCommand Attribut erweitern:

```C
std::unique_ptr<FireCommand> fireCommand = nullptr;
```

Zum Anlegen des Player fügen wir in GameScreen.h einen Eintrag für ein Player-Attribut hinzu:

```C
std::shared_ptr<Game::Player> player;
```

Nun erstellen wir in GameScreen.cpp eine Methode InitPlayer, die wir aus dem GameScreen Konstruktor her aufrufen:

```C
void Game::GameScreen::InitPlayer() {
    Vector2 playerStartPosition;
    playerStartPosition.x = (float) ScreenWidth / 2 - (float) playerTexture.width / 2;
    playerStartPosition.y = (float) ScreenHeight - (float) playerTexture.height;
    player = std::make_shared<Player>(playerTexture,
                                      playerStartPosition,
                                      true);

    Vector2 defaultBulletDirection = {0.0, -1.0};
    player->fireCommand = std::make_unique<FireCommand>(bullets, defaultBulletDirection);
}
```

In der InitPlayer Methode wird zuletzt ein fireCommand Objekt erstellt. Beachte, dass sich theoretisch die gegnerischen Schiffe und der Player auch ein und das selbe fireCommand Objekt teilen könnten.

Damit das Ganze funktioniert, muss nun natürlich noch ProcessInput der Player Klasse angepasst werden um fireCommand auch auszuführen:

```C
...
...
...

if(IsKeyPressed(KEY_SPACE))
    if(fireCommand)
        fireCommand->execute(this);
...
...
...
```

Hinweis: Das Command Pattern findet viele weitere Einsatzmöglichkeiten in Spielen. Für die Player-Klasse könnte z.B. die komplette Bewegungssteuerung durch Command-Objekte ersetzt werden. Dadurch wäre es z.B. möglich auf elegante Weise verschiedene Eingabegeräte (also Tastatur, Maus, Gamepad, ...)  zu nutzen, bzw. sogar zur Laufzeit zwischen diesen umzuschalten. 