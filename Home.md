1. Předpokládejme, že zašifrování zprávy je dané pouze funkcí E(m)=m^3. \
 Jak bude vypadat dešifrování? \
[[Odpověď 1|Odpověď 1]]

2. Zkuste si spočítat hodnoty 2^i mod 11 pro dostatečně mnoho hodnot i. \
 Můžete to provést, aniž byste počítali 2^i?  \
[[Odpověď 2|Odpověď 2]]

3. Spočítejte hodnoty m^i mod 11 pro co nejvíce různých dvojic m,i. \
Snažte se objevit strukturu a zformulovat, co platí. Můžete přitom využít vizualizaci v Sage.  \
[[Odpověď 3|Odpověď 3]]

4. Vypočítejte zpaměti hodnoty 2^12 mod 11, 3^13 mod 11 a 5^1230 mod 11. \
Jaký trik se dá použít? \
[[Odpověď 4|Odpověď 4]]


5. Uveďte několik různých x,y takových, že 2^x = 1 mod 11 a 3^y = 3 mod 11. \
[[Odpověď 5|Odpověď 5]]

6. Najděte 1/3 mod 10, tj. takové číslo x, že 3*x = 1 mod 10. \
[[Odpověď 6|Odpověď 6]]

7. Používáme-li šifrovací funkci E(m)=m^3 mod 11, jak bude vypadat dešifrování? \
[[Odpověď 7|Odpověď 7]]

8. Zkuste úlohy 2,3,4,5 řešit pro jiná prvočísla p, než 11, a snažte se zformulovat obecný závěr. \
[[Odpověď 8|Odpověď 8]]

9. Zkuste v úloze 7 nahradit exponent 3 obecným e a 11 obecným prvočíslem p. \
 Kdy bude možné provést dešifrování a jak? \
[[Odpověď 9|Odpověď 9]]

10. Zkuste úlohy 8,9 řešit pro součin dvou prvočísel p,q namísto jednoho. \
[[Odpověď 10|Odpověď 10]]


11. Jste tajný agent a veřejný RSA klíč vašeho kolegy je (n = 1000000016000000063, e = 5). \
 Zašifrujte pro něj zprávu m=100000000. \
[[Odpověď 11|Odpověď 11]]

12. Neznámý agent vašemu kolegovi z úlohy 11 také poslal zprávu, kterou se vám podařilo zachytit. \
Její zašifrovaná podoba je 574522659928957821. Podaří se vám šifru prolomit a zjistit, co se děje? \
Nápověda: Dané n je blízko druhé mocnině celého čísla. \
[[Odpověď 12|Odpověď 12]]

13. Pokuste se stejným trikem jako v úloze 12 rozložit následující RSA moduly: 12345678901210987654321, 1606938044258990275541962095018440670204223489743830006169103, 32317006071311007300714876688669951960444102669715484032130345427524655138867890893197201411522913463688717960921898019494119559150490921095088152386448283120630877367300996091750197750389652106796057638384067568276792218642619756161838094338476170470581645852036305042887575891541065808607552399123930385831836629839931604913217189678592433570595407204979975197471265575262159281392120754939673496694769217137019932616744005961351912588355903082072668035686677658498973949178916826070183694275197585406793551975206643412017773626759006299241727738775594205159882555660007770314370476543983057729710165883222009486123. \
[[Odpověď 13|Odpověď 13]]

14. Pokuste se rozložit RSA moduly množiny: \
pubkey_dataset.json z hlavni stranky \
Nápověda: Dané moduly mají něco společného.

15. Skuste zmenit Honzuv hlasovaci listek a sfalsovat jeho elektronicky podpis. \
**Jan_ticket.txt** - Honzuv ticket \
**Jan_pub.pem** - Honzuv verejni klic \
**Realni privat RSA.ipynb** - jak skonstruovat realni RSA privatni klic. \
**readme.txt** - jak se podepisuje a overuje podpis. \
Honzuv verejni klic mozno zlomit pomoci postupu z 14.




