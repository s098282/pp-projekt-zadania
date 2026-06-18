# Rozwiązania zadań 3--10

## Opis

Repozytorium zawiera rozwiązania zadań wykonanych w środowisku MSYS2 z
wykorzystaniem narzędzi systemów Unix/Linux. Ponieważ rozwiązania nie
zostały przygotowane w postaci skryptów, poniżej przedstawiono opis
kolejnych etapów wykonania każdego zadania wraz z wykorzystanymi
poleceniami.

------------------------------------------------------------------------

# Zadanie 3 -- Przygotowanie danych w trzech kolumnach

## Krok 1 -- Usunięcie pustych linii

`grep -v '^[[:space:]]*$' dane.txt > dane_clean.txt`

Usuwa puste linie oraz linie zawierające wyłącznie białe znaki.

## Krok 2 -- Utworzenie nagłówka

`echo -e "x\ty\tz" > dane_3kolumny.txt`

Tworzy plik z nagłówkiem trzech kolumn.

## Krok 3 -- Połączenie danych

`paste -d $'\t' - - - < dane_clean.txt >> dane_3kolumny.txt`

Łączy kolejne trzy rekordy w jedną linię.

------------------------------------------------------------------------

# Zadanie 4 -- Porównywanie plików

## Konwersja do formatu Unix

`dos2unix lista.txt` `dos2unix lista-pop.txt`

Konwersja CRLF na LF.

## Tworzenie pliku różnic

`diff lista.txt lista-pop.txt > wynik.patch`

Porównanie plików.

## Aktualizacja pliku

`patch lista.txt wynik.patch`

Naniesienie zmian.

## Sprawdzenie zgodności

`md5sum lista.txt` `md5sum lista-pop.txt`

Obliczenie sum kontrolnych MD5.

------------------------------------------------------------------------

# Zadanie 5 -- Konwersja CSV i SQL

## CSV → SQL

Generowanie instrukcji INSERT za pomocą AWK oraz usunięcie nagłówka przy
użyciu SED.

## SQL → CSV

Wyodrębnienie danych z instrukcji INSERT, zmiana separatorów, konwersja
czasu z milisekund na sekundy oraz dodanie nagłówka.

------------------------------------------------------------------------

# Zadanie 6 -- Przetwarzanie JSON5

Przy użyciu AWK przygotowano pliki tłumaczeń poprzez kopiowanie i
komentowanie wpisów.

Za pomocą DIFF, GREP i SED wyodrębniono nowe wpisy z kolejnej wersji
pliku.

Na końcu dodano nawias otwierający i zamykający tworzące poprawną
strukturę JSON5.

------------------------------------------------------------------------

# Zadanie 7 -- Archiwa i obrazy

Wykonano: - aktualizację środowiska MSYS2, - instalację programu
7-Zip, - rozpakowanie archiwów, - automatyczne rozpakowanie wszystkich
plików ZIP, - konwersję PNG do JPG, - zmianę parametrów obrazów, -
utworzenie archiwum wynikowego.

------------------------------------------------------------------------

# Zadanie 8 -- Generowanie PDF

Przy pomocy ImageMagick wygenerowano dokument PDF zawierający osiem
obrazów rozmieszczonych w układzie 2×4 wraz z podpisami.

------------------------------------------------------------------------

# Zadanie 9 -- Sortowanie archiwów

Wykonano: - przygotowanie środowiska, - rozpakowanie archiwów, -
utworzenie katalogu roboczego, - skopiowanie plików, - utworzenie
katalogów według roku i miesiąca, - automatyczne posortowanie plików
ZIP.

------------------------------------------------------------------------

# Zadanie 10 -- Galeria HTML

Przy pomocy pętli Bash wygenerowano kod HTML dla wszystkich obrazów JPG.

Następnie wygenerowane wpisy zostały automatycznie dodane do strony
internetowej przy użyciu programu SED.

------------------------------------------------------------------------

# Podsumowanie

W projekcie wykorzystano narzędzia: - Bash, - grep, - awk, - sed, -
diff, - patch, - dos2unix, - md5sum, - 7-Zip, - ImageMagick.

Rozwiązania umożliwiają automatyzację przetwarzania danych tekstowych,
konwersji formatów plików, organizacji archiwów oraz generowania
dokumentów i galerii HTML.