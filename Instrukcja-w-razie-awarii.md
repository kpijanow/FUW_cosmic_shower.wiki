Rozróżnione zostaną 2 rodzaje awarii:

1. awaria programu - ogólny rodzaj awarii związany ze złym funkcjonowaniem programu 
2.  awaria Raspberry - uszkodzenie Raspberry powodujące konieczność wymiany całego urządzenia lub przeinstalowania systemu

### Awaria programu
W razie stwiedzenia jakejkolwiek niepoprwności w działaniu programu w postaci np. braku widoczności okna programu na ekranie, zawieszenia się programu lub działania programu lecz bez widocznych zmian (wszystkie wykresy są puste) należy zrestartować urządzenie. Restart wykonać można poprzez odłączenie zasialaia od całego układu a następnie ponowne podłączenie.
###  Awaria Raspberry
Należy wymienić całe raspberry lub przeinstalować system. Po zainstalowaniu systemu (zalecany: Rasbian GNU/Linux 8.0) należy otworzyć terminal (CTRL + ALT + T) i wpisać kolejno:

`cd Desktop`

 `git clone https://github.com/kpijanow/FUW_cosmic_shower.git`

  `git checkout visuals`

  `cd FUW_cosmic_shower`

  `cp launcher.sh ../`

  `cd ..`

  `chmod +x launcher.sh`

Następnie do pliku `/home/pi/.config/lxsession/LXDE-pi/autostart` należy dodać linię:

`@/home/pi/Desktop/launcher.sh`

System powinien zawierać oprogramowanie:
 
*    Python 3
*   Matplotlib
*  NumPy
*  TkInter
