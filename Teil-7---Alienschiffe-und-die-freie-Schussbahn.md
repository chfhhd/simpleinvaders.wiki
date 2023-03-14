Im letzten Teil des Tutorials haben wir das Command Pattern genutzt um dem Player die Möglichkeit zu Geben, Schüsse abzufeuern. Diese Funktionalität sollte auch den gegnerischen Raumschiffen gegeben werden. Es macht daher Sinn, den Typ der gegnerischen Raumschiffe zu ändern, bzw. eine eigene AlienShip Klasse zu entwerfen:

```C
namespace Game {
    struct AlienShip : public Sprite {
        using Sprite::Sprite;

        std::shared_ptr<FireCommand> fireCommand = nullptr;

        bool destroyed = false;

        void fire();
    };
}
```

Verantwortlich für das Abfeuern eines gegnerischen Schusses ist in unserem Ansatz nicht das einzelne Schiff, sondern ein Objekt von AlienShipController. Nur dieses Objekt weiß, wann geschossen wird, also wie hoch die Schussfrequenz ist.

Die fire-Methode ist also wie eine Art Fernbedienung auf, die vom AlienShipController-Objekt genutzt wird:

```C
void Game::AlienShip::fire() {
    if(fireCommand)
        fireCommand->execute(this);
}
```

Der Klasse AlienShipController müssen wir nur noch die Funktionalität hinzufügen, die entscheidet, wann geschossen wird. Dies geht am besten über das Abzählen der Frames (also abhängig von der Framerate). Der Einfachheit halber erzeugen wir in der main.cpp eine globale Variable frameCounter vom Typ int und imkrementieren sie in jedem Durchlauf der Game-Loop. (Ja, die Variable könnte irgendwann überlaufen, aber anhand der Framerate kannst Du selbst ausrechnen, wie lange das dauern würde...) Damit frameCounter auch in der AlienShipController.cpp bekannt ist, muss sie mit extern referenziert werden:

```C
extern int frameCounter;
```

Nun können wir eine Methode fire in AlienShipController implementieren, die regelmäßig (z.B. alle 50 Frames) ein Alienschiff im alienShip Vector sucht, welches nicht zerstört ist und dann dessen fire Methode aufruft:

```C
void Game::AlienShipController::Fire() {
    if (frameCounter % fireFrequency == 0) {
        int randomShipID = GetRandomValue(1, (int) alienShips.size());
        while (alienShips[randomShipID - 1]->destroyed) {
            randomShipID = GetRandomValue(1, (int) alienShips.size());
        }
        alienShips[randomShipID - 1]->fire();
    }
}
```

Das würde so zwar funktionieren, allerdings ist in unserer Implementierung Friendly-Fire erlaubt. Es müsste also später in der Kollisionserkennung überprüft werden, ob es sich bei der Kollision eines Geschosses mit einem eigenen Schiff handelt, oder nicht. Wir wollen diesen Weg nicht gehen, sondern orientieren und an der Schusslogik des ursprünglichen Space-Invaders. Hier schießen nur diese Schiffe, die eine freie Schussbahn haben.

Wir implementieren demnach eine weitere Methode FreeToFire in der wir überprüfen, ob die Schussbahn frei ist. Entsprechend müssen wir oben die Bedingung für die Suche nach einem feuerbereitem Schiff abändern:

```C
while (alienShips[randomShipID - 1]->destroyed || !FreeToFire(randomShipID)) { ...
```

FreeToFire soll true zurückliefen, wenn die Schussbahn frei ist. Nachfolgend findest Du eine Implementierung, aber versuche es einmal selbst herauszufinden, wie das geht. Ein Hinweis: Du hast Dich evtl. gefragt, warum wir zerstörte Schiffe nicht einfach aus dem Vektor löschen. Stattdessen haben wir in der AlienShip Klasse ein Flag destroyed vorgesehen, welches wir dazu nutzen ein Schiffobjekt entsprechend zu markieren. Beim zeichnen müssen wir entsprechend darauf achten, nur nicht-zerstörte Schiffe zu zeichnen.  Der Grund ist, dass wir die Position des zerstörten Schiffes nutzen können um zu prüfen, ob die Schussbahn frei ist. Könnte ein Schiff feuern muss also in allen Reihen darunter geprüft werden, ob dort noch unzerstörte Schiffe vorhanden sind.

```C
bool Game::AlienShipController::FreeToFire(int check) {
    check += shipsPerRow;
    while (check <= alienShips.size()) {
        if (!alienShips[check - 1]->destroyed)
            return false;
        check += shipsPerRow;
    }
    return true;
}
```