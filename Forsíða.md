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