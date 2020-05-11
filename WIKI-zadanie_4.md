# Pliki
Do poprawnego wykonania zostały utworzone następujące pliki:  
* `launch`/`jint.launch` => plik uruchamiający węzeł jint oraz wizualizacje w rviz
* `launch`/`oint.launch` => plik uruchamiający węzeł oint oraz wizualizacje w rviz
* `scripts`/`jint.py` => skrypt do obliczeń iterpolacji ruchu manipulatora metoda liniową oraz trapezową, tworzy wezeł komunikacyjny i publikuje informacje na temat obliczonych przemieszczeń  
* `scripts`/`oint.py` => skrypt do obliczeń iterpolacji ruchu manipulatora metoda liniową oraz trapezową, tworzy wezeł komunikacyjny i publikuje informacje na temat obliczonych przemieszczeń 
* `scripts`/`jcmd.py` => skrypt do wyslania zadnych parametrów do węzła jint w celu wykonania obliczeń zadanej iterpolacji manipulatora
* `scripts`/`ocmd.py` => skrypt do wyslania zadnych parametrów do węzła oint w celu wykonania obliczeń zadanej iterpolacji układu kartenzjańskiego

# Instrukcja uruchomienia
Do uruchomienia pobranego zadania z repozytorium potrzebne będą **3** terminale z:
1. Wykonać polecenie `roscore`.
Następnie wersja a) dla jint oraz wersja b) dla oint:
2. a) Uruchomienie węzła jint oraz rviz `roslaunch zad4 jint.launch`
3. a) W oknie rviz kliknąć **File** następnie **Open Config** przejść do folderu z zadaniem 4 i wybrać plik **good.rviz** w celu załadowania konfiguracji rviz z modelem robota.
4. a) `rosrun zad4 scripts/jcmd.py j1 j2 j3 time style` w celu uruchomienia kontrolera z parametrami do wykonania ruchu po obliczeniu interpolacji. Przykładowe uruchomienie: `rosrun zad4 scripts/jcmd.py 0.2 0.5 0 3.0 complex`, które uruchamia kontroler dla interpolacji złożonej. 
2. b) Uruchomienie węzła oint oraz rviz `roslaunch zad4 oint.launch`
3. b) `rosrun zad4 scripts/ocmd.py x y z qx qy qz time style` w celu uruchomienia kontrolera z parametrami do wykonania interpolacji dowolnego układu.
Przykładowe uruchomienie: `rosrun zad4 scripts/ocmd.py 0.2 0.5 0 0.2 0.1 0.0 3.0 complex`, które uruchamia kontroler dla interpolacji złożonej.
**Należy pamiętać aby przy podawaniu parametrów nie podać wartości spoza zakresu pracy robota!!! Po Wporwadzeniu błędnych danych zostanie w konsoli wyświetlony odpowiedni błąd i przerwana komunikacja**

# Schematy
1. Struktura systemu dla węzła jint
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad4/jint_graph.png)

2. Struktura systemu dla węzła oint
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad4/oint_graph.bmp)