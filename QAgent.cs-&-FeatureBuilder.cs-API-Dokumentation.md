Das Skript `FeatureBuilder.cs` beinhaltet folgende Klassen:

* `AddressLookupTable` --> Übersetzt Zustandsaddressen in den Index der Belohnungs- und Q-Matrix.
* `FeatureBuilder` --> Verkettete Liste aus `AIFeatures`. Der `FeatureBuilder` wird genutzt um die Belohnungsmatrix zu generieren und das `AIFeatureInterface` zu erstellen.
* `InputRange` --> Definiert wie ein `AIFeature` eine double Eingabe übersetzt.
* `AIFeature` --> Verknüpft die möglichen Aktionen mit einer Eingabequelle.
* `AIFeatureInterface` --> Wird genutzt um die KI mit Eingabedaten zu versorgen. Es beinhaltet alle `AIFeatures` der KI.
* `AIAction` --> Definiert eine Ausgabe der KI. `AIAction` wird nicht vom Benutzer instanziiert sondern indirekt durch `AIActionInterface`. 
* `AIActionInterface` --> Sammelt alle Ausgabemöglichkeiten der KI.

Außerdem gibt es die statische Klasse `FeatureBuilderTools` welche Methoden zum einfacheren Debuggen bereitstellt.

