# Geliştirmeye başlamadan
* Bitbucket üzerinden create branch butonuna tıkla
* Branch type olarak feature veya bugfix seç
* Branch from olarak kodların en güncel bulunduğu yer olarak development seç
* Branch name olarak bugfix ise ilgili bug numarasını veya feature ise ilgili açıklamayı gir.
* Create branch butonuna tıkla
* Yeni branch oluşturulmuş oldu
# Bitbucket üzerinden locale Clone alma
* Bitbucket üzerinden sol panel de bulunan clone butonuna tıkla.
* http ile başlayan linki kopyala
* local bilgisayarda clone almak istediğin klasör üzerinde sağ tıkla ve açılan menüden Git Bash Here seç (Bu seçeneğin çıkması için Git kurulu olması gerekiyor)
* çıkan terminal de “git clone http://xyz.git “ yaz ve enter bas
* Bitbucket şifre soracaktır. Şifreyi girdikten sonra dosyaların ilgili klasöre indirildiğini göreceksiniz.
# Eclipse
* Eclipse aç
* Sağ en üst tarafta git butonu var ona tıkla
* Git repositories ekranı çıkacak oradan ilgili repository üzerine sağ tıkla
* Rebase seç
* Rebase ekranı çıkacak. Oradan development olarak arama yap ve development seç
* Git Staging tabına git
* Unstaged Changes bölümünde yapılan değişiklikleri kontrol et ve commit yapmak istediklerini seçerek Staged Changes kısmına sürükle bırak.
* Commit message kısmına commit ile ilgili açıklama gir
* Commit and push butonuta tıkla
* İlgili branch üzerinde değişiklikleri bitbucket üzerinde kontrol edebilirsiniz. 

# BitBucket
## Commit kontrolünü yapmak
* Yapılan commitleri kontrol etmek için sol tarafta bulunan panelden commit butonuna tıkla
* Orada commit yapılmış olan linke tıklarsanız, yapılan değişiklikleri görebilirsiniz.
## Branch den Development çıkılması için talep istemek
* Sol tarafta bulunan panelden pull requests butonuna tıkla
* Oradan sağ üstte bulunan Create Pull Request butonuna tıkla
* Gelen ekrandan Source olarak yeni çıkılmış olan branch seç, Destination olarak ise branch’den merge edilecek development seç.
* Continue tıkla
* Bu işlemi yapmasını istediğin kişileri ekle ve tamamla

