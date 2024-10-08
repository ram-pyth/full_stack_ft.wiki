### **Paskaita: Funkcijos – pažangi dalis**

#### **Įvadas į `*args` ir `**kwargs`**
Pažengusios funkcijų naudojimo galimybės apima galimybę priimti kintamą kiekį argumentų, naudojant `*args` ir `**kwargs`. Tai suteikia didelį lankstumą kuriant funkcijas, kurios gali priimti įvairų skaičių argumentų be iš anksto nustatyto kiekio.

---

#### **1. `*args` naudojimas funkcijose**
`*args` leidžia funkcijai priimti nežinomą skaičių pozicinių argumentų, kurie yra supakuojami į tuple. Tai leidžia naudoti funkciją su bet kokiu argumentų kiekiu.

```python
def print_args(*args):
    print(args)
    print(type(args))

print_args("Adomas", "sausis", 1000)
```

**Apibendrinimas:**  
Naudodami `*args`, galime perduoti nežinomą kiekį argumentų funkcijai, kuri juos priims ir apdoros kaip tuple.

---

#### **2. Funkcija su daugybe vardų**
Galima naudoti `*args`, kad funkcija dirbtų su įvairiais vardais, formuodama rezultatus iš daugelio argumentų.

```python
def give_hello_to_names(*args):
    res = ""
    for name in args:
        res += f"Hello {name}\n"
    return res

print(give_hello_to_names("Ram", "Adomas", "Valdas"))
```

**Apibendrinimas:**  
Ši funkcija suformuoja pasisveikinimus su kiekvienu vardu, kuris buvo perduotas per `*args`, parodant, kaip galima dirbti su kintamu argumentų kiekiu.

---

#### **3. Argumentų derinimas su `*args`**
`*args` gali būti derinamas su kitais argumentų tipais. Tai leidžia naudoti ir pozicinius argumentus, kartu su kintamu kiekiu papildomų argumentų.

```python
def multiply_all_by_numb(numb, *args):
    for elem in args:
        print(elem * numb)

multiply_all_by_numb(7, 10, 11, 50)
```

**Apibendrinimas:**  
Čia matome, kaip `*args` galima derinti su poziciniais argumentais, kad būtų galima valdyti tiek fiksuotus, tiek kintamus duomenis vienoje funkcijoje.

---

#### **4. Kelių argumentų tipų derinimas**
Kombinuojant paprastus argumentus, `*args`, ir vardinius argumentus (keyword arguments), galima sukurti labai lankstų funkcijų dizainą.

```python
def multiply_all_by_numb(numb, *args, text="* DAUGYBA"):
    for elem in args:
        print(f"{elem * numb} {text}")

multiply_all_by_numb(7, 10, 11, 50)
multiply_all_by_numb(7, 10, 11, 50, text="***")
```

**Apibendrinimas:**  
Vardinių argumentų (`keyword arguments`) ir `*args` derinimas leidžia funkcijai priimti įvairius argumentus ir juos tvarkyti efektyviai.

---

#### **5. Rezultatų grąžinimas naudojant `*args`**
Funkcija gali apdoroti `*args` argumentus ir grąžinti suformuotą rezultatą, pavyzdžiui, sąrašą daugybos rezultatų.

```python
def return_list_of_multiplied_numbs(numb, *args, info=False):
    multiplied_numbs = [elem * numb for elem in args]
    if info:
        print(f"daugiklis: {numb}, args: {args}, rezultatas: {multiplied_numbs}")
    return multiplied_numbs

res = return_list_of_multiplied_numbs(7, 10, 11, 50)
print(res)  # [70, 77, 350]

res = return_list_of_multiplied_numbs(3, 10, 11, 50, info=True)  # daugiklis yra: 3 *args yra: (10, 11, 50) rezultatas yra: [30, 33, 150]
print(res)  # [30, 33, 150]
```

**Apibendrinimas:**  
Ši funkcija ne tik priima kintamą kiekį argumentų, bet ir grąžina rezultatą kaip sąrašą, parodydama, kaip galima manipuliuoti perduotais argumentais ir grąžinti apdorotus duomenis.

---

Šioje paskaitos dalyje nagrinėjome `*args` naudojimo galimybes, įskaitant jo kombinavimą su kitais argumentų tipais ir jų lankstumą perduodant įvairų argumentų kiekį į funkcijas.