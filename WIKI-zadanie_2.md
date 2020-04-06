Dokumentacja do zadania 2. 

**1) launch: move.launch and state.launch** =>programy do uruchomienia robota z ruchomymi i zablokowanymi stawami

**2) script: convert_dh.py** =>program do przeliczania parametrów znajdujących się w **dh.json** i zapisania ich w pliku **urdf_val.yaml** 

**3) urdf: move.urdf i state.urdf** =>wizualizacja robota z ruchomymi i zablokowanymi stawami

**4) dh.json** =>parametry robota w notacji DH

**5) urdf_val.yaml** =>w pliku znajdują się przeliczone parametry DH dla URDF

**6) Uruchomienie**
I terminal
* `$ source /opt/ros/melodic/setup.bash`
* `$ cd ~/catkin_ws/`
* `$ source devel/setup.bash`
* `$ roscore`

II terminal: 
* `$ source /opt/ros/melodic/setup.bash`
* `$ cd ~/catkin_ws/`
* `$ source devel/setup.bash`
* `$ roscd zad2`
* `$ cd scripts`
* `$ python convert_dh.py`
* `$ roslaunch zad2 move.launch model:=urdf/move.urdf`

