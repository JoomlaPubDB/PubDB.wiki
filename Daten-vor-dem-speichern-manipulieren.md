# File Location
/administrator/components/comn_pubdb/tables/[table_name].php
## Bind Funktion
In der Bind Funktion kann über das übergebene Array `$array` jeder Wert, welcher gespeichert werden soll über den Key identifier (Feldname) abgerufen werden.
Entsprechend kann man die Daten über `$array[field_name]` manipulieren und eigene Felder in der DB mit formatierten Werten füllen. siehe `first_name_initial`  in der #__pubdb_person Tabelle.