Dokumentacja do zadania 1.

**1) launch/turtle.launch**
Plik zawierający instrukcje do uruchamiania węzłów wykorzystywanych w systemie 

**2) scripts/talker.py** 
Program do sterowania żółwiem przy pomocy klawiatury. Program zapewnia sterowanie za pomocą następujących przycisków (ładowanych z serwera parametru _roscore_): w - do przodu; s - do tyłu; a - w lewo; d - w prawo
* **Do poprawnego działania programu talker.py wymagana jest instalacja modułu [curtsies](https://pypi.org/project/curtsies/) odpowiedzialnego za obsługę klawiatury.**

**3) Uruchomienie**
1. I terminal: 
* `$ roscore`
2. II terminal: 
* `$ cd catkin_ws`  
* `$ source devel/setup.bash`
* `$ roslaunch zad1 turlte.launch `

4) Schemat sturktury systemu
![Schemat](https://github.com/pw-eiti-anro-20l/zmuda_markowski/blob/master/zad1/turtle_talker.svg)
W pliku _turtle.launch_ utworzono grupę _sim_, w skład której wchodzą dwa węzły: talker oraz turtle1. W pierwszym węźle utworzono publisher, który wykorzystując temat _cmd_vel_ wysyła dane do węzła _turtle1_ dotyczące zmiany położenia żółwia w zależności od wciśniętego klawisza. 