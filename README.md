CountUp
=======

Lekka wtyczka do MooTools 1.4, która płynnie „nakręca” liczby na stronie — od zera do zadanej wartości, z ładnym wyhamowaniem na końcu. Liczniki odwiedzin, statystyki w dashboardzie, sumy zebrane na zbiórce, rosnąca pula jackpota — wszystko, co ma przyciągnąć wzrok, wygląda lepiej, kiedy się rusza, a nie stoi w miejscu.

Wtyczka nie ma żadnych zależności poza MooTools Core, waży niecałe 2 KB i działa na zwykłym elemencie HTML. Formatuje liczby po polsku: spacja jako separator tysięcy, przecinek przed częścią dziesiętną, a do tego dowolny prefiks i sufiks — „zł”, „%”, „+”, cokolwiek potrzebujesz.

How to use
----------

	#HTML
	<span id="games">0</span>
	<span id="jackpot">0</span>

	#JS
	// najprostsza wersja
	$('games').countUp(3000, {suffix: '+', duration: 2000});

	// pełna kontrola
	var jackpot = new CountUp('jackpot', {
		from: 0,
		to: 125000.5,
		decimals: 2,
		suffix: ' zł',
		transition: 'expo:out'
	});
	jackpot.run();

Skąd pomysł
-----------

Wtyczka powstała przy przebudowie strony z recenzjami kasyn kryptowalutowych. Suche tabelki z liczbą gier, limitami i czasem wypłat nikogo nie zatrzymywały na dłużej, więc kluczowe wartości zamieniłem na animowane liczniki — i nagle ludzie zaczęli doczytywać sekcje do końca. Dobrze to widać tutaj: https://spincrypto.guide/pl/ — ponad 3000 gier, wpłaty i wypłaty w kryptowalutach, a liczby „wjeżdżają” w momencie, gdy blok pojawia się na ekranie.

Ten sam efekt sprawdza się wszędzie tam, gdzie liczba ma robić wrażenie: na landing page'ach, w raportach sprzedaży, w panelach administracyjnych czy na stronach fundacji pokazujących postęp zbiórki.

Dlaczego warto
--------------

* zero dodatkowych bibliotek — tylko MooTools Core 1.4.5
* dziedziczy po `Fx`, więc działają wszystkie znane przejścia i zdarzenia (`onComplete`, `onStart`)
* poprawne formatowanie liczb dziesiętnych i dużych kwot
* można animować w górę i w dół, np. odliczanie do końca promocji

Opcje
-----

Pełna lista opcji i metod: [Docs/CountUp.md](Docs/CountUp.md).

Licencja
--------

MIT — używaj śmiało, także komercyjnie.
