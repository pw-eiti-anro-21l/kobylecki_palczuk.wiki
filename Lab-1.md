# **Dokumentacja zadania 1 - wprowadzenie do ROS 2**

Węzeł komunikacyjny używa biblioteki 'curtsies' w celu pobierania wejścia z klawiatury. Komunikacja z wizualizacją odbywa się poprzez zależność Publisher - Subscriber. Publisher w tym węźle publikuje wiadomości w temacie '/turtle1/cmd_vel'.

# **Pliki źródłowe:**

Najważniejszym plikiem jest 'wezel1.py', który jest węzłem komunikacyjnym, a zarazem sterującym żółwiem w wizualizacji. 

Zawiera on klasę będącą węzłem sterującym o nazwie 'KeyboardControls'. Posiada ona, jak i cały węzeł, dostępne parametry, które definiują, którymi klawiszami steruje się żółwiem wewnątrz wizualizacji turtlesim. Parametry te posiadają samo-tłumaczące się nazwy (`up`, `down`, `left`, `right` oraz `stop`). Parametr `stop` odpowiada za przerwanie aktualnie wykonywanej czynności.

Drugim napisanym przez nas plikiem jest plik launch.py, służący do uruchamiania węzłów wezel1 oraz turtlesim_node jednocześnie, aby użytkownik nie był zmuszony do ręcznego uruchamiania każdego węzła z osobna.

# **Instrukcja obsługi:**

Należny posiadać zainstalowanego ROSa 2 i pakiet 'colcon' oraz bibliotekę 'curtsies'.

Aby zbudować projekt należy w terminalu, który jest zsourcowany do ROSa, wpisać komendę w folderze nadrzędnym względem folderu kobylecki_palczuk:

`colcon build --packages-select paka`

Następnie należy przenieść plik launch.py z folderu `kobylecki_palczuk` do nowoutworzonego folderu `install/paka/share/paka`.

Aby uruchomić węzeł komunikacyjny, jak i węzeł z wizualizacją poprzez plik launch, należy wpisać (będąc nadal w tym samym folderze):

`ros2 launch paka launch.py`.

Klawisze służące do sterowania wizualizacją można zmienić zmieniając parametry węzła sterowania poprzez wpisanie komendy:

`ros2 param set /keyboard_controls <nazwa parametru> <wartość parametru>`

natomiast żeby zapoznać się z nazwami parametrów wystarczy uruchomić komendę:

`ros2 param list`.

Sterowanie odbywa się poprzez wciskanie przycisków w terminalu w którym uruchomiony jest węzeł komunikacyjny. Poruszanie przewidziane jest tak, aby żółw sam się zatrzymał po 1 sekundzie bez otrzymywania nowej komendy ruchu, chyba, że zostanie przyciśnięty przycisk przypisany parametrowi `stop`. Wówczas żółw przerwie aktualnie wykonywaną czynność i zatrzyma się w oczekiwaniu na nowe polecenie. Przyciśnięcie guziku nieprzypisanego żadnemu parametrowi wyłączy węzeł (turtlesim pozostanie jednak aktywny). Aby wyłączyć wszystkie węzły należy wcisnąć kombinację klawiszy 'Ctrl' + 'C' w terminalu, w którym jest uruchomiony ten węzeł. 