Terorista zasifroval jeho PIN(cislo) k telefonu a poslal E(PIN) = PIN^e mod n. 
*  **Kontrolni otazka**: Co je verejny klic? [[Odpověď 1|Odpověď 1]]

1. Předpokládejme, že zašifrování zprávy je dané pouze funkcí E(m)=m^3. 
>  **Otázka 1**: Jak bude vypadat dešifrování?  [[Odpověď 2|Odpověď 2]]
Odpověď: Půjde o třetí odmocninu, tj. funkci D(t)=t^(1/3).

2. Zkuste si spočítat hodnoty 2^i mod 11 pro dostatečně mnoho hodnot i. 
>  **Otázka 2**: Můžete to provést, aniž byste počítali 2^i?  [[Odpověď 3|Odpověď 3]]

3. Spočítejte hodnoty m^i mod 11 pro co nejvíce různých dvojic m,i. Snažte se objevit strukturu a zformulovat, co platí. Můžete přitom využít vizualizaci v Sage.  [[Pozorování 1|Pozorování 1]]

4. Vypočítejte zpaměti hodnoty 2^12 mod 11, 3^13 mod 11 a 5^1230 mod 11.
>  **Otázka š**: Jaký trik se dá použít? [[Odpověď 4|Odpověď 4]]


5. Uveďte několik různých x,y takových, že 2^x = 1 mod 11 a 3^y = 3 mod 11.
Odpověď: Vyhoví libovolné x dělitelné 10 a y dávající zbytek 1 mod 10.

6. Najděte 1/3 mod 10, tj. takové číslo x, že 3*x = 1 mod 10.
Odpověď: 7.

7. Používáme-li šifrovací funkci E(m)=m^3 mod 11, jak bude vypadat dešifrování?
Odpověď: Půjde o třetí odmocninu mod 11, tj. funkci D(t)=t^(1/3 mod 10) mod 11=t^7 mod 11.

8. Zkuste úlohy 2,3,4,5 řešit pro jiná prvočísla p, než 11, a snažte se zformulovat obecný závěr.
Odpověď: Pro libovolné prvočíslo p a všechna m platí m^p = m mod p, takže délka cyklu je vždy dělitel p-1.

9. Zkuste v úloze 7 nahradit exponent 3 obecným e a 11 obecným prvočíslem p. Kdy bude možné provést dešifrování a jak?
Odpověď: Dešifrovací funkce bude D(t)=t^d mod p, kde d=1/e mod p-1. Hodnota 1/e mod p-1 však bude existovat právě tehdy, když budou čísla e a p-1 nesoudělná.

10. Zkuste úlohy 8,9 řešit pro součin dvou prvočísel p,q namísto jednoho.
Odpověď: Výsledek úlohy 8 platí pro p i q současně, proto bude délka cyklu dělitelem (p-1)(q-1). Dešifrovací funkce proto může být D(t)=t^d mod p*q, kde d=1/e mod (p-1)(q-1).

11. Jste tajný agent a veřejný RSA klíč vašeho kolegy je (n = 1000000016000000063, e = 5). Zašifrujte pro něj zprávu m=100000000.
Odpověď: 193000001008000

12. Neznámý agent vašemu kolegovi z úlohy 11 také poslal zprávu, kterou se vám podařilo zachytit. Její zašifrovaná podoba je 574522659928957821. Podaří se vám šifru prolomit a zjistit, co se děje?
Nápověda: Dané n je blízko druhé mocnině celého čísla.
Odpověď: Díky tomu, že je modulus součinem dvou blízkých prvočísel, musí obě tato prvočísla být blízko k jeho odmocnině. Můžeme ho proto rozložit na součin 1000000007*1000000009. Pak už jen spočítáme d=1/5 mod (1000000006*1000000008)=600000008400000029 a najdeme původní zprávu 574522659928957821^d mod n = 1234567.

13. Pokuste se stejným trikem jako v úloze 12 rozložit následující RSA moduly: 12345678901210987654321, 1606938044258990275541962095018440670204223489743830006169103, 32317006071311007300714876688669951960444102669715484032130345427524655138867890893197201411522913463688717960921898019494119559150490921095088152386448283120630877367300996091750197750389652106796057638384067568276792218642619756161838094338476170470581645852036305042887575891541065808607552399123930385831836629839931604913217189678592433570595407204979975197471265575262159281392120754939673496694769217137019932616744005961351912588355903082072668035686677658498973949178916826070183694275197585406793551975206643412017773626759006299241727738775594205159882555660007770314370476543983057729710165883222009486123.
Odpověď: 11195538763*1102732004467, 1267650600228229401496703206393*1267650600228229401496703206471, 179769313486231590772930519078902473361797697894230657273430081157732675805500963132708477322407536021120113879871393357658789768814416622492847430639474124377767893424865485276302219601246094119453082952085005768838150682342462881473913110540827237163350510684586298239947245938479716304835356329624224137859*179769313486231590772930519078902473361797697894230657273430081157732675805500963132708477322407536021120113879871393357658789768814416622492847430639474124377767893424865485276302219601246094119453082952085005768838150682342462881473913110540827237163350510684586298239947245938479716304835356329624224138297.

14. Pokuste se rozložit RSA moduly z následující množiny:
Nápověda: Dané moduly mají něco společného.
Odpověď:
 


