Exercice : [ASCII Art](https://www.codingame.com/training/easy/ascii-art)

```java
import java.util.*;
import java.io.*;
import java.math.*;

/**
 * Auto-generated code below aims at helping you parse
 * the standard input according to the problem statement.
 **/
class Solution {
    // Alphabet de A à Z avec le ? à la fin
    private static final String alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ?";
    // Map (clé-valeur) qui enregistrera chaque ligne de chaque caractère en Ascii.
    // Clé = lettre
    // Valeur = liste des lignes de la lettre
    private static final Map<String, List<String>> asciiCharacters = new HashMap<>();

    public static void main(String args[]) {
        // On initialize notre Map des lignes vides pour l'instant
        for (int index = 0; index < alphabet.length(); index++) {
            String letter = Character.toString(alphabet.charAt(index));
            asciiCharacters.put(letter, new ArrayList<>());
        }

        Scanner in = new Scanner(System.in);
        int L = in.nextInt(); // On récupère la largeur d'une lettre
        int H = in.nextInt(); // On récupère la hauteur d'une lettre
        if (in.hasNextLine()) {
            in.nextLine();
        }
        String T = in.nextLine(); // On récupère le texte à transformer en Ascii Art
        // On boucle sur chaque ligne des caractères Ascii (hauteur = H)
        for (int i = 0; i < H; i++) {
            String line = in.nextLine(); // On récupère la ligne courante
            // Pour chaque lettre, on récupère les caractères correspondant pour cette ligne
            for (int index = 0; index < alphabet.length(); index++) {
                // La lettre courante
                String letter = Character.toString(alphabet.charAt(index));
                // La ligne pour la lettre courante (largeur = L)
                String letterLine = line.substring(index * L, index * L + L);
                // On ajouter la ligne de la lettre courante à la liste dans notre Map
                asciiCharacters.get(letter).add(letterLine);
            }
        }

        // On transforme notre text en majuscules (UpperCase)
        String text = T.toUpperCase();
        // On boucle sur chaque ligne des caractères Ascii (hauteur = H)
        for (int currentLine = 0; currentLine < H; currentLine++) {
            // On initialise notre ligne résultat
            String line = "";
            // On boucle sur chaque caractère du texte à transformer
            for (int index = 0; index < text.length(); index++) {
                // La lettre courante
                String letter = Character.toString(text.charAt(index));
                // On récupère la liste des lignes pour la lettre courante
                List<String> letterLine = asciiCharacters.get(letter);
                // Si la liste des ligne est "null" c'est qu'on ne connait pas le caractère
                if (letterLine == null) {
                    // Alors on utilise la liste pour le caractère "?"
                    letterLine = asciiCharacters.get("?");
                }
                // On ajoute la ligne courante à notre ligne résultat
                line += letterLine.get(currentLine);
            }
            // On affiche la ligne dans la console
            System.out.println(line);
        }
    }
}
```