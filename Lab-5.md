# **Dokumentacja zadania 5 - interpolacja ruchu**

Naszym zadaniem było przygotować węzeł ikin odpowiadający za odwrotną kinematykę dla systemu z poprzednich laboratoriów.

# **Pliki źródłowe:**

* _ikin.py_
* _oint.py_

Pliki launch:

* _ikin_launch.py_
* _oint_launch.py_
* _rviz_launch.py_

# **Struktura programu:**


# **Instrukcja obsługi:**

Najpierw budujemy projekt komendą:
`colcon build`

Uruchamiamy RViz-a poprzez komendę:
`ros2 launch lab5 rviz_launch.py`

Następnie należy uruchomić komendy z węzłem ikin oraz oint, używając odpowiednio komend:
* `ros2 launch lab5 ikin_launch.py`
* `ros2 launch lab5 oint_launch.py`

Po uruchomieniu systemu można sterować końcówką układu w kolejnej karcie terminala za pomocą następującej komendy:
* `ros2 service call /oint_control_srv lab5_srv/srv/OintControlSrv "{aa: _._, bb: _._, zz: _._, time: _._, meth: ______, shape: ______}"` (gdzie użytkownik powinien pod "_" podstawić swoje docelowe współrzędne położenia i orientacji, czas oraz metodę interpolacji - linear/spline.)