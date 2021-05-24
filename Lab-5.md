# **Dokumentacja zadania 5 - interpolacja ruchu**

Naszym zadaniem było przygotować węzeł ikin odpowiadający za odwrotną kinematykę dla systemu z poprzednich laboratoriów.

# **Pliki źródłowe:**

* _ikin.py_
* _oint.py_

Pliki launch:

* _ikin_oint_launch.py_
* _rviz_launch.py_

# **Struktura programu:**
![](https://i.imgur.com/O57LKZ8.png)

# **Instrukcja obsługi:**

Najpierw budujemy projekt komendą:
`colcon build`

Uruchamiamy RViz-a poprzez komendę:

`ros2 launch lab5 rviz_launch.py`

Następnie należy uruchomić komendy z węzłem ikin oraz oint, używając komendy:

`ros2 launch lab5 ikin_oint_launch.py`

Po uruchomieniu systemu można sterować końcówką układu w kolejnej karcie terminala za pomocą następującej komendy:

`ros2 run lab5 ocmd`, po wpisaniu której można system czeka na parametry prostokąta lub elipsy

Aby zamiast prostokąta lub elipsy zadać jeden punkt docelowy, należy wpisać komendę:

`ros2 service call /oint_control_srv lab5_srv/srv/OintControlSrv "{xx: _, yy: _, zz: _, time: _, meth: _}"`, gdzie pod __ należy podstawić wybrane wartości

# **Marker:**

### Demonstracja:

![](https://media.discordapp.net/attachments/634479654245236736/846313956900339722/190360375_2532857213690333_2518513969296475085_n.png)

# **Wyprowadzenie kątów:**

### Ostatnie 2 człony ramienia:

![wyprowadzenie1](https://cdn.discordapp.com/attachments/634479654245236736/846327550526750730/20210524_120050.JPG)

### Gamma (oznaczona jako theta w kodzie) (dl = length):

![wyprowadzenie2](https://cdn.discordapp.com/attachments/634479654245236736/846327549758799882/20210524_120116.JPG)

### Wzory:

![wyprowadzenie3](https://cdn.discordapp.com/attachments/634479654245236736/846327550892179486/20210524_120208.JPG)