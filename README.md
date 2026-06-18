# README.md

# Opis wykonania zadań

## Zadanie 3 – Przekształcenie danych do formatu 3-kolumnowego

### Cel
Usunięcie pustych linii z pliku wejściowego oraz zapisanie danych w układzie trzech kolumn.

### Użyte komendy

```bash
grep -v '^[[:space:]]*$' dane.txt > dane_clean.txt
```
Usuwa puste linie (lub linie zawierające wyłącznie białe znaki) z pliku `dane.txt` i zapisuje wynik do `dane_clean.txt`.

```bash
echo -e "x\ty\tz" > dane_3kolumny.txt
```
Tworzy plik `dane_3kolumny.txt` z nagłówkiem zawierającym trzy kolumny: `x`, `y`, `z`.

```bash
paste -d $'\t' - - - < dane_clean.txt >> dane_3kolumny.txt
```
Łączy kolejne trzy linie z pliku `dane_clean.txt` w jeden rekord zawierający trzy kolumny rozdzielone tabulatorami.

---

## Zadanie 4 – Tworzenie i zastosowanie pliku patch

### Cel
Porównanie dwóch plików tekstowych, utworzenie pliku różnic oraz aktualizacja pliku przy użyciu patcha.

### Użyte komendy

```bash
dos2unix lista.txt
```

```bash
dos2unix lista-pop.txt
```
Konwersja plików z formatu Windows (CRLF) do formatu Unix/Linux (LF).

```bash
diff lista.txt lista-pop.txt > wynik.patch
```
Porównuje oba pliki i zapisuje różnice do pliku `wynik.patch`.

```bash
patch lista.txt wynik.patch
```
Wprowadza do pliku `lista.txt` zmiany zapisane w pliku `wynik.patch`.

```bash
md5sum lista.txt
```

```bash
md5sum lista-pop.txt
```
Oblicza sumy kontrolne MD5 obu plików w celu sprawdzenia ich zgodności.

---

## Zadanie 5 – Konwersja danych CSV ↔ SQL

### CSV → SQL

#### Cel
Wygenerowanie instrukcji SQL INSERT na podstawie danych zapisanych w pliku CSV.

### Użyte komendy

```bash
awk -F';' '{print "INSERT INTO stepsData (time, intensity, steps) VALUES (" $1 ", " $2 ", " $3 ");"}' > wynik.sql
```
Generuje instrukcje SQL `INSERT` i zapisuje je do pliku `wynik.sql`.

```bash
sed -i '1d' wynik.sql
```
Usuwa pierwszy wiersz pliku (nagłówek CSV).

### SQL → CSV

#### Cel
Odtworzenie pliku CSV na podstawie instrukcji SQL INSERT.

### Użyte komendy

```bash
grep "INSERT INTO" steps-2csv.sql | sed 's/.*VALUES (//' | sed 's/);$//' | tr -d ' ' | sed 's/,/;/g' > wynik.csv
```
Wyodrębnia wartości z instrukcji SQL i zapisuje je w formacie CSV ze średnikami jako separatorami.

```bash
sed -E 's/^([0-9]+)000;/\1;/' wynik.csv > kopia.csv && mv kopia.csv wynik.csv
```
Zmienia zapis znacznika czasu z milisekund na sekundy.

```bash
sed -i '1i dateTime;steps;synced' wynik.csv
```
Dodaje nagłówek do pliku CSV.

---

## Zadanie 6 – Przygotowanie plików tłumaczeń JSON5

### Cel
Wygenerowanie plików pomocniczych do tłumaczenia oraz wyodrębnienie nowych wpisów między wersjami.

### Użyte komendy

```bash
awk '
/"[^"]+"\s*:/ {
  print "  // " $0
  print $0
  next
}
{
  print $0
}
' en-7.2.json5 > pl-7.2.json5
```
Tworzy plik, w którym każda linia z kluczem jest kopiowana i poprzedzana komentarzem.

```bash
diff en-7.2.json5 en-7.4.json5 | grep '^>' | sed 's/^> //' > wynik.txt
```
Porównuje pliki i zapisuje wyłącznie nowe linie występujące w wersji 7.4.

```bash
awk '
/"[^"]+"\s*:/ {
  print "  // " $0
  print $0
  next
}
{
  print $0
}
' wynik.txt > pl-7.4.json5
```
Przekształca wyodrębnione wpisy do formatu wykorzystywanego podczas tłumaczenia.

```bash
sed -i '1i {' pl-7.4.json5
```
Dodaje znak `{` na początku pliku.

```bash
echo "}" >> pl-7.4.json5
```
Dodaje znak `}` na końcu pliku.

---

## Zadanie 7 – Przetwarzanie i archiwizacja obrazów

### Cel
Rozpakowanie archiwów, konwersja obrazów oraz przygotowanie nowego archiwum ZIP.

### Użyte komendy

```bash
pacman -Syu
```
Aktualizuje środowisko MSYS2.

```bash
pacman -S mingw-w64-ucrt-x86_64-7zip
```
Instaluje program 7-Zip.

```bash
7z x kopie-1.zip -okopie1
```

```bash
7z x kopie-2.zip -okopie2
```
Rozpakowuje archiwa do odpowiednich katalogów.

```bash
for f in *.zip; do
  7z x "$f"
done
```
Rozpakowuje wszystkie archiwa ZIP znajdujące się w katalogu.

```bash
for f in *.png; do
  magick "$f" "${f%.png}.jpg"
done
```
Konwertuje obrazy PNG do formatu JPG.

```bash
for f in *.jpg; do
  magick "$f" -units PixelsPerInch -density 96x96 -resize x720 "tmp_$f" && mv "tmp_$f" "$f"
done
```
Zmienia rozdzielczość obrazów do 96 DPI i wysokości 720 pikseli.

```bash
7z a wynik.zip kopie1 kopie2
```
Tworzy końcowe archiwum ZIP.

---

## Zadanie 8 – Tworzenie galerii PDF

### Cel
Wygenerowanie dokumentu PDF zawierającego miniatury zdjęć.

### Użyte komendy

```bash
magick montage $(ls *.jpg | head -n 8) \
  -tile 2x4 \
  -geometry 800x600+10+60 \
  -set label '%f' \
  -pointsize 28 \
  output.pdf
```
Tworzy plik PDF zawierający osiem zdjęć rozmieszczonych w siatce 2×4 wraz z nazwami plików.

---

## Zadanie 9 – Sortowanie archiwów według dat

### Cel
Rozpakowanie archiwów i uporządkowanie plików ZIP w strukturze katalogów rok/miesiąc.

### Użyte komendy

```bash
pacman -Syu
```

```bash
pacman -S mingw-w64-ucrt-x86_64-7zip
```

```bash
7z x kopie-1.zip -okopie1
```

```bash
7z x kopie-2.zip -okopie2
```
Aktualizacja środowiska, instalacja 7-Zip oraz rozpakowanie archiwów.

```bash
mkdir zadanie
```
Tworzy katalog roboczy.

```bash
cp kopie1/*.zip kopie2/*.zip zadanie/
```
Kopiuje wszystkie pliki ZIP do katalogu `zadanie`.

```bash
cd zadanie
```
Przechodzi do katalogu roboczego.

```bash
for plik in *.zip
do
    rok=${plik:0:4}
    miesiac=${plik:5:2}

    mkdir -p "$rok/$miesiac"
    mv "$plik" "$rok/$miesiac/"
done
```
Tworzy strukturę katalogów według roku i miesiąca oraz przenosi do niej pliki.

---

## Zadanie 10 – Automatyczne generowanie galerii HTML

### Cel
Automatyczne utworzenie kodu galerii zdjęć oraz wstawienie go do pliku HTML.

### Użyte komendy

```bash
for img in *.jpg
do
cat <<EOF >> galeria.tmp
<div class="responsive">
  <div class="gallery">
    <a target="_blank" href="$img">
      <img src="$img">
    </a>
    <div class="desc">$img</div>
  </div>
</div>

EOF
done
```
Generuje fragmenty kodu HTML dla wszystkich plików JPG.

```bash
sed '/<!-- kolejne pliki galerii ... -->/r galeria.tmp' index.html > nowy.html
```
Wstawia wygenerowaną galerię do pliku HTML w miejscu wskazanego znacznika.
