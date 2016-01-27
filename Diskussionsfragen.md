# 2. Lesbarkeit

Was ist besser *ease of reading* oder *ease of writing*?

---

Ein Fehler aus dem Praktikum zu "Programmieren 1"

```c
// C:
int Ausstattung[AnzAusstattung];
Ausstattung[0]=1;
for (i=1; i <= (AnzAusstattung+1); i++)  // Grenzen falsch
	Ausstattung[i]=2;
```
---

Kann in Ada vermieden werden:

```ada
Ausstattung: array(1..AnzAusstattung) of Integer:= (1 => 1, others => 2);
```

# 3. Lesbarkeit

Noch ein Fehler aus dem Praktikum zu "Programmieren 1"

```c
for (i=1;1<anz;i++); // ; unnecessary and will not execute the block
					 // in the loop
{
 // ...
}
```
---

in Ada kann das nicht passieren:

```ada
for i in 1..10 loop;
    Put(".");
end loop;

-- => compilation error
```

(4, 5, 6. nicht)

# 7. Stack vs. Heap

In Java (JGL und JDK), C++ (STL) und in Ada (AGL) gibt es
Arrays, die je nach Bedarf wachsen und schrumpfen (sogenann-
te Behälter-Klassen, oft als "Vector" bezeichnet).
Was sind die Vorteile bzw. Nachteile (gibt’s die überhaupt?)
von derartigen dynamischen Arrays?

---

Nachteil bei der Java Variante:

Sehr praktisch und bequem und meistens auch sehr schnell, aber in seltenen Faellen, dauert es sehr viel laenger (beim umkopieren). Generell kein genau definiertes Zeitverhalten. Für Webserver etc. kein Problem. Für technische Systeme nicht ok.

## 7.a

Studentenfrage: Wie werden die `unbounded_length` Strings implementiert?

Antwort:

 - Heap

 - Bei Erweiterung neues (längeres) Objekt auf Heap

# 8. Programmierstil

Wer hat recht?

 a) Aus dem Style Guide "Programming in C++, Rules and Recommendations,
Ellemtel Telecommunications", im Internet:
	Rule 48 A switch statement must always contain a default branch which
handles unexpected cases.
 b) Aus: "Ada Quality and Style: Guidelines for Professional Programmers",
	Software Productivity Consortium, im Internet

	 - Never use an others choice in a case statement. 

Hilfestellung:
	Wann wird der Fehler "ein Fall vergessen" in Case/Switch-Anweisungen entdeckt?

a) hat Recht

b) hat auch Recht

Ada erzwingt das.

|Sprache | default Zweig bzw. others Alternative | Zeitpunkt der Fehlererkennung|
|--------|---------------------------------------|------------------------------|
|C/C++   | ohne		                             | ueberhaupt nicht             |
|C/C++   | mit                                   | zur Laufzeit                 |
|Ada     | mit                                   | zur Laufzeit                 |
|Ada     | ohne                                  | zur Compilezeit (sehr gut)   |

Aus: "Wildfire C++ Programming Style", im Internet:
 - switch statements that use members of an enum should not have a default case.
 - switch statements keyed on non-enum values should have a default label ...

(9. weg)

# 10. OO 

Was ist der Unterschied zwischen einem ADT und einer Klasse? (Wiederholung zu Prg2)

---

Aufrufsyntax unterscheidet sich:

```ada
Object.Method(Parameter); 	-- Klasse
Method(Object, Parameter);	-- ADT
```

(11, 12, 13 weg)

# 14. Stack vs. Heap

Welches sind "die besten" Strings?
Wie speichert man Strings? Keller oder Halde?

---

Der beste String hängt vom Anwendungsfall ab. Für technische Anwendungen kein Heap, daher keine unbounded strings.

	- fixed strings -> Stack
	- bounded strings -> Stack
	- unbounded strings -> Heap

# 15. Sicherheit

Was kann passieren? (Strings in C)

```c
#include<stdio.h>

int main()
{
    char *str = "string"; // Literal
    str[0] = 's';         // Zugriff undefined

    char str2[] = "...";  // das waere ok
                          // String ist im Objekt str abgespeichert
    str2[0] = 's';        // erlaubt

    return 0;
}
```

# 16. Sicherheit

Was kann passieren?

```c++
std::string getId() { return "blabla"; }

// ...

const char * tmp = getId().c_str(); // hier das das Ergebnis von getId()
									// vernichtet werden.
									// Geht schief!
```

(17 weg)

# 18. Sicherheit

Warum wird die Angabe von aliased gefordert?

---

 - Nötig um mit Zeigern auf Kellerobjekte/objects on the stack zeigen zu können. 
 - Erhöht Lesbarkeit („Achtung, Zeiger“).
 - Erleichtert Compileroptimierung, er könnte die variable sonst weg-optimieren.

Siehe [Ada Programming - aliased](https://en.wikibooks.org/wiki/Ada_Programming/Keywords/aliased)

# 19. Sicherheit

Was soll ein Herzschrittmacher tun, wenn new die Ausnahme `bad_alloc` (in C++) oder `storage_error` (in Ada) anstößt oder `malloc` (in C) den Wert 0 zurückliefert (Speicherplatz konnte nicht zugeteilt werden)?

---

 - Neustart?
 - War Verwendung der dyn. Speicherverwaltung überhaupt erlaubt?
 - Gibt es einen Not-Modus?

Generell keinen Heap in sicherheitskritischen Systemen (SKS).

# 20. Sprachvergleich

Was heißt in C

 - const T *p -> p ist Zeiger auf konstantes T
 - T const *p -> p ist Zeiger auf konstantes T
 - T *const p -> p ist konstanter Zeiger auf T

# 21. Sicherheit

Was tut die folgende C++-Funktion?

```c
// u64 geeignet als unsigned int mit 64 Bits definiert
// u32 entsprechend
// Swap_32 tauscht die Bytes eines 32-Bit-Wortes
inline u64 Swap_64(u64 x) {
	u64 tmp;
	
	// left half of tmp		// right half of x
	(*(u32*)&tmp) 			= Swap_32(*(((u32*)&x)+1));

	// right half of tmp	// left half of x
	(*(((u32*)&tmp)+1)) 	= Swap_32(*(u32*)&x);
	
	return tmp;
}
```

Das funktioniert so und läuft auch!

Beim Umzug auf eine andere Architektur/Betriebssystem/Compiler hat das Programm nicht mehr funktioniert.

Der generierte Assembler Code war die leere Menge. Das ist aber auch so definiert:

> If a program attempts to access the stored value of an object through an
lvalue of other than one of the following types the behavior is undefined 48) :
...
– a char or unsigned char type.

Siehe C++ ISO Standard von 98.

> Neu im aktuellen C

> Schlüsselwort restricted entspricht not aliased in der Verantwortung des Programmierers

# 22. Sprachvergleich

Was passiert in Java mit den Ausdrücken `BigDecimal(0.8)` bzw. `BigDecimal("0.8")`

---

0.8 ist per default Double und führt daher zu Ungenauigkeiten.
"0.8" funktioniert

```java
BigDecimal big = new BigDecimal("0.8");
BigDecimal badBig = new BigDecimal(0.8);
BigDecimal sum = new BigDecimal(0);
BigDecimal badSum = new BigDecimal(0);
for (int i = 0; i < 100000; i++) {
    sum = sum.add(big);
    badSum = badSum.add(badBig);
}
System.out.println(sum);
// 80000.0
System.out.println(badSum);
// 80000.00000000000444...
```

(23. nein)

# 24. Nebenläufigkeit

Kurze Wiederholung: volatile, atomic?

---

 - Volatile: gefährliche Variable (z.B. weil sie sich von außerhalb des Programms ändern kann), immer prüfen und da nicht optimieren
 - Atomic: lock-free thread-safe Variable

Volatile Beispiel:

```c
while (true) {
	// lies Eingaberegister
	if (Daten_angekommen) break;
}
```
Hier soll der Compiler nicht optimieren (Schleife entfernen). Er muss jedesmal prüfen, denn es könnte immer ein Zugriff von außen kommen.

Atomic bedeutet, dass Lese- oder Schreiboperationen auf dieses Objekt unteilbar ablaufen.

ACHTUNG (vorsichtig Falle): i++ wird übersetzt zu

 - i lesen
 - i = i + 1
 - i schreiben

(25. und 26. nicht)

# 27.

Anekdote: Kommentar hatte Funktionalität

(28., 29. und 30. weg) 

# 31. Ada

Was sind die Unterschiede zwischen Funktionen, Prozeduren
und Operatoren?

---

 - Operatoren sind Funktionen mit Infix Schreibweise.
 - Funktionen besitzen einen Rückgabewert.
 - Prozeduren haben keinen Rückgabewert.

 - Infix = Operator zwischen den Operanden `x + y`
 - Prefix = Operator vor den Operanden (Polish Notation) `+ X Y`
 - Postfix = Operator nach den Operanden `x y +`

# 32. Performanz

Warum bzw. wann werden Unterprogrammparameter trotz des
in- bzw. out- Gedankenmodells per Referenz übergeben?

---

Spart die Kopie -> Performanzgründe

Alternative: copy in copy out: aber Performanz Probleme

# 33. Ada

Warum werden Schlüsselwörter in mehrfacher Bedeutung verwendet? (z.B. private in Ada, static in C/C++)?

---

Weniger Einschränkungen (mehr Raum) bei der Vergabe von zulässigen Identifiern (weniger reserved words).

Alternative:
 - Schlüsselwörter markieren `'IF' 'THEN' 'ELSE' 'BEGIN'`
 - Es geht einfach `IF IF===THEN THEN ELSE=BEGIN` (geht z.B. in Fortran, aber anderer Vergleichsoperator)

(34. nicht)

# 35. Sprachvergleich

Es seien Operatoren für Vektoren (v1, v2, ...) und Matrizen (M1, M2, ...) definiert. Was sind die Unterschiede bei der Auswertung von komplizierten Ausdrücken in Ada und in C++?

z.B. `( (M1+M2)*((v1+v2) - (v3*v4)*v5) )T * M3`

---

TO DO

# 36. Sprachvergleich

Was passiert in Java 1.5/5.0 bei folgendem Code?

```java
Integer i1 = 127;
Integer i2 = 127;
System.out.println(i1 == i2); // (1)
i1 = 128;
i2 = 128;
System.out.println(i1 == i2); // (2)
```

---

In diesem Beispiel ist (1) `true` und (2) `false`. `127` wird wiederverwertet.

Man muesste `.equals()` verwenden.

# 37. Sprachvergleich

Diskussion des Template-Konzepts in Java (ab Version 1.5/5.0)

---

Umwandlung nach Object und zurueck (Casting)

 - Type Erasure (vergißt welche Klasse es ist), hat aber gewisse Nachteile (langsamer und keine Reflection)
 - funktioniert nicht für int, float ... *aber* es wird autoboxing/unboxing nach/von Integer, Float, ... gemacht

siehe [Stackoverflow](http://stackoverflow.com/questions/31693/what-are-the-differences-between-generics-in-c-sharp-and-java-and-templates-i)

(38. 39. 40. nicht)

## 41. Polymorphie

In Ada sind die Kurzschlussoperationen "or else" und
"and then" formal keine Operatoren, und man kann sie des-
halb auch nicht überladen. Warum?

---

Das Problem hierbei ist, dass sich die Semantik beim überschreiben ändern könnte und es damit ggf. zum Verlust der Kurzschlusseigenschaft kommt.

In C++ ist das z.B. möglich und wir dann **immer** ausgewertet. 

> Hilfestellung: Safari Books Online, More Effective C++: 35 New Ways to
Improve Your Programs and Designs, by: Scott Meyers, Item 7

(42. nicht)

## 45. Sprachvergleich

Welche der folgenden Definitionen sind in C/C++ korrekt (gegebenenfalls ge-
eignet miteinander kombiniert) und was bedeuten sie?

```c
typedef struct {double real,imag;} komplex; // (a)
typedef struct komplex {double real,imag;} komplex; // (b)
typedef struct komplex {double real,imag;} ; // (c)
typedef struct komplex komplex; // (d)
struct komplex {double real,imag;} ; // (e)
struct komplex {double real,imag;} komplex; // (f)
struct {double real,imag;} komplex; // (g)

struct komplex; // (h)
komplex u,v,w; // (i)
struct komplex u,v,w; // (j)
struct komplex {double real,imag;} u,v,w; // (k)
struct {double real,imag;} u,v,w; // (l)
komplex komplex; // (m)
typedef struct komplex*
pointer_to_komplex;
```

---

Das geht alles, aber schön ist es so nicht.