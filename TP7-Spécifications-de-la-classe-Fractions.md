## La vidéo explicative du TP 7
* https://youtu.be/K1GhhMhustU

***

## Le code du TP7 :
```py
"""Création de fraction avec opérations sur celle-ci"""
import math

def pgcd_fraction(num, den):
    """Fonction qui trouve le plus grand commun diviseur"""
    pgcd = math.gcd(num, den)
    num = num // pgcd
    den = den // pgcd
    return num, den

class Fraction:
    """Classe représentant une fraction et les opérations sur celle-ci

    Auteur : Thibault Delime
    Date : Décembre 2023
    Cette classe permet la manipulation des fractions à travers différentes opérations.
    """

    def __init__(self, num=0, den=1):
        """Initialise une fraction en fonction d'un numérateur et d'un dénominateur.
        PRÉ :
            num = numérateur de la fraction
            den = dénominateur de la fraction
        POST : retourne une fraction avec le num et le den passés en paramètres
        RAISES : ZeroDivisionError = le den doit être différent de 0.
        """
        if den == 0:
            raise ZeroDivisionError("Le dénominateur doit être différent de 0")
        num, den = pgcd_fraction(num, den)
        if den < 0 and num < 0:
            self.__num = abs(num)
            self.__den = abs(den)
        elif den < 0:
            self.__num = -num
            self.__den = abs(den)
        else:
            self.__num = num
            self.__den = den

    @property
    def numerateur(self):
        """Retourne le numérateur"""
        return self.__num

    @property
    def denominateur(self):
        """Retourne le dénominateur"""
        return self.__den

    # ------------------ Représentations textuelles ------------------

    def __str__(self):
        """Renvoie une représentation textuelle de la forme réduite de la fraction

        PRÉ : /
        POST : Si le dénominateur vaut 1, on retourne le numérateur. Sinon, num/den (en string)
        """
        if self.denominateur == 1:
            fraction = str(self.numerateur)
        else:
            fraction = str(self.numerateur) + "/" + str(self.denominateur)
        return fraction

    def as_mixed_number(self):
        """Renvoie une représentation textuelle de la forme réduite de la fraction en tant que nombre mixte

        Un nombre mixte est la somme d'un entier et d'une fraction propre

        PRÉ : /
        POST : Renvoie le résultat de la fraction en entier + le reste de la division.
        """
        if self.numerateur > self.denominateur:
            entier = int(self.numerateur // self.denominateur)
            reste = (self.numerateur - (entier * self.denominateur))
            if reste == 0:
                return str(entier)
            reste = str(reste) + "/" + str(self.denominateur)
            return str(entier) + " " + reste
        if self.numerateur < 0 and abs(self.denominateur) > self.denominateur:
            entier = int(abs(self.numerateur) // self.denominateur)
            reste = abs(self.denominateur) - (entier * self.denominateur)
            if reste == 0:
                return str(-entier)
            reste = str(reste) + "/" + str(self.denominateur)
            return str(-entier) + " " + reste
        if self.numerateur == self.denominateur:
            return 1
        if self.numerateur < 0 and abs(self.numerateur) == self.denominateur:
            return -1
        return str(self.numerateur) + "/" + str(self.denominateur)

    # ------------------ Surcharge des opérateurs ------------------

    def __add__(self, other):
        """Surcharge de l'opérateur + pour les fractions

        PRÉ : other est un objet qui contient une fraction que l'on va additionner à la fraction déjà initialisée
        POST : renvoie un objet de l'addition des 2 fractions
        RAISES : TypeError si other n'est pas un objet de la Fraction
        """
        if isinstance(other, Fraction):
            num = (self.numerateur * other.denominateur) + (self.denominateur * other.numerateur)
            den = self.denominateur * other.denominateur
            return Fraction(num, den)
        raise TypeError

    def __sub__(self, other):
        """Surcharge de l'opérateur - pour les fractions

        PRÉ : other est un objet qui contient une fraction que l'on va soustraire à la fraction déjà initialisée
        POST : renvoie un objet de la soustraction des 2 fractions
        RAISES : TypeError si other n'est pas un objet de Fraction
        """
        if isinstance(other, Fraction):
            num = (self.numerateur * other.denominateur) - (self.denominateur * other.numerateur)
            den = self.denominateur * other.denominateur
            return Fraction(num, den)
        raise TypeError

    def __mul__(self, other):
        """Surcharge de l'opérateur * pour les fractions

        PRÉ : other est un objet qui contient une fraction que l'on va multiplier à la fraction déjà initialisée
        POST : renvoie un objet de la multiplication des 2 fractions
        RAISES : TypeError si other n'est pas un objet de Fraction
        """
        if isinstance(other, Fraction):
            num = self.numerateur * other.numerateur
            den = self.denominateur * other.denominateur
            return Fraction(num, den)
        raise TypeError

    def __truediv__(self, other):
        """Surcharge de l'opérateur / pour les fractions

        PRÉ : other est un objet qui contient une fraction que l'on va diviser à la fraction déjà initialisée
        POST : renvoie un objet de la division des 2 fractions
        RAISES : ZeroDivisionError, si le num ou den vaut 0
                 et TypeError si other n'est pas un objet de Fraction
        """
        if self.numerateur == 0:
            raise ZeroDivisionError
        if self.numerateur != 0 and isinstance(other, Fraction):
            num = self.numerateur * other.denominateur
            den = self.denominateur * other.numerateur
            return Fraction(num, den)
        raise TypeError

    def __pow__(self, other):
        """Surcharge de l'opérateur ** pour les fractions
        PRÉ : other est un objet qui contient une fraction que l'on va élever à une puissance à la fraction déjà initialisée
        POST : renvoie un objet de la puissance des 2 fractions
        RAISES : ZeroDivisionError si le numérateur est égal à 0
                 et TypeError si other n'est pas un objet de Fraction
        """
        if self.numerateur == 0:
            raise ZeroDivisionError
        if self.numerateur != 0 and isinstance(other, Fraction):
            num = math.ceil(self.numerateur ** (other.numerateur / other.denominateur))
            den = math.ceil(self.denominateur ** (other.numerateur / other.denominateur))
            return Fraction(num, den)
        raise TypeError

    def __eq__(self, other):
        """Surcharge de l'opérateur == pour les fractions

        PRÉ : other est un objet qui contient une fraction que l'on va comparer à la fraction déjà initialisée
        POST : True si la fraction est la même, False sinon.
        RAISES : TypeError si other n'est pas un objet de Fraction
        """
        if isinstance(other, Fraction):
            return bool(self.numerateur == other.numerateur and self.denominateur == other.denominateur)
        raise TypeError

    def __float__(self):
        """Retourne la valeur décimale de la fraction

        PRÉ : /
        POST : renvoie le résultat en décimal de la fraction
        """
        return self.numerateur / self.denominateur

    # ------------------ Vérifications de propriétés ------------------

    def is_zero(self):
        """Vérifie si la valeur d'une fraction est 0

        PRÉ : /
        POST : Renvoie True si la fraction est nulle. False sinon.
        """
        return bool(self.numerateur == 0)

    def is_integer(self):
        """Vérifie si une fraction est un entier (ex : 8/4, 3, 2/2, ...)

        PRÉ : /
        POST : Renvoie True si le résultat de la fraction est un nombre entier. False sinon.
        """
        return bool(self.numerateur % self.denominateur == 0)

    def is_proper(self):
        """Vérifie si la valeur absolue de la fraction est < 1

        PRÉ : /
        POST : Renvoie True si le résultat absolu de la fraction est < 1
        """
        return bool(abs(self.numerateur / self.denominateur) < 1)

    def is_unit(self):
        """Vérifie si le numérateur d'une fraction est 1 dans sa forme réduite

        PRÉ : /
        POST : Renvoie True si le numérateur simplifié vaut 1
        """
        return bool(self.numerateur == 1)

    def is_adjacent_to(self, other):
        """Vérifie si deux fractions diffèrent d'une fraction unitaire

        Deux fractions sont adjacentes si la valeur absolue de leur différence est une fraction unitaire

        PRÉ : other est un objet qui contient une fraction
        POST : Renvoie True si c'est adjacent
        RAISES : TypeError si other n'est pas un objet de Fraction
        """
        if isinstance(other, Fraction):
            return bool(abs(self.numerateur * other.denominateur - self.denominateur * other.numerateur) == 1)
        raise TypeError

if __name__ == "__main__":
    # Test d'opérations sur les fractions
    fraction1 = Fraction(3, 4)
    fraction2 = Fraction(1, 2)
    addition = fraction1 + fraction2
    soustraction = fraction1 - fraction2
    multiplication = fraction1 * fraction2
    division = fraction1 / fraction2
    puissance = fraction1 ** Fraction(2, 1)

    # Affichage des résultats
    print(f"Fraction 1 : {fraction1}")
    print(f"Fraction 2 : {fraction2}")
    print(f"Addition : {addition}")
    print(f"Soustraction : {soustraction}")
    print(f"Multiplication : {multiplication}")
    print(f"Division : {division}")
    print(f"Puissance : {puissance}")
```