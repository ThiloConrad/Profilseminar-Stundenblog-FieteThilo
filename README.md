# Blog Fiete & Thilo
<details>
<summary> <h1>AUGUST</summary> 

* [24.08.2026](#stunde-vom-24082026)
* [25.08.2026](#stunde-vom-25082026)
* [31.08.2026](#stunde-vom-31082026)
  
</details>

<details>
<summary> <h1>SEPTEMBER</summary> 
  
  * [01.09.2026](#stunde-vom-01092026)
  * [07.09.2026](#stunde-vom-07092026)
  * [08.09.2026](#stunde-vom-08092026)
  * [14.09.2026](#stunde-vom-14092026)
  * [21.09.2026](#stunde-vom-21092026)
  * [22.09.2026](#stunde-vom-22092026)
  * [28.09.2026](#stunde-vom-28092026)
  * [29.09.2026](#stunde-vom-29092026)
</details>

<details>
<summary> <h1>OKTOBER</summary> 

* [05.10.2026](#stunde-vom-05102026)
* [06.10.2026](#stunde-vom-06102026)
* [26.10.2026](#stunde-vom-26102026)
* [27.10.2026](#stunde-vom-27102026)
</details>

<details>
<summary> <h1>NOVEMBER</summary> 

* [02.11.2026](#stunde-vom-02112026)
* [03.11.2026](#stunde-vom-03112026)
* [09.11.2026](#stunde-vom-09112026)
* [10.11.2026](#stunde-vom-10112026)
* [16.11.2026](#stunde-vom-16112026)
* [17.11.2026](#stunde-vom-17112026)
* [23.11.2026](#stunde-vom-23112026)
* [24.11.2026](#stunde-vom-24112026)
* [30.11.2026](#stunde-vom-30112026)
</details>
<details>
<summary> <h1>DEZEMBER</summary> 

* [07.12.2026](#stunde-vom-07122026)
* [14.12.2026](#stunde-vom-14122026)
* [15.12.2026](#stunde-vom-15122026)
</details>

# Stunde vom 24.08.2026
Wir haben den Blogpost erstellt und uns mit Markdown befasst. Wir haben erst überlegt ein Videospiel zu erstellen, diese Idee aber aufgrund der fehlenden Erfahrung verworfen.

# Stunde vom 25.08.2026
Wir haben weiter nach einer Idee gesucht. Wir haben erst überlegt einen Roboter zu bauen, der ein Legoturm baut. Diese Idee haben wir aufgrund der fehlenden Kraft und Präzisionsverhältnisse, unserer zur Verfügung stehenden Mittel, verworfen. Wir haben uns dazu entschieden einen Roboterarm zu bauen, der Becher aufeinander stapeln kann. 

# Stunde vom 31.08.2026
Wir haben Fiete als Contributor des Blogs hinzugefügt und nach einem Greifarm zum 3D drucken recherchiert, der mit unseren vorhergesehenen Motoren zusammenpasst. Viele Roboter verwenden leider andere Motoren, was die Auswahl enorm verringert. Wir haben noch keinen Roboter gefunden, der uns zufrieden gestellt hat.

# Stunde vom 01.09.2026
Wir haben weiter nach einem Roboterarm gesucht. Wir haben erst nach einem 3-Finger-Gripper gesucht. Diese Idee haben wir aber verworfen da für unser Ziel, Becher in einer Pyramide aufeinander zu stapeln, ein 2-Finger-Gripper besser passt. Wir haben uns für ein 3D-druckbares, [6-achsiges Roboterarmodel von Emre Kalem mit einem 2 Finger gripper](https://makerworld.com/de/models/1134925-robotic-arm-with-servo-arduino#profileId-1135927) entschieden. Für diesen fehlen uns aber noch ein 608er Kugellager, sowie zwei 6203er Kugellager. Den Roboterarm haben wir vor zuhause zu 3d-drucken. Wir haben uns überlegt jeweils einen Joystick zu benutzen, um 2 Servos zu steuern. Dafür haben wir uns im Internet zur Steuerung von Servos mit Joysticks informiert.

<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/c72d651e-7bcf-4ff2-8435-03c3684ee722" />
<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/8c1204e4-4524-4baa-985c-7d2888d6af57" />




# Stunde vom 07.09.2026
Wir haben uns dazu entschieden, die Idee mit dem 3D-gedruckten Roboterarm erstmal zu verschieben/ verwerfen und uns jetzt auf unser Proof of Concept zu konzentrieren. Dafür haben wir uns erstmal überlegt, welche Motoren wir brauchen, um den Rotoberarm zu bewegen und wie viele wir davon brauchen werden, damit der Roboterarm sich um 360 Grad drehen kann, zwei Gelenke hat, um überall im Umfeld, das für den Roboterarm in Reichweite liegt, den Greifen hin zu bewegen zu können. Außerdem muss der Roboterarm auch mit seinem Greifer greifen können, was uns zu dem Schluss führt hat, dass wir mindesten 4 Servos brauchen (einen für die 360 Grad Drehung, zwei für die beiden Gelenke und einen für den Greifer), für diese Motoren haben wir uns entschieden, da sie sich nach Winkeln drehen können. Leider müssen wir dadurch Abstriche bei der 360 Grad Drehung machen, weil sich die Servos nur um 180 Grad drehen können. Dadurch wird sich unser Roboterarm nur um 180 Grad drehen können, weitere Einschränkungen sollte es aber nicht geben. Während der Stunde haben wir uns außerdem die zur Verfügung stehenden Teile angeguckt und anschließend uns einen einfachen Plan für einen Stromkreis mit einem Mini Servo und einem Joystick überlegt und dieses dazu passende Bild gefunden:

<img width="480" height="476" alt="image" src="https://github.com/user-attachments/assets/da27caa0-13b9-4f53-8eeb-bb718bc5ad2b" />




# Stunde vom 08.09.2026
Wir haben den gezeichneten Stromkreis aus der letzten Stunde in die Realität umgesetzt und gezeigt, dass man einen Servo mit einem Joystick steuern kann. Dafür haben wir erst die den Arduino, den Servo, den Joystick und das Steckboard als Unterstützung wie in unserer Zeichnung zusammengebaut. Nach anfangs leichten Schwierigkeiten haben wir uns doch recht schnell hinein gefunden und konnten unser Konzept bestätigen. Anschließend haben wir nach einer Möglichkeit gesucht weitere Servos an den Kreis anzuschließen.
Foto vom Code und Stromkreis:

<img width="500" height="375" alt="Joystick_proof_of_concept Code Screenshot" src="https://github.com/user-attachments/assets/7909247d-d6dd-4475-b96d-9dc6c6b639d5" />




# Stunde vom 14.09.2026
In dieser Stunde wollten wir das erste Mal versuchen einen zweiten Servo an unseren Stromkreis anzuschließen, zusätzlich haben wir unseren Joystick mit einem doppelten Joystick ausgetauscht. Unser Plan war den gesamten Roboter mit diesen zwei Joystick zu steuern, leider hatte der doppelte Joystick Probleme deren Ursachen wir noch nicht beseitigen konnten, deswegen haben erstmal wieder unseren Joystick vom Anfang angeschlossen.
Mit unserem zweiten Servo hatten wir leider auch Probleme, da wir zwei Servos mit einem Joystick steuern wollen, indem wir die vier Richtungen, in die sich der Joystick Drehen kann für die links und rechts Rotation der beiden Motoren benutzen. Unser Problem ist gerade also, dass wenn man den Joystick nicht perfekt in eine Richtung drückt, sich die beiden Motoren einfach ein bisschen drehen.

# Stunde vom 15.09.2026
Wir haben weiter versucht zwei Servos mit einem Joystick zu steuern, zusätzlich wollten wir unsere Servos an dem PCA9685 16-Channel 12-Bit PWM Driver anschließen, um dadurch die Verkabelung zu vereinfachen. Um den PCA9685 16-Channel 12-Bit PWM Driver zu benutzen müssen wir unseren Code modifizieren, deswegen haben wir uns Beispiele für dazugehörigen Code angeschaut, um den Code zu verstehen und  ggf. Teile die wir brauchen zu übernehmen. Leider hatten wir ein paar Probleme den Code vollständig zu verstehen, das wird dann ein Ziel für die nächste Stunde sein.

# Stunde vom 21.09.2026
Heute haben wir das erste Mal den PCA9685 16-Channel 12-Bit PWM Driver angeschlossen, dafür haben wir eine Website gesucht die ein entsprechendes Bild zu dem Schaltkreis hat.
Diesen [Schaltkreis](https://learn.adafruit.com/16-channel-pwm-servo-driver?view=all) haben wir dazu gefunden:

<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/385a0633-d00e-4a39-aecc-b722b2903c61" /> <img width="500" height="375" alt="image" src="IMG_20260921_133431.jpg">

Außerdem haben wir uns Code für den PCA9685 16-Channel 12-Bit PWM Driver weiter angeschaut, unser Ziel für die nächsten Stunden wird also sein den PCA9685 16-Channel 12-Bit PWM Driver mit dem Rest zum funktionieren zu bringen. Damit das auch nächste Stunde alles funktionieren kann, haben wir uns zur Sicherheit nochmal angeschaut wie die Joysticks genau funktionieren. Die Joysticks funktionieren durch ein 1024 mal 1024 großes Feld, das in X-Achse und Y-Achse alle Zahlen von 0 bis 1023 als Signal geben kann, wenn der Joystick also unbenutzt ist befindet er sich auf der Koordinate (512;512) und gibt dementsprechend auch dieses Signal. Es ist also von höchster Relevant, zu beachten, dass der Startpunkt des Joysticks nicht bei (0;0) ist.

# Stunde vom 22.09.2026
In dieser Stunde haben wir alles angeschlossen, was wir letzte Stunde vorbereitet haben, was auch gut funktioniert hat. Ein Problem was wir dabei hatten war allerdings, dass das Kabel mit dem die Servos mit Strom versorgt werden sollten zu stark war, deswegen haben wir die erstmal an den restlichen Stromkreis angeschlossen. Wir haben den Code geändert, dass die Servos sich erstmal wieder bewegen, auch wenn wir jetzt das Servo Board benutzen.

# Stunde vom 28.09.2026
Wir haben uns weiter um die Überarbeitung des Codes für das Servo Board gekümmert. Dafür haben wir zuerst die minimale Frequenz und die maximale Frequenz des Servos auf dem Servo Board herausgefunden. Wir sind mit den Werten immer weiter runter/hoch gegangen, bis wir bei den Werten 100 als minimalen Wert und 550 als maximalen Wert herausgekommen sind. Anschließend haben wir angefangen den Code mit mehr Variablen zu strukturieren und den alten Code mit dem neuen Code zu ersetzen. 

# Stunde vom 29.09.2026
Wir haben die Servos vom restlichen Stromkreis getrennt, da der Arduino nur dazu ausgelegt ist die Servos zu steuern und nicht dazu sie auch noch mit Storm zu versorgen. Außerdem haben wir erneut den Code umgeschrieben, um in freundlicher für das Hinzufügen von neuen Teilen zu machen. Wir haben zum Beispiel die Variablen mit zahlen nummeriert, dass wir für weitere Joysticks und Servos unseren Teil nur kopieren und die Nummer dahinter ändern müssen.

<img width="500" height="375" alt="image" src="IMG_20260929_102650.jpg" /> 
<img width="500" height="375" alt="Nummerierte Variablen" src="https://github.com/user-attachments/assets/3e125635-6111-40c5-92c5-cf2a5a3f2036" />


# Stunde vom 05.10.2026
Heute haben wir einen zweiten Joystick angeschlossen. Dadurch ist ein Problem, das wir vorher auch schon hatten und noch nicht lösen konnten, noch präsenter geworden. Unser Kabelmanagement war unübersichtlich und unpraktisch, manche Kabel waren zu kurz und keine Kabel waren wirklich farblich aufeinander abgestimmt, z.B. waren die Kabel in den 5V Anschlüssen fast alle in verschiedenen Farben. Da wir bisher nur eine sehr begrenzte Anzahl an Kabel hatten und erst heute Zugang zu mehr Kabel bekommen haben, konnten wir erst heute unser schlechtes Kabelmanagement beheben.

<img width="500" height="375" alt="image" src="IMG_20261005_134622.jpg" />
<img width="500" height="375" alt="image" src="IMG_20261005_134708.jpg" />

# Stunde vom 06.10.2026
Wir haben heute in unserem Code den zweiten Joystick, sowie 2 weitere Servos angeschlossen. Dafür haben wir unsere Bekannte if-else Schleife kopiert und die Zahlen geändert und neue Variablen erstellt. Nach dem wir alle Delays von 50 auf 10 umgestellt haben, konnten wir alle Servos mit den Joysticks in einer flüssigen Bewegung steuern. Das letzte Problem, was wir bis zum Ende noch nicht lösen konnten war, dass wir die Servos am Anfang nicht auf einen Startwert bringen konnten, da der Code sonst nicht funktioniert. Ohne den Teil, wackeln die Servos am Anfang beim Anschließen manchmal, was bei einem Roboter nicht passieren darf.

if-else Schleifen:

<img width="472" height="513" alt="if-else Schleife 2 Joysticks, 4 Servos 1  Joystick" src="https://github.com/user-attachments/assets/3b0eae93-0d74-4825-94e4-c1d888199bd1" />
<img width="412" height="490" alt="if-else Schleife 2 Joysticks, 4 Servos 2  Joystick" src="https://github.com/user-attachments/assets/683e2ecc-322b-4874-80c5-77a0fcc472e2" />

Variablen:

<img width="342" height="135" alt="Beschriftete Variablen 2 Joysticks, 4 Servos" src="https://github.com/user-attachments/assets/09ebef8a-a9e8-4e06-9d24-34678215582b" />

Aufbau:

<img width="400" height="300" alt="neuer Stromkreis 2 Joysticks, 4 Servos" src="https://github.com/user-attachments/assets/812a1a08-ecfd-4d57-be71-a5e825497db8" />
<img width="300" height="400" alt="4 Servos Bild" src="https://github.com/user-attachments/assets/0af53e64-0197-4905-87aa-9f55ec6b1226" />

# Stunde vom 26.10.2026
Wir haben heute unseren Blog verbessert und nochmal weitere Fotos hinzugefügt.

# Stunde vom 27.10.2026
Wir haben uns darüber Gedanken gemacht welchen Roboterarm wir benutzen. Da unser Code jetzt funktioniert und die Servos sich richtig Drehen wäre der nächste Schritt die Servos an einen Roboterarm zu bauen. Wir haben uns fürs erste dazu entschieden, diesen schon aufgebauten Roboterarm zu benutzen:

<img width="400" height="450" alt ="image" src="IMG_20261027_101355.jpg"/>

Da wir es als wahrscheinlich hielten, dass unsere Servos sich manchen Stellen überdrehen könnten, haben wir uns erstmal Gedanken dazu gemacht, wie weit sich die Servos an welchen Stellen drehen dürfen und in welcher Abhängigkeit diese maximale Rotation eines Servos zu der Rotation anderer Servos steht. Der untere Servo 1 (für die Drehung) und der obere Servo 4 (für das Greifen) stehen in keiner Abhängigkeit zu anderen Servos, außerdem ist von dem Greifarmset vorgesehen, dass diese Servos sich auch maximal drehen können. Deswegen müssen wir für diese beiden Servos nichts am Code ändern. Unsere anderen beiden Servos 3 und 2 (für Bewegung nach Oben, Unten, Vorne und Hinten) stehen allerdings in einer bestimmten Abhängigkeit. Wir haben an dem Roboterarm durch manuelles Bewegen herausfinden könnten, dass der Servo 3, der primär für die Steuerung nach Oben und nach Unten zuständig ist, (Servo 3 ist primär für die Steuerung nach Oben/Unten zuständig und sekundär für die Steuerung Vorne/Hinten, bei dem Servo 2 ist dies andersherum) sich nur nie weiter als der Servo 2 drehen darf, also immer mindestens 10-20 Grad Abstand haben muss. Eine zusätzliche Bedingung ist, dass wenn Servo 3 (Oben, Unten) maximal zurückgedreht ist, sich der maximale Bewegungsradius von Servo 2 (Vorne, Hinten) beim Zurückdrehen etwa 20-30 Grad einschränkt => die jeweiligen Servos 2 und 3 dürfen sich nur maximal nach hinten drehen, wenn der jeweils andere etwa 20-30 Grad von seiner eigentlich maximalen Zurückdrehung entfernt ist.

# Stunde vom 02.11.2026
Alle Servos außer Servo 1 (Drehung) können sich nicht um volle 180 Grad drehen. Dies schränkt unseren Roboterarm nicht ein, kann ihn aber beschädigen wenn die Servos sich zu weit drehen. Da schon Servos in dem Roboterarm eingebaut sind, fest verschraubt sind und wir nicht wissen von welchem Winkel zu welchem Winkel sie sich drehen dürfen, haben wir versuch die Servos auszulesen, was aber bei diesen Servos nicht möglich ist. Zuerst hatten wir überlegt, ob wir die Servos nicht einfach herausschrauben. Diese Idee haben wir aber erstmal verworfen da wir Angst hatten den Roboterarm zu beschädigen.

# Stunde vom 03.11.2026

Heute haben wir den Code so geändert, dass wir für jeden Servo den Bewegungsradius einzeln einschränken können, um diese so anzupassen, dass wir Beschädigungen am Roboterarm verhindern.

# Stunde vom 09.11.2026
Heute haben wir nichts geschafft, weil wir Mathe geschrieben hatten und nicht mehr konnten :(

# Stunde vom 10.11.2026

Heute haben wir den Roboterarm in Teilen auseinandergebaut, um mit dem Code vom 03.11 die benötigten => maximalen Bewegungsradien herauszufinden und richtig einzustellen. Das Auseinanderbauen war nötig um den Roboterarm beim Ausprobieren nicht zu beschädigen.

Foto vom auseinandergebauten Roboterarm/ vor dem Auseinanderbauen (von unten):

<img width="400" height="450" alt ="image" src="IMG_20261110_102410.jpg"/> <img width="400" height="450" alt ="image" src="IMG_20261110_094630.jpg"/>

Außerdem haben wir den auf den Bildern zu sehenden Servo 4 (Greifen) ausgetauscht, da der nicht mehr funktioniert hat, dazu brauchten wir auch noch ein Verlängerungskabel, weil unser neuer Servo nur ein Kabel hat was zu kurz ist.

# Stunde vom 16.11.2026

Heute haben wir Fehler im Code behoben und versucht den Servo 4 (Greifen) und Servo 1 (Drehung) richtig einzustellen.

# Stunde vom 17.11.2026

Heute haben wir den Servo 4 (Greifen) so gecodet, dass der Greifer sich nicht vollständig zu drehen kann, damit nichts beschädigt wird. Für die Funktionalität des Greifers ist das egal, da beim Greifen der Greifer auch nie vollständig zu gedreht ist.
Der Servo 1 wurde richtig eingestellt und funktioniert jetzt auch. Jetzt können wir alle 4 Servos des Roboters einzeln steuern.
Außerdem haben wir angefangen den Code für das Verhältnis zwischen Servo 2 (Vorne/Hinten) und Servo 3 (Oben/Unten) zu schreiben, also wie weit sich welcher Servo drehen darf wenn der andere an einer bestimmten Position ist.

# Stunde vom 23.11.2026

Heute haben wir uns die If-Schleifen für die Servos überlegt, die verhindern, dass die Servos sich überdrehen. Wir haben uns dazu entschieden die Servos zu stoppen, wenn sie ihren Bewegungsradius überschreiten wollen. Dadurch kann man sie nur noch in eine Richtung steuern, bis sie wieder weit genug im Bereich sind, um sich in beide Richtungen zu bewegen. 

# Stunde vom 24.11.2026
Wir haben heute die Schleifen für die Servos 2 und 3 geschrieben. Hierbei kam das Problem auf, dass die zwei Servos Spiegelverkehrt angebracht. Fährt sich der Roboterarm aus geht der Positionswert des einen Servos hoch, während der Positionswert des anderen Servos runter geht.

# Stunde vom 30.11.2026
Wir haben weiter an einer Problemlösung gearbeitet sind dort aber nicht viel weiter gekommen. Außerdem haben wir an unserem Blog weiter gearbeitet.

# Stunde vom 07.12.2026
Wir haben heute an unserer Projektseite gearbeitet.

# Stunde vom 14.12.2026
Wir habe unsere Projektseite weiter verbessert, weitere Texte hinzugefügt und unseren block, sowie ein Video von unserem Roboterarm in Aktion verlinkt.

# Stunde vom 15.12.2026
Heute haben wir neue Ideen gesammelt um uns ein neues Ziel für die nächste Zeit setzen zu können. (Falls wir nächstes Halbjahr an dem Projekt weiterarbeiten)
Folgende Ideen haben wir bis jetzt: 1. Den Roboterarm benutzerfreundlicher machen. Unser Roboterarm ist zwar voll funktionstüchtig, allerdings ist es für einen theoretischen Benutzer, der sich nicht mit Roboterarm auskennt schwierig den ihn zu bedienen. Diese Schwierigkeit hat 2 Ursprünge, einmal ist unser Roboterarm nicht idiotensicher, zwar sind manche Servos so eingeschränkt, dass sie den Roboterarm nicht zerstören können, aber es gibt immer noch Wege die zur Beschädigung des Arms beitragen.
2. Der Roboterarm wird so gesteuert, dass 2 Joysticks jeweils 2 Servos steuern. Dadurch ist es zwar möglich den Arm ohne Einschränkungen zu bedienen, aber die Bedienung ist nicht intuitiv, das führt dazu das die Bedienung für einen Benutzer vor allem anfangs schwierig ist.
