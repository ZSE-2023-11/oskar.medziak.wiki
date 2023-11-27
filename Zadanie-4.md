
### 1. Funkcje Skrótu (Hash):

- Opis: Funkcje skrótu, znane również jako algorytmy haszujące, są używane do jednokierunkowego przekształcenia hasła w krótki ciąg znaków o stałej długości (hash). W przeciwnym razie, skróty są trudne do odwrócenia, co oznacza, że nie można łatwo odzyskać oryginalnego hasła z jego skrótu.
- Przykłady: SHA256, SHA512, SHA-3, bcrypt, Argon2.    *SHA256 od SHA512 różni się jedynie liczbą rund. Ich struktury są praktycznie identyczne.*

### Sól (Salt):

- Opis: Sól to unikalny losowy ciąg danych, który jest dodawany do hasła przed zastosowaniem funkcji skrótu. Dodanie soli zapobiega atakom słownikowym i atakom przy użyciu tęczowych tablic, ponieważ nawet identyczne hasła będą miały różne skróty w zależności od zastosowanej soli.
- Przykłady: Losowe ciągi bajtów generowane przez silnik RNG (Generator Liczb Losowych).

### Funkcje Deriwacji Klucza (Key Derivation Functions - KDF):

- Opis: KDF są używane do generowania dłuższych i bardziej złożonych kluczy na podstawie krótkiego hasła. Są używane w celu zwiększenia bezpieczeństwa przed atakami typu brute-force.
- Przykłady: PBKDF2 (Password-Based Key Derivation Function 2), bcrypt, scrypt, Argon2.

### Algorytmy Szyfrowania:

- Opis: W niektórych przypadkach, szczególnie gdy konieczne jest przechowywanie bardziej złożonych danych niż same hasła, stosuje się algorytmy szyfrowania. W przeciwieństwie do funkcji skrótu, algorytmy szyfrowania są dwukierunkowe, co oznacza, że można odzyskać oryginalne dane przy użyciu klucza.
- Przykłady: AES (Advanced Encryption Standard), Twofish, Blowfish.

### Protokoły Autentykacji:

- Opis: Protokoły autentykacji są stosowane w celu uwierzytelniania użytkownika przed dostępem do systemu. Mogą obejmować również funkcje kryptograficzne do bezpiecznej wymiany informacji uwierzytelniającej.
- Przykłady: OAuth, OpenID Connect, JWT (JSON Web Tokens).


### Kod do hashowania hasła.
```php
<?php
function hash_password($password) {
    // Wybierz odpowiedni algorytm, np. SHA256
    $hashed_password = hash('sha256', $password);
    return $hashed_password;
}

// Przykład użycia:
$password_to_save = "hash_haslo";
$hashed_password = hash_password($password_to_save);

function check_password($entered_password, $stored_password) {
    return hash('sha256', $entered_password) == $stored_password;
}
?>
```
### Kod do sprawdzenia hashowanego hasła.
```php
<?php
// Przykład użycia:
$entered_password = "hash_haslo";
$is_password_correct = check_password($entered_password, $hashed_password);

if ($is_password_correct) {
    echo "Poprawne logowanie!";
} else {
    echo "Błędne hasło.";
}

echo "Zaszyfrowane hasło: " . $hashed_password;

?>
```