# Övningstenta

Gör uppgifterna utan hjälpmedel. Formatet på övningstentan och riktiga tentan är liknande. För godkänt krävs 8p och för VG krävs 16p.

## 1. Vad skrivs ut? (2p)

```py
ålder = 16

if ålder >= 18:
    print("Vuxen")
else:
    print("Inte vuxen")
```

a) Liten

b) Stor

c) 7

d) Ingenting

## 2. Vad skrivs ut? (2p)

```py
tal = 0

if tal > 0:
    print("Positivt")
elif tal < 0:
    print("Negativt")
else:
    print("Noll")
```


a) Positivt

b) Negativt

c) Noll

d) 0

## 3. Vad gör den här koden? (2p)

```py
1. import matplotlib.pyplot as plt
2.
3. x = list(range(10)) 
4. y = [i**2 for i in x]
5. fig, ax = plt.figure(), plt.axes()
6. ax.plot(x,y)
7. ax.set(title="Plot", xlabel="x", ylabel="y")
```

a) Skapar ett stapeldiagram med talen 0 till 9 och deras kvadrater.

b) Skapar ett linjediagram över talen 0 till 9 och deras kvadrater, med titeln ”Plot” och axelrubrikerna ”x” och ”y”.

c) Skriver ut kvadraterna av talen 0 till 9 i konsolen.

d) Skapar ett linjediagram där y-värdena är talen 0 till 9 och x-värdena är deras kvadrater.

## 4. Fyll i rutan (2p)

Fyll i tomma rutan 

```py
ämnen = ["matte 2", "historia 1", "programmering 1"]
poäng = [50, 100, 100]

for ämne, poäng_ in _____________:
    print(f"{ämne}: {poäng_}p")
```

för att få programmet att skriva ut denna output

```text
matte 2: 50p
historia 1: 100p
programmering 1: 100p
```


## 5. Rita mönster (2p)

Vilken kod skriver ut följande mönster när n är 5?

Exempel när n = 5:
```
x x x x x 
x x x x 
x x x 
x x 
x 
```

a) 

```py
def monster(n):
    for i in range(n, 0, -1):
        print("x " * i)
```

b) 

```py
def monster(n):
    for i in range(1, n + 1):
        print("x " * i)
```

c)

```py
def monster(n):
    for i in range(n):
        print("x " * n)
```

d)

```py
def monster(n):
    for i in range(n):
        print("x")
```


## 6. Vad skrivs ut? (2p)

```py
text = "Python"
print(text[1:4])
```

a) Pyt

b) yth

c) ytho

d) Python

## 7. Vad skrivs ut? (2p)


```py
tal = [4, 7, 2, 9]
tal[1] = tal[1] + tal[2]
tal.append(tal[0])

print(tal)
```

a) [4, 7, 2, 9, 4]

b) [4, 9, 2, 9, 4]

c) [4, 9, 2, 9, 7]

d) [4, 9, 4, 9]

## 8. Vad skrivs ut? (2p)

```py
tal = [1, 4, 7, 10, 13]
resultat = [x for x in tal if x > 6]

print(resultat)
```

a) [1, 4, 7]

b) [7, 10, 13]

c) [4, 10]

d) [1, 4, 7, 10, 13]

## 9. Vad skrivs ut? (2p)

```py
morse = {
    "S": "...",
    "O": "---",
    "A": ".-"
}

kod = morse["S"] + morse["O"] + morse["S"]
print(kod)
```

a) ...---...

b) ---...---

c) ...-.-

d) SOS

## 10. Vad skrivs ut? (2p)

```py
try:
    tal = int("hej")
    print(tal)
except ValueError:
    print("Ogiltigt tal")
```

a) hej

b) 0

c) Ogiltigt tal

d) Programmet kraschar utan att skriva ut något
