Čia pateikiu integruotų funkcijų santrauką, apibendrindamas kiekvieno failo turinį kartu su savo įžvalgomis:

---

### Python integruotos funkcijos: Pagrindai

Python siūlo daug integruotų funkcijų, kurios palengvina įvairias operacijas su duomenimis, jų apdorojimą, spausdinimą, įvedimą ir kt. Šios funkcijos leidžia atlikti dažniausiai naudojamas užduotis be papildomų bibliotekų. Dažnai naudojamos funkcijos:

1. **`print`** – naudojama informacijai išvesti į terminalą.
    - Pavyzdys:
      ```python
      print("Hello, world!")
      ```
    - Spausdina tekstą ar kintamąjį į konsolę.

2. **`input`** – priima vartotojo įvestį iš terminalo.
    - Pavyzdys:
      ```python
      vardas = input("Įveskite savo vardą: ")
      print(vardas)
      ```

3. **`len`** – grąžina rinkinio (pvz., sąrašo ar eilutės) ilgį.
    - Pavyzdys:
      ```python
      text = "ABC"
      res = len(text)  # Grąžins 3
      ```

4. **`sum`** – apskaičiuoja sekos elementų sumą.
    - Pavyzdys:
      ```python
      skaiciu_listas = [10, 122, 8, 7]
      res = sum(skaiciu_listas)  # Grąžins 147
      ```

5. **`max` ir `min`** – grąžina didžiausią ir mažiausią reikšmę sekoje.
    - Pavyzdys:
      ```python
      res = max(skaiciu_listas)  # Grąžins 122
      res = min(skaiciu_listas)  # Grąžins 7
      ```

6. **`type`** – nustato kintamojo tipą.
    - Pavyzdys:
      ```python
      text = "ABC"
      res = type(text)  # Grąžins <class 'str'>
      ```

7. **`int`, `float`, `str`, `tuple`, `list`, `bool`** – duomenų konvertavimo funkcijos, leidžiančios pakeisti vieną tipą į kitą.

**Apibendrinimas:** Šios funkcijos yra būtinos kasdieniame programavime. Svarbu nepavadinti kintamųjų, kad jie sutaptų su integruotų funkcijų pavadinimais, nes tai gali sukelti klaidų. Pavyzdžiui, `sum = 5` užblokuotų galimybę naudoti `sum()` funkciją.

---

### `range` funkcija

Funkcija `range` grąžina nurodytą skaičių diapazoną, kuris dažniausiai naudojamas kartu su `for` ciklu.

1. **`range` naudojimas su ciklu:**
    - Pavyzdys:
      ```python
      for skaicius in range(5):
          print(skaicius)
      ```

2. **Praktiniai panaudojimai:**
    - `range` funkcija gali būti naudojama, kai reikia pakartoti veiksmus, atlikti skaičiavimus ar tiesiog kartoti kodą tam tikrą kartų skaičių.
    - Pavyzdys su ciklu:
      ```python
      for skaicius in range(5):
          print(skaicius ** 2)  # Skaičiaus kvadratas
      ```

**Apibendrinimas:** `range` yra galinga funkcija, naudojama ne tik iteracijoms, bet ir skaičiavimams bei kodo struktūrų kartojimui, o tai ypač naudinga kuriant kilpas su valdomais ciklais.

---

### `print` funkcija su parametrais

`print` funkcija gali priimti kelis parametrus, kurie kontroliuoja spausdinimo stilių.

1. **Separatorius (`sep`)** – skirtas nustatyti, kaip atskirti elementus.
    - Pavyzdys:
      ```python
      print("A", "B", "C", sep="|")  # A|B|C
      ```

2. **Baigiamoji reikšmė (`end`)** – nustato, ką spausdinti po eilutės pabaigos.
    - Pavyzdys:
      ```python
      print("Hello", end=" ")
      print("World!")  # Hello World!
      ```

**Apibendrinimas:** Šie parametrai suteikia daugiau galimybių kontroliuoti, kaip informacija bus spausdinama. Tai naudinga, kai reikia formatuoti išvestį arba kurti sudėtingesnes spausdinimo struktūras.

---

### `type` funkcija ir tipų patikra

`type` funkcija naudojama norint patikrinti kintamojo tipą, o tai yra naudinga atliekant įvairius duomenų apdorojimo veiksmus.

1. **Tipų tikrinimas:**
    - Pavyzdys:
      ```python
      listas = ['A', 123, True]
      for elem in listas:
          if type(elem) == str:
              print(elem.upper())  # Didžiosiomis raidėmis
          elif type(elem) == int:
              print(elem * 10)  # Dauginama iš 10
      ```

**Apibendrinimas:** Tipų patikra padeda užtikrinti, kad duomenys būtų tinkamai apdorojami pagal jų tipą. Naudinga rašant sąlygas ar ciklus, kai reikia tikrinti ir skirtingai tvarkyti skirtingus duomenų tipus.

---

### `round` ir `sorted` funkcijos

1. **`round`** – naudojama skaičių su kableliu apvalinimui.
    - Pavyzdys:
      ```python
      x = 1.123456789
      res = round(x, 3)  # Grąžins 1.123
      ```

2. **`sorted`** – rikiuoja duomenis didėjimo arba mažėjimo tvarka.
    - Pavyzdys:
      ```python
      skaiciai = [5, 1, 0, 100, 20]
      res = sorted(skaiciai)  # Grąžins [0, 1, 5, 20, 100]
      ```

3. **Lietuviškų raidžių rikiavimas:**
    - Naudojant `locale`, galima tinkamai rikiuoti tekstą su lietuviškomis raidėmis:
      ```python
      import locale
      locale.setlocale(locale.LC_ALL, 'lt_LT')
      list_lt = ["Žemė", "Ąžuolas", "Vilnius"]
      res = sorted(list_lt, key=locale.strxfrm)
      ```

**Apibendrinimas:** `round` ir `sorted` yra labai naudingos funkcijos, leidžiančios lengvai apvalinti skaičius ir rikiuoti sąrašus. Ypatingai svarbu atkreipti dėmesį į kalbines subtilybes, kai rikiuojami tekstai su specifiniais simboliais, pvz., lietuviškais rašmenimis.