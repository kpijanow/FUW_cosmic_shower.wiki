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


## Oprogramowanie
Oprogramowanie napisano w języku Python. Całość jest dostępna [tutaj](https://github.com/kpijanow/FUW\_cosmic\_shower) . Program zakłada na wejściu podłączenie płytki DAQ (do której z kolei podłączone są detektory) przez port USB. Zapewnia odczyt i analizę danych: wyznaczenie średniego strumienia mionów kosmicznych na minutę ze wszystkich cząstek wykrytych od momentu uruchomienia eksperymentu, strumień w w kolejnych minutach (do analizy zmian strumienia o określonych porach dnia), dla pęków mionowych, w wyniku których przynajmniej dwa detektory zarejestrowały cząstki, obliczenie kierunku lotu pęku. Obliczone wartości są graficznie prezentowane w postaci: wykresu strumienia z czasie, wielkości odpowiadającej średniemu strumieniowi, histogramu minimalnej średnicy pęku, histogramu kąta zenitalnego zarejestrowanych pęków oraz schematu detektorów, na którym dla pęków zaznaczone są detektory, które zarejestrowały miony natomiast na osi pionowej w postaci słupka zaznaczony jest czas przyjścia mionu. 
Na Rys.1 przedstawiono widok okna.
![Rys. 1.  Schemat graficznej prezentacji danych, gdzie 1) wykres strumienia mionów na minutę w funkcji czasu, 2) dane o programie oraz średni strumień cząstek zarejestrowanych od rozpoczęcia eksperymentu, 3) wykres  wektora kierunku pęku cząstek ze schematem detektorów odpowiedzialnych za jego wykrycie, 4) histogram kąta zenitalnego wykrytych pęków.](https://writelatex.s3.amazonaws.com/wjzmztfpwfdw/uploads/1328/21811654/1.png?X-Amz-Expires=14400&X-Amz-Date=20180616T082309Z&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJF667VKUK4OW3LCA/20180616/us-east-1/s3/aws4_request&X-Amz-SignedHeaders=host&X-Amz-Signature=82ea6bb3b87d6c6bd0e9b0eb3b90c6a1c391178739a4999123876edaf92e63d1)
Rys. 1. Schemat graficznej prezentacji danych, gdzie 1) wykres strumienia mionów na minutę w funkcji czasu, 2) dane o programie oraz średni strumień cząstek zarejestrowanych od rozpoczęcia eksperymentu, 3) wykres  wektora kierunku pęku cząstek ze schematem detektorów odpowiedzialnych za jego wykrycie, 4) histogram kąta zenitalnego wykrytych pęków.