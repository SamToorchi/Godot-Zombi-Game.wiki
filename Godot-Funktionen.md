##### Node selektieren, um auf seine Funktionen zugreifen:
`$node_name`

##### Kollision mit den Wänden überprüfen:
```
if is_on_wall():
      if spritedir == "left" and test_move(transform, Vector2(-1, 0)):
            print("collision on the left wall found")
```

##### Variablen für jede Szene separat festlegen bzw. die allgemeine Variablen überschreiben:
`export(int) var SPEED = 0`