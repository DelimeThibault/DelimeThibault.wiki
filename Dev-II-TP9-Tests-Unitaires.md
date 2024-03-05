## Fichier Excel 
[TP9_.xlsx](https://github.com/DelimeThibault/DelimeThibault/files/13727701/TP9_.xlsx)

## Fichier du TP7
https://github.com/DelimeThibault/DelimeThibault/blob/main/TP7.py

## Fichier du TP9
https://github.com/DelimeThibault/DelimeThibault/blob/main/TP9.py

## Analyse du code coverage
<img width="742" alt="Screenshot résultat tests coverage" src="https://github.com/DelimeThibault/DelimeThibault/assets/73597301/39db4c7f-921b-47c5-87a8-58dcb9c94d96">

### Analyse textuelle 

* Tests sur les numérateurs positifs, négatifs et nuls :  
Les tests vérifient que la représentation textuelle des fractions avec des numérateurs positifs, négatifs et nuls est correcte.

* Tests sur les erreurs de division par zéro :  
Vérification que la création d'une fraction avec un dénominateur nul génère bien une exception ZeroDivisionError.

* Tests sur les erreurs de valeur :  
Vérification que la création d'une fraction avec des valeurs non entières génère une exception ValueError.

* Tests sur les nombres mélangés :  
Vérification que la représentation des nombres mélangés est correcte.

* Tests sur les opérations arithmétiques :  
Tests de l'addition, de la soustraction, de la multiplication et de la division entre fractions.
Vérification que les opérations produisent les résultats attendus.

* Tests sur les erreurs de division par zéro (opération de division) :  
Vérification que la division par zéro génère bien une exception ZeroDivisionError.

* Tests sur les opérations de puissance :  
Tests de l'opération de puissance (**) avec des exposants positifs et négatifs.
Vérification que la puissance d'une fraction est correctement calculée.

* Tests sur les erreurs de puissance (division par zéro) :  
Vérification que la puissance avec un exposant nul ou négatif génère une exception ZeroDivisionError.

* Tests d'égalité :  
Vérification que l'opérateur d'égalité (==) fonctionne correctement.

* Tests sur la conversion en nombre à virgule flottante :  
Vérification que la conversion en nombre à virgule flottante (float()) produit les résultats attendus.

* Tests sur les propriétés de la fraction :  
Tests sur la vérification si la fraction est égale à zéro, si elle est un entier, si elle est une fraction propre, si elle est une unité, et si elle est adjacente à une autre fraction.
Vérification que ces propriétés sont correctement évaluées.

* Tests sur les erreurs d'adjacence :  
Vérification que la vérification d'adjacence entre deux fractions génère une exception TypeError si l'argument n'est pas une fraction.

Ces tests offrent une couverture presque complète des fonctionnalités de la classe Fraction et permettent de s'assurer que les opérations et propriétés de la classe fonctionnent comme prévu.
Les lignes qui ne sont pas couverte sont des "Raise" si la fraction n'est pas une instance de Fraction.

## Vidéo explicative  
https://youtu.be/jZflXPSm-kY
