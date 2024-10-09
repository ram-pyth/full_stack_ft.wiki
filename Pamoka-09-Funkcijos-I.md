### **Paskaita: Funkcijos ir jų naudojimas**

#### **Įvadas į funkcijas**
Funkcijos yra specialiai apibrėžti kodo fragmentai, kurie gali būti iškviečiami pagal pavadinimą bet kurioje programos dalyje. Jos padeda organizuoti ir struktūrizuoti kodą, leidžia išvengti kodo kartojimo, nes funkcijas galima naudoti pakartotinai.

---

#### **Funkcijų paskirtis**
Funkcijos leidžia sugrupuoti logiką į atskirus blokus, kurie gali būti iškviečiami kelis kartus. Šis pavyzdys parodo, kaip aprašyti funkciją ir kaip ji gali būti naudojama programoje.

```python
# def <mūsų sugalvotas funkcijos pavadinimas> (): - skliausteliuose, funkcijos priimamasis
def say_hello():
    print("Hello world!!!")
    print("Funkcija atsisveikina")

# def aukščiau yra tik paruoštas vykdymui kodas,
# realiai jis įvykdomas, parašius funkcijos iškvietimą
say_hello()

# bandymas įsidėti funkcijos darbo rezultatą į kintamąjį
res = say_hello()  # į res įrašoma None, nes mūsų funkcijoje neaprašytas duomenų atidavimas iš funkcijos
print(res)  # None
```

**Apibendrinimas:**  
Funkcijos „print_hello“ pavyzdys demonstruoja, kaip galima išvengti kodo kartojimo, apibrėžiant atskiras funkcijas ir jas iškviečiant, kai reikia.

---

#### **Argumentai ir return reikšmės**
Funkcijos gali priimti argumentus (duomenis) ir grąžinti reikšmes naudojant `return`. Tai leidžia atlikti veiksmus su perduotais duomenimis ir gauti rezultatą.

```python
def give_hello_world():
    return "Hello world!"

res = give_hello_world()
print(res)  # Hello world!
```

**Apibendrinimas:**  
Funkcija `give_hello_world` parodo, kaip `return` naudojama grąžinti rezultatą. Tai padeda bendrauti funkcijoms ir pagrindinei programai.

---

#### **Funkcijos su keliais argumentais**
Funkcijos gali priimti kelis argumentus ir vykdyti veiksmus su kiekvienu iš jų. Tai suteikia galimybę apdoroti daugiau duomenų vienu metu.

```python
def say_hello_to2(name1, name2):
    hello_string = f"Hello to {name1} and hello to {name2}"
    return hello_string

res = say_hello_to2("Ramūnas", "Adomas")
print(res)
```

**Apibendrinimas:**  
Funkcija `say_hello_to2` priima du argumentus ir grąžina pasisveikinimą abiem žmonėms. Funkcijos gali apdoroti kelis duomenis vienu metu, atsižvelgiant į jų paskirtį.

---

#### **Numatytosios reikšmės ir keyword argumentai**
Šiame fragmente parodoma, kaip funkcijoms galima suteikti numatytąsias argumentų reikšmes ir kaip jas galima perduoti naudojant keyword argumentus.

```python
def greet(name="Drauge"):
    print(f"Hello, {name}!")

greet()  # Hello, Drauge!
greet("Ramūnas")  # Hello, Ramūnas!
```

Dalis argumentų gali būti poziciniai, jie rašomi pirmieji, po to rašomi keyword argumentai su numatytomis(default) reikšmėmis.

```python
# pacientas - paprastas argumentas
# gydytojas - default, keyword argumentas, jam priskiriama iškarto reikšmė,
# nes gydytojas gyd. Pagalnutylenis, yra pagrindinis ir dažniausiai priima
# pacientus
def priimk_pacienta(pacientas, gydytojas="gyd. Pagalnutylenis"):
    irasas_gyd_zurnale = f"Pacientas {pacientas}, priėmė {gydytojas}"
    return irasas_gyd_zurnale


res = priimk_pacienta("Adomas")
print(res)  # Pacientas Adomas, priėmė gyd. Pagalnutylenis

res = priimk_pacienta("Rolandas")
print(res)  # Pacientas Rolandas, priėmė gyd. Pagalnutylenis

res = priimk_pacienta("Adomas", gydytojas="gyd. Pakeitenis")
print(res)  # Pacientas Adomas, priėmė gyd. Pakeitenis
```

**Apibendrinimas:**  
Naudojant numatytąsias argumentų reikšmes, galima užtikrinti, kad funkcija veiks net ir be pateiktų argumentų. `Keyword` argumentai leidžia nurodyti reikšmes konkretiems parametrams pagal pavadinimą.

---

#### **Loginiai jungikliai funkcijose**
Funkcijos gali naudoti loginę struktūrą sprendimams priimti pagal argumentus. Loginiai jungikliai leidžia keisti funkcijos elgesį pagal perduotus duomenis. Loginiams jungikliams naudojami `keyword` argumentai su numatytomis reikšmėmis `True` arba `False`

```python
# speciali dalybos funkcija vykdanti
# paprastą dalybą ARBA (logika keičiasi)
# dalybą iki sveiko skaičiaus
def dalink_spec(sk1, sk2, iki_sveiko_sk=False):
    if not iki_sveiko_sk:
        return sk1 / sk2
    else:
        return sk1 // sk2
```

**Apibendrinimas:**  
Loginiai jungikliai leidžia funkcijai grąžinti rezultatą pagal tam tikrą sąlygą. Pavyzdžiui, funkcija `is_even` patikrina, ar skaičius lyginis.

---

#### **Docstringai funkcijose**
Docstringai naudojami funkcijos aprašymui, siekiant aiškiai nurodyti, ką ji daro, kokius argumentus priima ir ką grąžina. Doctringus galima matyti Pycharm užvedos pelės žymeklį ant funkcijos iškvietimo, tas suteikia patogumą išsiaiškinti ką daro viena ar kita funkcija.

```python
def say_hello(name):
    """
    Priima vardą ir atspausdina pasisveikinimą.
    :param name: str - vardas žmogaus
    :return: None
    """
    print(f"Hello, {name}")
```

**Apibendrinimas:**  
Docstringai pateikia funkcijos dokumentaciją, kuri leidžia programuotojams greitai suprasti funkcijos paskirtį ir kaip ji naudojama.

---

#### **Type hints ir anotacijos**
Type hints leidžia nurodyti duomenų tipus, kuriuos funkcijos priima arba grąžina. Tai padidina kodo aiškumą ir gali padėti išvengti klaidų, nes anotacijas naudoja automatiniai parašyto kodo tikrintojai.

```python
def add(x: int, y: int) -> int:
    return x + y

res = add("10", 10)  # bus rodomas įspėjimas
```

**Apibendrinimas:**  
Type hints naudojimas nurodo funkcijos argumentų ir grąžinamų duomenų tipus, padedant programuotojams aiškiau suprasti, kokie duomenys turėtų būti perduodami funkcijoms ir kokio tipo rezultatai bus grąžinami.

---
#### **1. Įvadas į `**kwargs`**
`**kwargs` naudojamas funkcijose, kai norima priimti iš anksto nežinomą kiekį vardinių argumentų (keyword arguments). Vardiniai argumentai paverčiami į žodyną (dict), kur raktai yra argumentų pavadinimai, o reikšmės – perduotos reikšmės. Tai suteikia didelį lankstumą priimant ir apdorojant funkcijas su įvairiais keyword argumentais.

---

#### **2.  `**kwargs` mechanizmas**
Kai funkcija priima kintamą kiekį vardinių argumentų ir jų reikšmių per `**kwargs`, jie yra supakuojami į žodyną.

```python
def print_kwargs(**kwargs):  # ** - pakavimas į žodyną, kintamajame kwargs
    print(kwargs)
    print(type(kwargs))


print_kwargs(pirmas=1, antras=2)  # {'pirmas': 1, 'antras': 2} <class 'dict'>
```

**Apibendrinimas:**  
Funkcija `print_kwargs` priima nežinomą kiekį vardinių argumentų ir juos supakuoja į žodyną. Naudojant `**kwargs`, galima perduoti įvairius parametrus į funkciją ir juos apdoroti dinamiškai.

---

#### **3. `**kwargs` su numatytaisiais argumentais**
Naudojant `**kwargs` vietoje atskirų keyword argumentų, galima patogiau perduoti keyword argumentus svetimai funkcijai, kurią mes kviečiame savojoje funkcijoje.
Pirma funkcija nesinaudoja `**kwargs` ir kuria savo keyword argumentus, kad juos po to perduotų print(svetimai) funkcijai jos keyword argumentus `sep` ir `end`. Matome kaip tai nepatogu.

```python
def print_list(listas, skirtukas=" ", eilutes_pabaiga="\n"):
    for elem in listas:
        print(elem, "mėn.", sep=skirtukas, end=eilutes_pabaiga)

listas_duom = ['sausis', 'vasaris', 'kovas']
print_list(listas_duom)
print_list(listas_duom, skirtukas="|||", eilutes_pabaiga="***\n")
```
Vienas iš pagrindinių `**kwargs` naudojimo būdų yra perduoti iš funkcijos į kitą funkciją tam tikrus keyword argumentus. Šiame pavyzdyje perdarom ankstesnę funkciją ir `**kwargs` yra naudojamas kaip būdas perduoti parametrus į `print` funkciją.

```python
def print_list(listas, **kwargs):   # kwargs panaudosim print funkcijos keyword argumentams
    for elem in listas:
        print(elem, "mėn.", **kwargs)  # kwargs žodynas išpakuojamas į keyword argumentus

print_list(listas_duom)
print_list(listas_duom, sep=">>>")
print_list(listas_duom, sep=">>>", end="---")
```

**Apibendrinimas:**  
Naudodami `**kwargs`, galime lengvai perduoti keyword argumentus į kitą funkciją, tokią kaip `print`. Tai labai naudinga, kai norime perduoti daug argumentų arba kai nežinome visų argumentų iš anksto.

---

#### **5. Nereikalingų argumentų sugėrimas naudojant `**kwargs`**
Kartais naudojamas `**kwargs`, kai norime, kad funkcija priimtų ir ignoruotų nereikalingus argumentus. Tai yra patogus būdas neleisti funkcijai sugriūti dėl nenumatytų argumentų.

```python
def kelk_laipsniu(sk, laipsnis=2, **kwargs):
    res = sk ** laipsnis
    return res

kelk_laipsniu(2, laipsnis=3, radianas=2)  # radianas yra nenumatytas parametras, jį sugeria kwargs
```

**Apibendrinimas:**  
Naudojant `**kwargs`, galima "sugerti" ir ignoruoti nenumatytus argumentus, kurie kitaip gali crashinti funkciją. Tai suteikia galimybę funkcijoms priimti papildomus argumentus, kurių jos nebūtinai naudos.

---
#### **Įvadas į lambda funkcijas**
Lambda funkcijos, dar vadinamos anoniminėmis funkcijomis, yra paprastos vienos eilutės funkcijos be pavadinimo. Jų pagrindinė paskirtis – naudoti kartu su kitomis funkcijomis, kurios jas priima kaip argumentą, tokiose situacijose kaip rūšiavimas, filtravimas ar map'inimas.

---

#### **1. Lambda funkcijos ir rūšiavimas**
Šiame pavyzdyje pateikiami darbuotojų duomenys, kuriuos galima rūšiuoti naudojant įprastą funkciją arba lambda funkciją. Pirmiausia parodytas rūšiavimas pagal numatytąją tvarką, o tada – rūšiavimas pagal funkciją ir lambda.

```python
darbuotojai = [
    ['Valdas', 'programuotojas', 2000],
    ['Adomas', 'direktorius', 3000],
    ['Aldona', 'vadybininkas', 1800],
    ['Jogaila', 'programuotojas', 2500]
]

# Rūšiavimas pagal pirmąjį elementą (vardą) – numatytoji rūšiavimo tvarka
res = sorted(darbuotojai)
print(res)
```

**Apibendrinimas:**  
Pagal numatytąją rūšiavimo tvarką, sąrašas yra rikiuojamas pagal pirmąjį elementą kiekvienoje vidinėje struktūroje (vardą). Tai yra natūralus būdas rikiuoti string'ų sąrašus.

---

#### **2. Rūšiavimas naudojant paprastą funkciją**
Galime kurti funkcijas, kurios leidžia atlikti rūšiavimą pagal specifinius sąrašo elementus, pavyzdžiui, pagal profesiją ar atlyginimą.

```python
def grazink_index_1(listas):
    return listas[1]  # grąžina profesiją

res = sorted(darbuotojai, key=grazink_index_1)
print(res)
```

**Apibendrinimas:**  
Funkcija `grazink_index_1` leidžia rūšiuoti sąrašą pagal antrąjį elementą (profesiją). Tai rodo, kaip sukurti paprastas funkcijas, kurios naudojamos kaip rūšiavimo `key` argumentai.

---

#### **3. Rūšiavimas naudojant lambda funkciją**
Tas pats rūšiavimas gali būti atliktas daug greičiau naudojant lambda funkciją, kuri veikia kaip anoniminė vienos eilutės funkcija.

```python
res = sorted(darbuotojai, key=lambda listas: listas[-1])  # rūšiavimas pagal atlyginimą
print(res)
```

**Apibendrinimas:**  
Naudodami lambda funkciją, galime greitai apibrėžti rūšiavimo kriterijų be atskiros funkcijos kūrimo. Šiuo atveju rūšiuojama pagal paskutinį elementą (atlyginimą), ir lambda funkcija leidžia tai padaryti greitai bei efektyviai.

---

