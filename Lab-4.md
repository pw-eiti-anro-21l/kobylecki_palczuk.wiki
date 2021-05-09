# **Dokumentacja zadania 4 - interpolacja ruchu**

Naszym zadaniem było przygotować dwa węzły - jint oraz oint, służące odpowiednio do interpolowania jointów robota użytego w poprzednich laboratoriach oraz interpolowania ruchu punktu w przestrzeni kartezjańskiej. W obu scenariuszach mieliśmy zastosować 2 rodzaje interpolacji, a nasz wybów padł na liniową (obowiązkowo) oraz spline (z tych, spośród których rzeczywiście mieliśmy wybór)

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
`ros2 launch lab4 rviz_launch.py`

Następnie należy wybrać, czy w drugiej karcie terminala uruchomić wersję z węzłem jint, czy też oint, używając odpowiednio komend:
* `ros2 launch lab4 jint_launch.py`
* `ros2 launch lab4 oint_launch.py`

Po uruchomieniu systemu można sterować wybranym układem w kolejnej karcie terminala za pomocą wybranej z następujących komend:
* dla jint - `ros2 service call /jint_control_srv lab4_srv/srv/JintControlSrv "{p1: _._, p2: _._, p3: _._, time: _._, meth: ______}"` (gdzie użytkownik powinien pod "_" podstawić swoje docelowe nastawy kolejnych stawów robota, czas oraz metodę interpolacji - linear/spline.)
* dla oint - `ros2 service call /oint_control_srv lab4_srv/srv/OintControlSrv "{xx: _._, yy: _._, zz: _._, roll: _._, pitch: _._, yaw: _._, time: _._, meth: ______}"` (gdzie użytkownik powinien pod "_" podstawić swoje docelowe współrzędne położenia i orientacji, czas oraz metodę interpolacji - linear/spline.)

# **Faza testów**
## **Jint**
Pozycja wyjściowa manipulatora

![](https://i.imgur.com/sMeDfTe.png)

Pozycja końcowa po uruchomieniu komendy `ros2 service call /jint_control_srv lab4_srv/srv/JintControlSrv "{p1: 1.0, p2: 1.0, p3: 1.0, time: 1.0, meth: ______}"` oraz upływie ustalonego czasu równego 10 sekund - metoda nie jest istotna w kwestii pozycji końcowej:

![](https://i.imgur.com/B7d6UiT.png)

## **Oint**
Pozycja wyjściowa wraz z monitorowaniem za pomocą komendy `ros2 topic echo /jint_control_srv`

![](https://i.imgur.com/SyHkyvX.png)

Pozycja końcowa po uruchomieniu komendy `ros2 service call /oint_control_srv lab4_srv/srv/OintControlSrv "{xx: 1.0, yy: 1.0, zz: 1.0, roll: 1.0, pitch: 1.0, yaw: 1.0, time: 1.0, meth: ______}"` oraz upływie ustalonego czasu równego 10 sekund - metoda nie jest istotna w kwestii pozycji końcowej:

![](https://i.imgur.com/Qk3dtp9.png)

## **Przebiegi pozycji jointa lub punktu**
Przebieg pozycji wybranego jointa/punktu w czasie (wszystkie przebiegi będą miały ten sam kształt, jedynie z ewentualną różnicą w skali zależnej od parametrów pozycji oraz czasu):
* linear

![](https://i.imgur.com/trbHcka.png)

* spline

![](https://i.imgur.com/PX5pqDK.png)
