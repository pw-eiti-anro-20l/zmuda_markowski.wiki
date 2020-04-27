# Pliki 
* `launch`/`kdl.launch` => plik uruchamiający węzeł KDL_DKIN
* `launch`/`kdl_and_nonkdl.launch` => plik uruchamiający węzeł KDL_DKIN i NONKDL_DKIN
* `launch`/`move.launch` => programy do uruchomienia robota z ruchomymi stawami
* `launch`/`nonkdl.launch` => plik uruchamiający węzeł NONKDL_DKIN
* `scripts`/`kdl.py` => skrypt do rozwiązywania prostej kinematyki manipulatora metodą analityczną z wykorzystaniem KDL
* `scripts`/`nonkdl.py` => skrypt do rozwiązywania prostej kinematyki manipulatora metodą analityczną bez użycia KDL
* `urdf`/`move.urdf` => wizualizacja robota z ruchomymi stawami
* `dh.json` => parametry robota w notacji DH
* `limit.json` => plik z ograniczeniami kinematyki 

# Schematy
1. Dla KDL_DKIN
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad3/kdl_graph.bmp)

2. Dla NONKDL_DKIN
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad3/nonkdl_graph.bmp)

3. Dla KDL_DKIN i NONKDL_DKIN
![](https://raw.githubusercontent.com/pw-eiti-anro-20l/zmuda_markowski/master/zad3/graph_kdl_and_nonkdl.bmp)

# Instrukcja uruchomienia
1. Przed pierwszym uruchomieniem należy sprawdzić, czy w projekcie znajduje się plik `urdf_val.yaml`. Jeśli taki plik nie występuje to konieczne jest uruchomienie pliku `convert_dh.py`.
2. `roslaunch lab3 kdl.launch model:=urdf/move.urdf` => Dla KDL_DKIN
3. `roslaunch lab3 nonkdl.launch model:=urdf/move.urdf` => Dla NONKDL_DKIN
4. `roslaunch lab3 kdl_and_nonkdl.launch model:=urdf/move.urdf` => Dla KDL_DKIN i NONKDL_DKIN

### Efekt końcowy widoczny poniżej po dodaniu w rviz, poprzez File -> Open Config i w oknie, które się pojawi wybrać plik o nazwię `good.rviz`
![](https://github.com/pw-eiti-anro-20l/zmuda_markowski/blob/master/zad3/good.png)