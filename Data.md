# Data Module

## Form

Repräsentiert ein eigenes Fenster und besteht aus einer Liste an DataFields

## DataField
TODO: Eine Datensturktur entwerfen die:
- Ein Feld in der GUI repräsentieren kann
- Read only Flag
- Liste an Validatoren
- Reflection der geänderten Daten in das Original Objekt muss möglich sein
- Mapping auf ein GUI Element muss möglich sein.

Datentypen die Supported werden müssen:
- String Int Double => Textfield
- Date => Datepicker
- Object => neue Form
- List  => Datenliste
- Map<String,? extends Number> => Chart

Wie soll das designed werden? Mit Vererbung und Generics?


## Validator