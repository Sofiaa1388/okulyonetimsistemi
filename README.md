# okulyonetimsistemi
open class Person(
    private var ad: String,
    private var soyad: String
) {

    // Encapsulation: bilgilere kontrollü erişim
    fun getAd(): String {
        return ad
    }

    fun getSoyad(): String {
        return soyad
    }

    // Polymorphism için açık (open) metot
    open fun bilgiYazdir() {
        println("Ad: $ad, Soyad: $soyad")
    }
}

// Ogrenci sınıfı (Person'dan türetilmiştir)
class Ogrenci(
    ad: String,
    soyad: String,
    private var ogrenciNo: Int
) : Person(ad, soyad) {

    // Öğrenciye özel metot
    fun dersCalis() {
        println("${getAd()} ders çalışıyor.")
    }

    // Polymorphism: bilgiYazdir metodu override edildi
    override fun bilgiYazdir() {
        println("Öğrenci Adı: ${getAd()}, Soyadı: ${getSoyad()}, No: $ogrenciNo")
    }
}

// Ogretmen sınıfı (Person'dan türetilmiştir)
class Ogretmen(
    ad: String,
    soyad: String,
    private var brans: String
) : Person(ad, soyad) {

    // Öğretmene özel metot
    fun dersAnlat() {
        println("${getAd()} $brans dersini anlatıyor.")
    }

    // Polymorphism: bilgiYazdir metodu override edildi
    override fun bilgiYazdir() {
        println("Öğretmen Adı: ${getAd()}, Soyadı: ${getSoyad()}, Branş: $brans")
    }
}

// Programın çalıştığı ana fonksiyon
fun main() {

    val ogrenci = Ogrenci("Ali", "Yılmaz", 123)
    val ogretmen = Ogretmen("Ayşe", "Demir", "Matematik")

    ogrenci.bilgiYazdir()
    ogrenci.dersCalis()

    println()

    ogretmen.bilgiYazdir()
    ogretmen.dersAnlat()
}
