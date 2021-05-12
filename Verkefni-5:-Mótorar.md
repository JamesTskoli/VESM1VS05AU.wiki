5.1
---
1. **Spurning:**  "Hver er munurinn á rafhlöðu og rafþétti?"

- Rafhlaða heldur hleðslu í lengri tíma og með efnahvarfi(chemical raction). 
Rafþéttir heldur hleðslu með rafsviði(electric field), þau halda ekki lengi í hleðsluna en þau losa mun meiri orku með miklu meiri tíðni.

5.2
---
Sweep: https://youtu.be/DPo78qYnlD8

Potentiometer: https://youtu.be/HD6oPCSIas8

1. **Spurning:**  "Afhverju er heppilegt að nota rafþéttir með servo motor?"

- Servo motorin getur gert villu ef það er keyrt beint frá arduino-inu, servoinn er að nota mikla orku, sérstaklega m0ikið í einu við ræsingu þessi orka getur haft arduinoið endurræst sig þegar undir svona mikið álag. 
Þá með því að nota rafþéttirinn getur heldur það orku í sér og við notkun og ræsingu á servo motorinn grípur það í orku frá þéttinum og arduino báðum, mun minna álag þegar þéttirinn er til staðar.


2. **Spurning:** "Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?"

- 90 gráður


3. **Spurning:** "Í Controlling Servo with Potentiometer er map fallið notað. Útskýrðu hvernig fallið virkar og hvað allar (5) inntaksbreyturnar þýða."

-
     ---   int angle = map(reading, 0, 1023, 0, 180);   ---

- setningafræði:     map(value, fromLow, fromHigh, toLow, toHigh)

- map() = endurstillir númer frá einu talnabili yfir í öðru talnabili, integer stærfræði.

- value = númerið til að "mappa"/kortleggja

- fromLow =neðri mörk núverandi gildi

- fromHigh =hærri mörk núverandi gildi

- toLow =neðri mörk á markmiðs gildi

- toHigh =hærri mörk á markmiðis gildi


5.3
---
1. **Spurning:** "Hvernig er skrefamótor ólíkur hefðbundnum DC mótor?"

- Skref: starfar á open loop, er ekki með brush (svo hafa ekki vandarmálin sem koma með því), hreyfist með vönduðum skref/þrepum, getur haldið stöðu sína þegar slökkt er á ánn þess að sleppa hleðslu, getur stýrt staðsetningu rotors,

- Dc: starfar á closed loop, geta verið brush eða brushless, hreyfist stanslaust og mun hraðar, getur ekki stýrt staðsetningu rotor,


- Dc er hentugt fyrir consistant, efficient, output 
Skref með hvernig það starfar er hentugt fyrir nákvæmni og stjórn

- Dc er mun eldri uppfinning og hefur þróast síðan 1830, það er talið að efficiency af dc hefur verið optimized til um 85%.

- Skref er ekki ætlað fyrir stöðuga notkun, það fer að hitna vel mikið eftir mikla stanslausa notkun. Tog(torque) krafturinn minnkar þvímum hraðar skrefmotorinn fer, en það er ekki afhverju maður notar skref fyrir hvort sem er.

2. **Spurning:**  "Í myndbandinu er talað um að skrefamótorar séu t.d. notaðir í 3d prentara, nefndu tvö önnur dæmi þar sem skrefamótorar nýtast betur en aðrar gerðir mótora."
- Skrefmotor er hentugt fyrir verkefni sem þarf nákvæma staðsetjun, endurtekningu, lágan hraða, sterkt tog til að halda.
Vélfærafræði, Prentara, Öryggismyndarvélar.


5.4
---

Accelstepper og kóðinn:

<img src=https://github.com/JamesTskoli/VESM1VS05AU/blob/main/Accel.jpg width="750" height="400">

<img src=https://github.com/JamesTskoli/VESM1VS05AU/blob/main/code.jpg width="750" height="400">





Tengingar:

<img src=https://github.com/JamesTskoli/VESM1VS05AU/blob/main/Setup.jpg width="750" height="400">





28BYJ-48 Stepper Motor og ULN2003 Driver að starfa:


https://youtu.be/E_ECrYGxMCo (unlisted myndband)


Kóðar fyrir verklegt
---

[Sweep](https://github.com/JamesTskoli/VESM1VS05AU/blob/main/Sweepcode)

[Potentiometer](https://github.com/JamesTskoli/VESM1VS05AU/blob/main/Potentiometercode)

[Accelstepper](https://github.com/JamesTskoli/VESM1VS05AU/blob/main/Accelsteppercode)
