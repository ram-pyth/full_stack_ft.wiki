### **Comprehensions sudarymas ir filtravimo operacijos**

`Comprehensions` (sutrumpintos sąrašų, žodynų, aibių ir kitų struktūrų sudarymo konstrukcijos) leidžia lengvai kurti naujus sąrašus ar kitas struktūras iš esamų duomenų, naudojant ciklus, sąlyginius sakinius ir įvairias operacijas. Pagrindiniai veiksmai gali būti apimantys tiek duomenų transformacijas, tiek filtravimą.

---

#### **List Comprehensions naudojimas**
Šis fragmentas moko, kaip sukurti naują sąrašą naudojant `list comprehension`, kuris leidžia sudaryti sąrašus efektyviau ir trumpiau nei naudojant paprastą `for` ciklą.

```python
kaupiklis = []
duomenu_listas = [1, 10, 2, 20, 3, 30, 4, 40]

for elem in duomenu_listas:
    kaupiklis.append(elem)

print(kaupiklis)

# tas pats rezultatas, naudojant list comprehension
kaupiklis2 = [elem for elem in duomenu_listas]
print(kaupiklis2)
```

**Apibendrinimas:**  
Pirmasis kodo fragmentas parodo, kaip paprastas `for` ciklas naudojamas sąrašui sukurti, o antrasis parodo, kaip tą patį galima pasiekti naudojant `list comprehension`. `list comprehension` suteikia trumpesnį ir labiau efektyvų būdą kurti sąrašus.

---

#### **Operacijų atlikimas naudojant list comprehension**
Šis fragmentas moko, kaip naudoti `list comprehension`, kad būtų atliekamos įvairios operacijos su sąrašo elementais, pvz., skaičių dauginimas arba kvadratų ir kubų skaičiavimas.

```python
# visi seno listo skaičiai sudauginami iš 9
kaupiklis3 = [elem * 9 for elem in duomenu_listas]
print(kaupiklis3)

# visi seno listo skaičiai padalinti iš 100
kaupiklis4 = [elem / 100 for elem in duomenu_listas]
```

**Apibendrinimas:**  
Šiame fragmente parodoma, kaip `list comprehension` gali būti naudojamas norint atlikti skaičiavimus su kiekvienu sąrašo elementu. Pvz., visi sąrašo skaičiai gali būti padauginami arba padalinti iš tam tikros reikšmės.

---

#### **Vidinės struktūros sudarymas naudojant list comprehension**
Šis pavyzdys parodo, kaip sukurti sudėtingesnes struktūras, tokias kaip sąrašai, kurių elementai patys yra sąrašai su skaičių kvadratais ir kubais.

```python
# struktūra [skaicius, skaicius kvadratu]
kaupiklis5 = [[elem, elem ** 2] for elem in duomenu_listas]
print(kaupiklis5)

# struktūra [skaicius, skaicius kvadratu, skaicius kubu]
kaupiklis6 = [[elem, elem ** 2, elem ** 3] for elem in duomenu_listas]
print(kaupiklis6)
```

**Apibendrinimas:**  
Šis fragmentas parodo, kaip naudoti `list comprehension`, kad būtų sukurti sudėtingesni sąrašai, kur kiekvienas sąrašo elementas yra kitas sąrašas, kuriame saugomos tam tikros skaičių transformacijos, pvz., kvadratai ir kubai.

---

#### **Duomenų filtravimas naudojant list comprehension**
Šis fragmentas moko, kaip filtruoti sąrašus pagal tam tikras sąlygas naudojant `list comprehension`.

```python
listas = [1, 10, 2, 20, 3, 30, 4, 40, 99]

# išfiltruojam, kad gautume elementus tik mažesnius už 10
res = [elem for elem in listas if elem < 10]
print(res)
```

**Apibendrinimas:**  
Čia parodoma, kaip `list comprehension` gali būti naudojamas ne tik kurti naujus sąrašus, bet ir išfiltruoti elementus pagal nurodytą sąlygą (pvz., gauti elementus, kurie yra mažesni nei 10).

---

#### **Sudėtingas list comprehension su keliais `for` ir sąlyginiais sakiniais**
Šis fragmentas moko, kaip galima naudoti kelis `for` ciklus ir sąlyginius sakinius viename `list comprehension`.

```python
raides = ['A', 'B', 'C']
skaiciai = ['1', '2', '3', '4']

res = [raid + sk for raid in raides for sk in skaiciai]
print(res)

# su sutrumpintu if sakiniu
res = [elem if elem % 2 == 0 else "nelyginis" for elem in listas]
print(res)
```

**Apibendrinimas:**  
Šis pavyzdys parodo, kaip `list comprehension` gali būti naudojami su keliais `for` ciklais ir sąlyginiais operatoriais, kad būtų galima kurti sudėtingas struktūras ir valdyti, kokie elementai bus įtraukti į galutinį sąrašą.

---

#### **Comprehension naudojimas su kitomis duomenų struktūromis**
Šis fragmentas moko, kaip naudoti comprehension su kitomis struktūromis, tokiomis kaip tuplės, žodynai ir aibės.

```python
# tuple comprehension
tuple_res = tuple(elem for elem in listas)
print(tuple_res)

# dict comprehension
dict_res = {elem: elem ** 2 for elem in listas}
print(dict_res)

# set comprehension
set_res = {elem for elem in listas}
print(set_res)
```

**Apibendrinimas:**  
Comprehension gali būti naudojami ne tik sąrašų kūrimui, bet ir kuriant kitas struktūras, tokias kaip tuplai, žodynai ir aibės. Šis fragmentas moko, kaip panaudoti comprehension šių struktūrų formavimui.