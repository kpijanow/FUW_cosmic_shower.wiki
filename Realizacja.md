## Rozwiązania konstrukcyjne

Każdy detektor jest połączony poprzez 15 m kable z kartą DAQ i potencjometrami regulującymi napięcie zasilające. Postulujemy rozmieszczenie detektorów w jednej lini, z modułem DAQ i potencjomentram na środku.
Rozważono kilka możliwości konstrukcji systemu monitorowania promieniowania kosmicznego:

1.   detekotry:
umieszczone na suficie podwieszanym, co minimalizuje ryzyko uszkodzenia scyntylatorów
2.  moduł DAQ i komputer: 

* pod sufitem w pobliżu detektorów - łatwy montaż, nie ma potrzeby przedłużania kabli, małe ryzyko uszkodzenia lub zaginięcia sprzętu, estetyczny układ;
* wyprowadzone do przezroczystego pudełka/gablotki znajdującego się w widocznym miejscu - możliwość obejrzenia większej części projektu przez odbiorców, konieczność przedłużenia połączeń między detektorami a płytką DAQ, konieczność przygotowania gablotki i zabezpieczenia jej przed niepowołanym otwieraniem.

3. monitor: 

* zawieszony na ścianie na wysokości wzroku
* ustawiony na lub w gablotce

![](https://www.overleaf.com/docs/13111987zvjpnzszkrsj/atts/71680573)

## Oprogramowanie
Oprogramowanie napisano w języku Python. Całość jest dostępna [tutaj](https://github.com/kpijanow/FUW\_cosmic\_shower) . Program zakłada na wejściu podłączenie płytki DAQ (do której z kolei podłączone są detektory) przez port USB. Zapewnia odczyt i analizę danych: wyznaczenie średniego strumienia mionów kosmicznych na minutę ze wszystkich cząstek wykrytych od momentu uruchomienia eksperymentu, strumień w w kolejnych minutach (do analizy zmian strumienia o określonych porach dnia), dla pęków mionowych, w wyniku których przynajmniej dwa detektory zarejestrowały cząstki, obliczenie kierunku lotu pęku. Obliczone wartości są graficznie prezentowane w postaci: wykresu strumienia z czasie, wielkości odpowiadającej średniemu strumieniowi, histogramu minimalnej średnicy pęku, histogramu kąta zenitalnego zarejestrowanych pęków oraz schematu detektorów, na którym dla pęków zaznaczone są detektory, które zarejestrowały miony natomiast na osi pionowej w postaci słupka zaznaczony jest czas przyjścia mionu. 
Na Rys.1 przedstawiono widok okna.
![Rys. 1.  Schemat graficznej prezentacji danych, gdzie 1) wykres strumienia mionów na minutę w funkcji czasu, 2) dane o programie oraz średni strumień cząstek zarejestrowanych od rozpoczęcia eksperymentu, 3) wykres  wektora kierunku pęku cząstek ze schematem detektorów odpowiedzialnych za jego wykrycie, 4) histogram kąta zenitalnego wykrytych pęków.](https://writelatex.s3.amazonaws.com/wjzmztfpwfdw/uploads/1324/21811447/1.png?X-Amz-Expires=14400&X-Amz-Date=20180618T100512Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180618/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=d9873f98daac67f3be4d99870605f15a135de00873bc454bce7eb631fbb7d1b8)
Rys. 1. Schemat graficznej prezentacji danych, gdzie 1) wykres strumienia mionów na minutę w funkcji czasu, 2) dane o programie oraz średni strumień cząstek zarejestrowanych od rozpoczęcia eksperymentu, 3) wykres  wektora kierunku pęku cząstek ze schematem detektorów odpowiedzialnych za jego wykrycie, 4) histogram kąta zenitalnego wykrytych pęków.

## Przewidywania
Strumień mionów kosmicznych (o energii powyżej 1 GeV/c) na poziomie morza wynosi 

<a href="https://www.codecogs.com/eqnedit.php?latex=1&space;cm$^{-2}$&space;min$^{-1}$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?1&space;cm$^{-2}$&space;min$^{-1}$" title="1 cm$^{-2}$ min$^{-1}$" /></a>,


co przewiduje się obserwować po uwzględnieniu efektywności detektorów oraz efektywności odczytywania danych z DAQ. Z rejestrowanych pęków mionów (koincydencji przynajmniej trzech detektorów) wyznaczony będzie kąt zenitalny <a href="https://www.codecogs.com/eqnedit.php?latex=$\theta$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\theta$" title="$\theta$" /></a> przychodzącego mionu, który na ziemi jest proporcjonalny do <a href="https://www.codecogs.com/eqnedit.php?latex=$cos^2&space;\theta$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$cos^2&space;\theta$" title="$cos^2 \theta$" /></a>. Po zarejestrowaniu odpowiedniej liczby przypadków spodziewamy się obserwować powyższą zależność. Średnia energia mionów kosmicznych na poziomie morza wynosi 

<a href="https://www.codecogs.com/eqnedit.php?latex=\bar{E}_{\mu}&space;\approx&space;4&space;\;&space;GeV" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\bar{E}_{\mu}&space;\approx&space;4&space;\;&space;GeV" title="\bar{E}_{\mu} \approx 4 \; GeV" /></a>

 ale mogą one mieć źródło w różnych energiach cząstek pierwotnych.

## Sprzęt

4 detektory dostarczone przez program QuarkNet zostały przetestowanie i skalibrowane. Napięcia zasilające ustawione na detektorach za pomocą potencjometrów:

*  detektor 1: 0.671 V
* detektor 2: 0.600 V
* detektor 3: 0.590 V
*  detektor 4: 0.620 V


pozostałe części:


*  4 15-metrowe kable zasilające do detektorów
*  4 15-metrowe kable BNC
*  kabel USB raspberry-DAQ
*  zasilacz 5V
*  potencjometry do kontroli napięcia zasilającego opakowane w skrzynkę
*  RaspberryPi z oprogramowaniem
*  monitor
*  kabel HDMI
*  przedłurzacz

