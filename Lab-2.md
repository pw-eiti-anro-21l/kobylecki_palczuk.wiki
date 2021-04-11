# **Dokumentacja zadania 2 - modelowanie i wizualizacja manipulatora**

Naszym zadaniem było przygotować nieruchomy i ruchomy model robota w postaci pojedynczego ramienia, odpowiednich plików uruchomieniowych oraz węzłów sterujących robotem.

# **Pliki źródłowe:**

Pliki urdf:
* _bogson_fixed.urdf.xacro.xml_
* _bogson_move.urdf.xacro.xml_

Pliki roslaunch:
* _rviz_launch.py_
* _wezel2_launch.py_
* _joint_launch.py_

Pliki z danymi:
* _DH.yaml_

# **Struktura programu:**

* _dla uruchomionej części statycznej robota_
![](https://i.imgur.com/v3wz37a.png)

* _dla uruchomionej części mobilnej robota_
![](https://i.imgur.com/J1JR9r3.png)

# **Instrukcja obsługi:**

Aby uruchomić wizualizację należy użyć komendy budującej pakiet lab2:

`colcon build --symlink-install --select-packages lab2`

a następnie aktywować program uruchomieniowy służący do wizualizacji komendą:

`ros2 launch lab2 rviz_launch.py`

Następnie aby uruchomić robota w wersji statycznej, nieruchomej należy wpisać komendę:

`ros2 launch lab2 wezel2_launch.py`

W już wcześniej otwartym programie Rviz powinien pokazać się nieruchomy robot. Natomiast, aby uruchomić ruchomy model robota, należy najpierw wyłączyć proces wywołany ostatnią komendą, tzn:

`ros2 launch lab2 wezel2_launch.py`

Można to zrobić kombinacją klawiszy `Ctrl + C` Następnie należy wpisać komendę:

`ros2 launch lab2 joint_launch.py`

Teraz w programie RViz powinien pokazać się ruszający się robot. Aby wszystko wyłączyć należy wymusić zamknięcie wszystkich procesów uruchomionych wcześniej.