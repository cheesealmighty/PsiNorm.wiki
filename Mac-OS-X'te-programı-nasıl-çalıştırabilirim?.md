Python bir çok platformda çalışabilen bir yazılım motorudur, fakat bir takım teknik sebeplerden ötürü, direkt MacOS/Linux uyumlu dağıtımımız bulunmamaktadır.

Fakat isteyenler kaynak dosya üzerinden programı çalıştırabilirler.

---

1. Anaconda'nın indirilmesi

Normal bir Python 3.6.6+ dağıtımı üzerinden de yürütülebilecek olmakla beraber, kullanıcılara kolaylık olması nedeniyle bilimsel bir dağıtım olan Anaconda'yı öneririz. 

Bu [adresten](https://www.anaconda.com/download/#macos) indirip lütfen kurunuz.

![](https://puu.sh/BHO13/63b751cb86.png)

---

2. Gerekli kütüphanelerin indirilmesi

Anaconda Navigator yazılımını çalıştırdığınızda, bu şekilde bir ekran ile karşılaşacaksınız. `Environment` sekmesine tıklayınız.

![](https://puu.sh/BHO6x/1df1083435.png)

---

Daha sonrasında öncelikle `Installed`'a tıklayıp, oradan `All`'u seçiniz.

![](https://puu.sh/BHOaR/791502c097.png)

---

Daha sonra arama çubuğuna, 
 * `configobj` 
yazıp, çıkan kutucuğa tıklayınız.

![](https://puu.sh/BHOe8/fbbbf53944.png)

---

 * `natsort`
yazıp, çıkan kutucuğa tıklayınız.

![](https://puu.sh/BHOjz/2bf15a579a.png)

---

Değişiklikleri kaydetmek için, sağ altta bulunan `Apply` butonuna basınız.

![](https://puu.sh/BHOkO/a1b921b190.png)

---

Lütfen işlemin bitmesini bekleyiniz.

![](https://puu.sh/BHOlt/699294ca50.png)

---

İşlem bittikten sonra, ekranda yeni çıkan `Apply` butonuna basınız ve işlemin bitmesini bekleyiniz.

![](https://puu.sh/BHOn6/a77de4fd72.png)

---

![](https://puu.sh/BHOr1/26c891b978.png)


Bu tamamlandıktan sonra, kütüphaneleriniz kurulmuştur. `Anaconda Navigator`'u kapatabilirsiniz.

---

3. PsiNorm kaynak dosyalarının indirilmesi:

 Bizim [releases](https://github.com/cheesealmighty/PsiNorm/releases) sayfamızdan "Latest release" olarak işaretlenmiş dosyaya ait source dosyasını indiriniz. 

![](https://puu.sh/BH76y/cf2c120c99.png)

İnen rar dosyasını program dosyalarını koymak istediğiniz yere çıkartınız. Ben burada Winrar kullanıyorum. 

![](https://puu.sh/BH7bT/59016ca6fa.png)

---

4. Dosyaların kaydedileceği klasörün ayarlanması

 Burada "This goes to documents and settings" olarak işaretlenmiş olan klasörü açıp, içindeki dosyayı bilgisayarınızdaki Documents(Belgelerim) klasörüne koyunuz. 

![](https://puu.sh/BH7eo/97d0c9b55d.png)


 Daha sonra program dosyalarını yerleştirdiğiniz klasöre geri dönüp, bu klasör içerisinde bulunan `ESSENTIALS.ini` dosyasını açıp, kendi `documents` klasörünüzün adresini buraya giriniz. Başka bir klasöre koydu iseniz, lütfen o klasörün adresini giriniz.

![](https://puu.sh/BHOH9/818b12b3d2.png)


---

5. Yazılımın çalıştırılması

 Anaconda ile beraber gelen Spyder programını ister `Anaconda Navigator` üzerinden, ister kendi kısayolundan çalıştırınız. 

 Karşınıza gelen ekranda, sol üstte `File`'a tıklayıp, oradan `Open`'a tıklayınız.

![](https://puu.sh/BHOKm/5aebe90aac.png)

---

 Açılan ekranda programı yerleştirdiğiniz klasörü bulup, oradan `PsiNorm.py`'e tıklayıp, sonra da sağ altta `Open`'a basınız.

![](https://puu.sh/BHOSe/313ab9082f.png)

---

Daha sonrasında ekranın üst ortasında bulunan `Run` butonuna basarak programı çalıştırabilirsiniz.

![](https://puu.sh/BHOTx/f18c0c1d79.png)


---

Windows versiyonundaki destek malesef MacOS için sağlanamamaktadır, kullanıcılar yaptıklarından kendileri sorumludurlar.