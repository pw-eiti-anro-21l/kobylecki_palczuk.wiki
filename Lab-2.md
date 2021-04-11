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

# **Instrukcja obsługi:**

aby włączyć wizualizację należy użyć komendy budującej pakiety:

`colcon build --symlink-install --select-packages lab2`

a następnie uruchomić program uruchomieniowy do wizualizacji komendą:

`ros2 launch lab2 rviz_launch.py`

Następnie aby uruchomić robota w wersji statycznej, nieruchomej należy wpisać komendę:

`ros2 launch lab2 wezel2_launch.py`

W już wcześniej otwartym programie RViz powinien pokazać się nieruchomy robot. Natomiast aby uruchomić ruchomy model robota należy najpierw wyłączyć komendę proces wywołany ostatnią komendą, tzn:

`ros2 launch lab2 wezel2_launch.py`

Można to zrobić kombinacją klawiszy `Ctrl + C` W tej konsoli należny wpisać komendę:

`ros2 launch lab2 joint_launch.py`

Teraz w programie RViz powinien pokazać się ruszający się robot. Aby wszystko wyłączyć należny wyłączyć wszystkie procesy uruchomione wcześniej. 