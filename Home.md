# **Dokumentacja zadania 1 - wprowadzenie do ROS 2**

### [Dokumentacja Lab 1](https://github.com/pw-eiti-anro-21l/kobylecki_palczuk/wiki/Lab-1)

Węzeł komunikacyjny używa biblioteki 'curtsies'. Komunikacja z wizualizacją odbywa się poprzez zależność Publisher - Subscriber. Publisher w tym węźle publikuje wiadomości w temacie '/turtle1/cmd_vel'.

# **Pliki źródłowe:**

Najważniejszym plikiem jest 'wezel1.py', który jest węzłem komunikacyjnym i sterującym, żółwiem w wizualizacji. 

Zawiera on klasę będącą węzłem sterującym o nazwie 'KeyboardControls'. Posiada ona, jak i cały węzeł dostępne parametry które definiują którymi klawiszami się steruje żółwiem w wizualizacji. Parametry te posiadają samo-tłumaczące się nazwy.

# **Instrukcja obsługi:**

Należny mieć zainstalowanego ros-a 2 i pakiet 'colcon' oraz 'curtsies'.

aby zbudować projekt należy w terminalu który jest zsourcowany do ros-a wpisać komendę:

'colcon build paka wezel1'

natomiast żeby uruchomić węzeł komunikacyjny jak i węzeł z wizualizacją poprzez plik uruchomieniowy należy wpisać:

'ros2 launch paka launch.py'

klawisze służące do sterowania wizualizacją można zmienić zmieniając parametry węzła sterowania poprzez wpisanie komendy:

'ros2 param set /keyboard_controls <nazwa parametru> <wartość parametru>'

natomiast żeby zapoznać się z nazwami parametrów wystarczy uruchomić komendę:

'rod2 param list'

Sterowanie odbywa się poprzez wciskanie przycisków w terminalu w którym uruchomiony jest węzeł komunikacyjny. Poruszanie przewidziane jest tak, aby żółw sam się zatrzymał po 1 sekundzie bez otrzymywania nowej komendy ruchu. Aby wyłączyć węzeł należy wcisnąć kombinację klawiszy 'Ctrl' + 'C' w terminalu w którym jest uruchomiony ten węzeł. 