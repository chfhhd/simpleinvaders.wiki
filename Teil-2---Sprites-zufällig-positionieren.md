Schreibe eine Funktion, bzw. Methode SetRandomPosition um Sprites auf dem Bildschirm zufällig zu positionieren.

Wenn Du möchtest, dass sich das Sprite selbst zufällig repositionieren kann, implementiere diese Funktionalität als Methode der Sprite Klasse.

Zur Ermittlung eines zufälligen Wertes kann die Raylib Funktion GetRandomValue genutzt werden. Diese gibt einen Zufallswert zwischen min und max zurück (wobei die Werte der beiden Parameter in den Ergebnissen erhalten sein können). Für max ist jeweils die maximale Breite, bzw. Höhe der Bildschirmdarstellung zu wählen, wobei es Sinn machen kann die Höhe, bzw. Breite der Textur von max abzuziehen, wenn Texturen nicht "abgeschnitten" dargestellt werden sollen.

Die Funktion GetRandomValue hat folgende Signatur:

```C
int GetRandomValue(int min, int max);
```

Lege zum Testen einige Sprites an, die zufällig auf dem Screen positioniert werden.