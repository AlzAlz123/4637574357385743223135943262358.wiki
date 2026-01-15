### 📜 Normal hesaplama:

<details>
<summary>🔢 Basit Hesap Makinesi</summary>

Bazı kullanışlı değişkenlere sahip sezgisel bir hesap makinesi. Değişken listesini görmek için `/calc variables` komutunu çalıştır.

<details>
<summary>Desteklenen Operatörler</summary>

| **Sembol(ler)** | **Sözdizimi** | **İşlem** |
|:--:|:--:|:--:|
| + | a+b | Toplama |
| – | a–b | Çıkarma |
| * , × , ∙ | a*b | Çarpma |
| / , : , ÷ | a/b | Bölme |
| ^ | a^b | Üs alma |
| ! | n! | Faktöriyel |
| # | a#b | Modulo |
| % | x% | Yüzde |
| ^^ | a^^b | Tetrasyon |
| √ | √x | KareköK |
| ∛ | ∛x | Küpkök |
| ∜ | ∜x | Dördüncü kök |

> CalcMod, [bu tabloda](https://docs.google.com/spreadsheets/d/1L3jCFO6ZiUymXbRJKOJIWGpcOQjfvU3TpCcFPeUJDNA/edit?usp=sharing) listelenen daha gelişmiş fonksiyonlar ve değişkenler de içerir.
</details>

> Kullanım: ```/calc <işlem>```

</details>

<details>
<summary>📦 Depolama Araçları</summary>

Saatteki eşya miktarı verildiğinde *(ifadeler desteklenir)*, zamanında ayıklamak için gereken minimum eşya ayırıcı sayısını döndürür.  
Birden fazla hopper hızına sahip ayırıcılar için ek giriş ve istiflenemeyen eşyalar için Allay tabanlı ayrı bir komut içerir.

> Kullanım: ```/calc storage <saattekiEsya>```  
> Kullanım: ```/calc storage <hopperHiziKati> <esyaSayisi>```  
> Kullanım: ```/calc allaystorage <saattekiEsya>```
</details>

<details>
<summary>🛠️ Craft Araçları</summary>

Bir tariften üretilecek miktar verildiğinde *(ifadeler desteklenir)*, bu miktarı üretmek için gereken tüm eşyaları listeler.

**<font color=#55ff55>(CalcMod 1.3.2+)</font>** Opsiyonel derinlik (depth) argümanı, tarif üzerinde kaç seviye özyinelemeli craft yapılacağını belirtir. Varsayılan değer 1’dir.

**<font color=#FF0000>(Minecraft 1.21.3+)</font>** Minecraft’ın craft sistemi güncellemeleri nedeniyle, CalcMod’un craft komutu artık tek oyunculu modda yalnızca kullanıcının tarif kitabında kilidi açılmış tarifleri kullanabilir.

> Kullanım: ```/calc craft <eşya> <miktar>```  
> Kullanım: ```/calc craft <eşya> <derinlik> <miktar>```
</details>

<details>
<summary>🌐 Portal Bağlantı Koordinatları</summary>

Bir blok konumu verildiğinde, karşı boyuttaki (dimension) eşleşen koordinatları döndürür. Koordinat verilmezse oyuncunun mevcut konumu kullanılır.

> Kullanım: ```/calc nether <x> <y> <z>```  
> Kullanım: ```/calc overworld <x> <y> <z>```
</details>

<details>
<summary>🌾 Farm Hız Hesaplayıcı</summary>

Belirli bir eşya miktarı ve saniye cinsinden çalışma süresi verildiğinde *(ifadeler desteklenir)*, saatte üretilen eşya miktarını döndürür.

> Kullanım: ```/calc rates <esyaSayisi> <saniye>```
</details>

<details>
<summary>🎲 Rastgele Sayı Üret</summary>

Minimum ve/veya maksimum değer verildiğinde, bu değerler arasında (dahil) rastgele bir sayı üretir.  
Sadece maksimum değer girilirse, 0 ile maksimum arasında bir sayı seçilir.

> Kullanım: ```/calc random <max>```  
> Kullanım: ```/calc random minmax <min> <max>```
</details>

<details>
<summary>💪 Comparator Güç Seviyesi Bulucu</summary>

Bir konteyner ve istenen comparator güç seviyesi verildiğinde *(ifadeler desteklenir)*, bu güce ulaşmak için gereken eşya sayısını döndürür.

> Kullanım: ```/calc signaltoitems <konteyner> <gucSeviyesi>```
</details>

<details>
<summary>🐷 Piglin Takas Araçları</summary>

Belirli bir eşyadan istenen miktarı elde etmek için gereken ortalama altın külçesi sayısını *(togold)*  
veya belirli sayıda altın külçesiyle elde edilecek ortalama eşya miktarını *(toitem)* hesaplar.

> Kullanım: ```/calc barter togold <esyaSayisi> <esya>```  
> Kullanım: ```/calc barter toitem <altinMiktari> <esya>```
</details>

<details>
<summary>🧭 Mesafe Hesaplayıcı</summary>

İki blok konumu verildiğinde aralarındaki mesafeyi hesaplar.  
Tek konum girilirse oyuncunun konumu kullanılır.  
3D modu, yükseklik (y koordinatı) farkını da hesaba katar.

> Kullanım: ```/calc dist <x1> <y1> <z1>```  
> Kullanım: ```/calc dist <x1> <y1> <z1> <x2> <y2> <z2>```  
> Kullanım: ```/calc dist 3d <x1> <y1> <z1>```  
> Kullanım: ```/calc dist 3d <x1> <y1> <z1> <x2> <y2> <z2>```
</details>

### ➡️ Dönüştürücüler:

<details>
<summary>🧰 Shulker Kutuları ↔ Eşyalar</summary>

Tam dolu shulker kutularının bir miktarı *(ifadeler kullanılabilir)* verildiğinde, içerdikleri eşya sayısını döndürür veya tam tersini yapar.

> Kullanım: ```/calc itemtosb <numberOfItems>```  
> Kullanım: ```/calc sbtoitem <numberOfSbs>```
</details>

<details>
<summary>📚 Eşyalar ↔ Stack’ler:</summary>

Stack miktarı *(ifadeler kullanılabilir)* verildiğinde, bu stack’lerdeki eşya sayısını döndürür veya tam tersini yapar.

> Kullanım: ```/calc itemtostack <numberOfItems>```  
> Kullanım: ```/calc stacktoitem <numberOfStacks>```
</details>

<details>
<summary>⏱️ Saniye → Hopper Saati Eşyaları</summary>

Saniye cinsinden bir süre *(ifadeler kullanılabilir)* verildiğinde, bu süreyi elde etmek için bir hopper saatine konulması gereken eşya sayısını döndürür.  
*[hoppertimer.net](https://hoppertimer.net/) sitesindeki formül ve hopper saati kullanılır.*

![Hopper clock](https://i.postimg.cc/pVg9W6Gw/final.png)
> Kullanım: ```/calc secondstohopperclock <seconds>```
</details>

<details>
<summary>🔁 Saniye → Repeater Gecikmesi</summary>

Saniye cinsinden bir süre *(ifadeler kullanılabilir)* verildiğinde, bu süreyi elde etmek için gereken repeater sayısını ve gecikmelerini döndürür.

> Kullanım: ```/calc secondstorepeater <seconds>```
</details>  

