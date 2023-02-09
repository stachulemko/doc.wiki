### deklaracja
```
d={} 
d=dict()
d1={"a":1,"b":2}
```
### sprawdzenie_wystapienia
```
if "a" in d1:

```
### wstawinanie 
```
d["a"]=1
```
### pobieranie wartosci
```
val=d["a"]

val=d.get("b",0)   # gdy klucz nie istnieje wartość domyślna 0
```
### usuwanie klucza 
```
d.del("a")
```
### iterowanie 
```
for klucz in keys(d):  #po kluczach
for val in d.values() : #po wartosciach
for key,val in d.items():     #iterowanie po parach
```
