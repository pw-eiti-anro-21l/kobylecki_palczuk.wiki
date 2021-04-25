# **Dokumentacja zadania 3 - kinematyka prosta**

Naszym zadaniem było napisać węzeł ros2 rozwiązujący zadanie kinematyki prostej. 

# **Pliki źródłowe:**

* _KDL_DKIN.py_
* _NONKDL_DKIN.py_

Pliki launch:

* _kdl_launch.py_
* _nonkdl_launch.py_
* _rviz_launch.py_

Pliki urdf:

* _bogson_fixed.urdf.xacro.xml_
* _bogson_move.urdf.xacro.xml_

Pliki z danymi:

* _DH.yaml_

# **Struktura programu:**

* _Dla NONKDL_DKIN_
![](https://i.imgur.com/SdyiUv0.png)

* _DLA NKDL_DKIN_
![](https://i.imgur.com/G5HXAV8.png)

# **Instrukcja obsługi:**

Najpierw budujemy projekt komendą:
`colcon build`

Odpalamy RViz-a poprzez komendę:
`ros2 launch lab3 rviz_launch.py`

Teraz trzeba wybrać jaką wersję chcemy uruchomić:

* Jeżeli NONDKL to wpisujemy komendę:
`ros2 launch lab3 nonkdl_launch.py`

* Jeżeli DKL to wpisujemy komendę:
`ros2 launch lab3 rviz_launch.py`