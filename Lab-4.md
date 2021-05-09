# **Dokumentacja zadania 4 - interpolacja ruchu**

**TODO OPIS**

# **Pliki źródłowe:**

* _jint.py_
* _oint.py_

Pliki launch:

* _jint_launch.py_
* _oint_launch.py_
* _rviz_launch.py_

Pliki urdf:

* _bogson_move.urdf.xacro.xml_ - dla robota z poprzednich laboratoriów

Pliki z danymi:

* _DH.yaml_ - dla robota z poprzednich laboratoriów

# **Struktura programu:**

* _Dla jint_

* _Dla oint_

# **Instrukcja obsługi:**

Najpierw budujemy projekt komendą:
`colcon build`

Uruchamiamy RViz-a poprzez komendę:
`ros2 launch lab4 kdl_launch.py`

Następnie należy wybrać, czy w drugiej karcie terminala uruchomić wersję z węzłem jint, czy też oint, używając odpowiednio komend:
* `ros2 launch lab4 jint_launch.py`
* `ros2 launch lab4 oint_launch.py`

Po uruchomieniu systemu można sterować wybranym układem w kolejnej karcie terminala za pomocą wybranej z następujących komend:
* dla jint - `ros2 service call /jint_control_srv lab4_srv/srv/JintControlSrv "{p1: _._, p2: _._, p3: _._, time: _._, meth: ______}"` (gdzie użytkownik powinien pod "_" podstawić swoje docelowe współrzędne, czas oraz metodę interpolacji.