# LAB 5 — Reverse Engineering Android : UnCrackable Level 2

## Description

Ce projet présente le compte rendu du **LAB 5 : Reverse Engineering de UnCrackable Level 2**.  
L’objectif du laboratoire est d’analyser une application Android pédagogique issue de l’OWASP MASTG afin de comprendre comment une logique de vérification peut être cachée dans une bibliothèque native `.so`.

L’application contient une interface simple avec un champ de saisie et un bouton `VERIFY`.  
Cependant, la vérification du secret n’est pas directement réalisée dans le code Java. Elle est déléguée à une bibliothèque native nommée `libfoo.so`, chargée via JNI.

---

## Objectifs du lab

Ce laboratoire permet de :

- analyser un APK Android avec JADX ;
- identifier l’activité principale dans `AndroidManifest.xml` ;
- comprendre le rôle de `System.loadLibrary("foo")` ;
- repérer une méthode Java déclarée `native` ;
- extraire une bibliothèque native `.so` depuis un APK ;
- analyser `libfoo.so` avec Ghidra ;
- retrouver une fonction JNI exportée ;
- identifier une comparaison de chaînes avec `strncmp` ;
- décoder une valeur hexadécimale en ASCII avec Python ;
- retrouver le secret final de l’application.

