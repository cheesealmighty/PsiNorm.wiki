Python bir çok platformda çalışabilen bir yazılım motorudur, fakat bir takım teknik sebeplerden ötürü, direkt MacOS/Linux uyumlu dağıtımımız bulunmamaktadır. 

Fakat isteyenler kaynak dosya üzerinden programı çalıştırabilirler. 

## BU YÖNTEM MAC OS X İÇİN ÇALIŞMAMAKTADIR.

1. Python 3.6.6'nın indirilmesi:
 [Bu adresten](https://www.python.org/downloads/release/python-366/) kendi bilgisayarınız ile uyumlu versiyonu indirip kurunuz. İlk kurulum ekranında, en altta "Add Python 3.6.6 to PATH" kutucuğunu işaretleyiniz:
![](https://docs.python.org/3/_images/win_installer.png)

---

2. PsiNorm için gerekli Python kütüphanelerinin indirilmesi.
Öncelikle, kendi işletim sisteminizin Command Prompt'unu açmanız gerekmektedir. 

Ardından, şu komutları sırayla giriniz.

`pip install configobj`

`pip install openpyxl`

`pip install configparser`

`pip install natsort`

---

3. PsiNorm kaynak dosyalarının indirilmesi:
 Bizim [releases](https://github.com/cheesealmighty/PsiNorm/releases) sayfamızdan "Latest release" olarak işaretlenmiş dosyaya ait source dosyasını indiriniz. 

![](https://puu.sh/BH76y/cf2c120c99.png)

İnen rar dosyasını bir yere çıkartınız. Ben burada Winrar kullanıyorum. 

![](https://puu.sh/BH7bT/59016ca6fa.png)

---

Burada "This goes to documents and settings" olarak işaretlenmiş olan klasörü açıp, içindeki dosyayı bilgisayarınızdaki Documents(Belgelerim) klasörüne koyunuz. 

![](https://puu.sh/BH7eo/97d0c9b55d.png)

---

İki üst klasördeki PsiNorm.py dosyası program dosyasıdır, isterseniz masaüstüne kısayol oluşturabilirsiniz. 

Programı çalıştırmadan önce, bu klasör içerisinde bulunan `ESSENTIALS.ini` dosyasını açıp, kendi `documents` klasörünüzün adresini buraya giriniz. 

![](https://puu.sh/BHNLL/48e7d12eb5.png)

Daha sonrasında `PsiNorm.py` dosyasını çalıştırdığınız zaman programın çalışması gerekir. 

![](https://puu.sh/BH7jw/a96b49a409.png)

---

Windows versiyonundaki destek malesef Linux için sağlanamamaktadır, kullanıcılar yaptıklarından kendileri sorumludurlar. 
