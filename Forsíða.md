## 3.1 LCD (5%) ekki virkarnir

## 3.2 DC motor og Transistors (5%)
1. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?
### Svar: Vafningin og tengingin er öðruvísi og hann virkar ekki eins. Í stað þess að snúa stanslaust sníst hann í smáum skrefum sem gerir hann mikið nákvæmari í snúningum.
2. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
### Svar: Þeir eru mikið ómerkilegir að mínu mati. Til þess að vera virktur er notað t.d. arduino og hann er með gír mótora. Flestir Servo mótorar eru með takmarkaðann snúning en þeir eru líkir Stepper í nákvæmninni.
3. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?
### Svar: Þú svissar bara tenginuni
4. Hvað gerir transistor?
### Svar: hálfleiðaratæki sem er oftast notaður til að auka eða skipta rafboðum.
5. Hver er munurinn á NPN og PNP transistorum?
### Svar: Í Npn transistor eru flreiri frumeindir en holur en í PNP er fleiri holur en frumeindir

Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
### Svar: Hann gefur svona öldu púlsa (hef ekki hugmynd hvernig ég á að orða þetta) en það gerir það að verkum að þú getur gefið in gildi frá 0 upp í 255 sem lætur púlsinn vera lengir eða styttri.

Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?
### Svar: Transistorinn minkar aðeins strauminn sem kemur frá mótorinum, ef það væri ekki gert gæti það skemmt arduinoið, diodinn er til þess að beyna strauminum í eina átt, viðnámið er til þess auðvitað minka strauminn sem er að koma sem annars gæti verið of mikill og skemmt búnaðinn.

Finn ekki hlutina í þetta í mínum poka :(

## 3.3 DC motor og H-Bridge (5%)
Búinn í Tinkercad en er ekki með þennan DC mótor í pokanum mínum

### Útskýring á kóða
Hann er settur þannig upp að þegar pin1 valuið kemur inn í digitalwriteið (HIGH eða LOW) og er notað ! sem þíðir not þannig að það lætur reverse fallið vera öfugt (HIGH = LOW, LOW = HIGH) þannig að pin2 er alltaf öfugur við pin1

### Útskýra pinnana tvo á L293D
Það er í rauninni hægt að stýra tvem mótorum með þessu chippi. Í þessu verkefnið er bara notað einn helminginn til þess að stýra. +V 8 mótorinn veitir orku til mótoranna og +V 16 fyrir rökfræðina. Ef þú ert að nota stærri mótora er þetta ekki nothæft.

###Brushed DC Motor: 
Það er mótor sem tekur inn einhvað volt oftast 6V og er tengdur í ground. Inn í honum er vafin kopar í kringum segla sem að þegar er sett inn rafmagn myndar segulsvið sem snýr seglinum. En til þess að vora bara með svona tvær tengi línur (6V og ground) er notaðir burstar sem snerta rétt svo einhvera kopar stöng sem er tengd við vafningin sem flitur þar með rafmagnið á réttan stað. Gallin við þetta er að burtarnir eyðast smám saman og það geta komið raf blossar

###Brushless DC motor.
Hann er mikið flóknari en Brushed mótor. Þar er 3 vírar. Það eru fleiri spólur(vafningar) í honum en hann virkar eins. Það myndast segulsvið þegar rafmagni er hleypt inn á spólurnar. Í myndbandinu er 12 spólur sem fá inn á sig rafmagn í gegnum 3 víra. Spólurnar eru allar tengdar saman og eru með 2 transistora sem eru tengdir í V og ground og getur maður stjórnað hvar rafmagnið ver inná spólurnar. Í brushless motor eru enginn bursti svo að þeir endast mikið mikið lengur og það myndast ekki blossar eða einhvað slíkt.

###Stepper motor
Þeir eru allt öðruvísi. Þeir snúast ekki frjálst heldur í litlum nákvæmum skrefum sem gerir það að verkum að það er létt að gera nákvæma snúninga og í alskonar verkefnum. Þeir virka eins með segulsvið og spólur en inn í þeim er tannhjól sem gerir að að verkum að hann hreyfist í skrefum.
