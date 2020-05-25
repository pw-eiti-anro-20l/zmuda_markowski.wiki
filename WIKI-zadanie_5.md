# Pliki
Do poprawnego wykonania zostały utworzone następujące pliki:  
* `launch`/`move.launch` => plik uruchamiający potrzebne węzły oraz wizualizacje w rviz
* `launch`/`oint.launch` => plik uruchamiający węzeł oint oraz wizualizacje w rviz
* `scripts`/`ikin.py` => skrypt do obliczeń kinematyki odwrotnej, publikuje na bieżąco informacje czy robot jest w stanie osiągnąć zadaną pozycję
* `scripts`/`oint.py` => skrypt do obliczeń iterpolacji ruchu manipulatora metoda liniową oraz trapezową
* `scripts`/`ocmd.py` => skrypt do wyslania zadnych parametrów do węzła oint w celu wykonania obliczeń zadanej iterpolacji układu kartenzjańskiego

# Instrukcja uruchomienia
Do uruchomienia pobranego zadania z repozytorium potrzebne będą **3** terminale:
1. We wszystkich terminalach wykonać polecenia:
`cd catkin_ws` oraz `source devel/setup.bash`
2. W pierwszym terminalu wykonać polecenie: `roslaunch zad5 move.launch`
3. W oknie rviz kliknąć **File** następnie **Open Config** przejść do folderu z zadaniem 5 i wybrać plik **good.rviz** w celu załadowania konfiguracji rviz z modelem robota.
4. W drugim terminalu wykonać polecenie: `roslaunch zad5 oint.launch`. Pojawi sie dodatkowy komunikat, na którym będą wyświetlane komunikaty.
5. W trzecim terminalu wykonać polecenie: `rosservice call /<wybrany_serwis> nazwa_interpol x y z qx qy qz time`
Wybrane serwisy:
* ocmd_control_srv
* oint_control_srv
Wykorzystywane polecenia interpolacji:
* lin -> interpolacja liniowa
* square -> interpolacja kwadratowa
* elipse -> interpolacja eliptyczna

Przykładowe uruchomienie: `rosservice call /oint_control_srv lin 0.5 0.5 0.5 0.0 0.0 0.0 3.0 `, które uruchamia serwis oint interpolację liniową. 

**Należy pamiętać aby przy podawaniu parametrów nie podać wartości spoza zakresu pracy robota!!! Po Wporwadzeniu błędnych danych zostanie w konsoli wyświetlony odpowiedni błąd o braku możliwości osiągnięcia pozycji zadanej**

# Schemat
**Struktura systemu dla zad5**
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad5/schemat.png)
