# 25 Unloading: extragerea pieselor injectate

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Cadru din simulare](images/overview.png)

După deschiderea matriței, brațul cu ventuze apucă piesa, o scoate printre coloane, se rotește 90° și o lasă pe placa înclinată, de unde ajunge la bandă.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-25-unloading/releases/download/film-1/25-unloading.mp4)**, înregistrat din simularea interactivă.

![Vederi](images/views.png)

## Date principale

| Mărime | Valoare |
|---|---|
| Avansul brațului | 100 mm |
| Ridicarea | ±22° |
| Rotirea | 90°, cu pinion la raport 2:1 |
| Masa modelului | aprox. 4922 kg, 33 de corpuri |

Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.

## Ce s-a verificat

- Poziția de pornire: fără suprapuneri între piese (verificare exactă a nucleului CAD).
- 5 poziții ale ciclului, fără suprapuneri (verificare rapidă, făcută înainte ca placa de ghidare să fie prelungită; poziția de pornire a fost reverificată exact după aceea).
- Ciclul a rulat complet în simularea fizică.

Vidul este ilustrat. Banda nu pornește, iar piesa rămâne la baza plăcii. Injecția și închiderea matriței nu sunt simulate.

Nu s-au verificat rezistența, sudurile, șuruburile, ancorarea, vibrațiile, debitul de aer și toate combinațiile de mișcări.

## Pericole nerezolvate în model

- **Matrița se poate închide peste braț sau peste mână.** Este nevoie de semnal „braț afară” legat sigur la mașina de injecție și de îngrădire.
- **Interblocare obligatorie:** brațul se rotește numai ridicat, altfel lovește coloanele.
- **Matriță și piese fierbinți.** Piesa poate cădea la pierderea vidului.

## Fișiere

- `unloading.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
