CountUp
=======

Lekka wtyczka do MooTools 1.4, która płynnie animuje liczby na stronie: liczniki, statystyki, sumy wygranych czy pule jackpotów. Bez zależności poza MooTools Core.

How to use
----------

	#HTML
	<span id="games">0</span>

	#JS
	$('games').countUp(3000, {suffix: '+', duration: 2000});

	var jackpot = new CountUp('jackpot', {from: 0, to: 125000.5, decimals: 2, suffix: ' zł'});
	jackpot.run();

Przykład z życia
----------------

Wtyczkę napisałem przy okazji porządkowania strony z recenzjami kasyn kryptowalutowych — tam liczniki pokazują liczbę gier i szybkość wypłat, np. w opisie [SpinCrypto](https://spincrypto.guide/pl/). Ten sam efekt dobrze sprawdza się w dashboardach i landing page'ach.

Opcje
-----

Pełna lista opcji: [Docs/CountUp.md](Docs/CountUp.md).

Licencja
--------

MIT
