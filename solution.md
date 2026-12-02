---
title: "4.1 Python - Caesar's code - Solution"
description: "Découvre le chiffrement par décalage (chiffre de César) et code ton propre algorithme de déchiffrement en Python."
show_toc: true
parent: "4.1 Python - Caesar's code"
---

Voici une solution possible du challenge. Ce n'est pas la seule : si ta fonction affiche le même message déchiffré, elle est tout aussi valable !

## Challenge

> Dans ce challenge tu vas devoir déchiffrer un message. Dans la phrase à modifier ci-dessous, les lettres normales ont été remplacées par la 7ème lettre suivante (h remplace a, i remplace b etc).
>
> Initialise un notebook sur Google Colab appelé : Avé [Prenom Nom]. Dans le notebook, crée une fonction qui prend en paramètre un message sous forme de liste ou de chaine de caractère, et affiche le message correctement (décrypté). Voici le message à décrypter : `mlspjpahapvuz, jlzhy zlyhpa mply kl avp, zp zlbsltlua ps jvuuhpzzhpa wfaovu`.

```python
def dechiffrer(message, cle=7):
    minuscules = "abcdefghijklmnopqrstuvwxyz"
    majuscules = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    message_dechiffre = ""
    for caractere in message:
        if caractere in minuscules:
            position = minuscules.index(caractere)
            # on recule de `cle` lettres ; le modulo 26 fait repartir de la fin de l'alphabet
            message_dechiffre += minuscules[(position - cle) % 26]
        elif caractere in majuscules:
            position = majuscules.index(caractere)
            message_dechiffre += majuscules[(position - cle) % 26]
        else:
            # espaces, virgules… restent inchangés
            message_dechiffre += caractere
    print(message_dechiffre)


message = "mlspjpahapvuz, jlzhy zlyhpa mply kl avp, zp zlbsltlua ps jvuuhpzzhpa wfaovu"
dechiffrer(message)          # avec une chaîne de caractères
dechiffrer(list(message))    # avec une liste de caractères
dechiffrer("Khoor", 3)       # avec une autre clé : décalage de 3
```

Ce programme affiche :

```
felicitations, cesar serait fier de toi, si seulement il connaissait python
felicitations, cesar serait fier de toi, si seulement il connaissait python
Hello
```

Pour déchiffrer, on fait le décalage inverse : chaque lettre recule de 7 places dans l'alphabet (h redevient a, i redevient b…).

- `minuscules.index(caractere)` donne la position de la lettre dans l'alphabet (0 pour a, 25 pour z).
- Le modulo 26 (`% 26`) gère le retour au début : pour b (position 1), `(1 - 7) % 26` vaut 20, c'est-à-dire u. C'est la « permutation circulaire » de l'alphabet décrite dans la ressource.
- Les majuscules sont décalées de la même façon, avec l'alphabet en majuscules : un message comme « Dlzo iyv ab jvklz lu wfaovu thpualuhua » garde ses majuscules une fois déchiffré (« Wesh bro tu codes en python maintenant »).
- Les autres caractères (espaces, virgules, lettres accentuées) sont recopiés tels quels.
- La clé du décalage est un paramètre, `cle`, qui vaut 7 par défaut : la même fonction déchiffre n'importe quel message codé avec le chiffre de César, à condition de connaître la clé.
- La boucle `for caractere in message` parcourt aussi bien une chaîne de caractères qu'une liste de caractères : la fonction accepte donc les deux formes demandées.

Remarque : on peut aussi calculer la position d'une lettre avec les fonctions `ord()` (code Unicode d'un caractère) et `chr()` (caractère correspondant à un code), par exemple `chr((ord(caractere) - ord("a") - cle) % 26 + ord("a"))`.
