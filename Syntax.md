# Syntax

Hier sind alle Richtlinien zur Einhaltung eines einheitlichen Syntax aufgeführt.

## Umbrüche

Ist nur ein Parameter in der Initialisierung enthalten so muss kein Umbruch erfolgen z.B.:

```
Text("Hello World")
```

wird aber z.B. noch ein Modifier mitgegeben sollte es wie folgt aussehen:

```
Text(
    text = "Hello World",
    modifier = Modifier.padding(8.dp)
)
```

Sollte mindestens noch ein weiterer Modifier hinzukommen wird das Schema so aussehen:

```
Text(
    text = "Hello World",
    modifier = Modifier
        .padding(8.dp)
        .clickable { /* Do something */ }
)
```

## Tab Stops

Die Tab Stops sollten standardmäßig 4 Leerzeichen betragen, ist dies nicht der Fall, sollte das bitte geändert werden.