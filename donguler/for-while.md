# C++'ta for ile while Farkı

## Nerede karşılaştım?
Programlamaya Giriş dersinde döngüler konusunu işlerken for ve while'ın ikisiyle de aynı işi yapabildiğimi fark edince hangisini ne zaman kullanmam gerektiğini merak ettim ve konuyu biraz daha araştırdım.

## Ne öğrendim?
for ve while aslında aynı işi yapabiliyor ve her for döngüsü bir while döngüsüne çevrilebiliyor. Fark kullanım yerinde: döngünün kaç kere döneceği baştan belliyse ve bir sayaç varsa for daha uygun oluyor. Çünkü başlangıç, koşul ve artırma tek satırda duruyor. Kaç kere döneceği belli değilse döngü sadece bir koşul sağlanana kadar dönüyor ise while daha mantıklı oluyor. Kodun okunabilir olması önemli olduğu için hangi durumda hangisini kullanacağıma ekstra dikkat etmek istedim.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    // 1'den 5'e kadar toplamak istiyoruz, kaç kere döneceği belli.
    // Sayaç, koşul ve artırma tek satırda duruyo onun için for burada çok rahat.
    int toplam = 0;
    for (int i = 1; i <= 5; i++) {
        toplam += i;
    }
    cout << "Toplam: " << toplam << endl;   // 15 yazdırıyor

   /* Aynı işi while ile de yapabiliyoruz ama sayacı dışarıda tanımlayıp
   artırmayı da içeride kendimiz yazmamız gerekiyo. */
    int j = 1;
    int toplam2 = 0;
    while (j <= 5) {
        toplam2 += j;
        j++;
    }
    cout << "Toplam2: " << toplam2 << endl; // yine 15 yazdırıyor

    // Burada kaç kere döneceğini baştan bilmiyoruz, sayı 0 olana kadar dönüyor.
    // Bu tarz durumlarda while daha mantıklı oluyo.
    int sayi = 2026, basamak = 0;
    while (sayi > 0) {
        sayi /= 10;
        basamak++;
    }
    cout << "Basamak sayisi: " << basamak << endl; // çıktısı 4 oluyor.
    return 0;
}
```

## Kaynak
[8.10 — For statements – Learn C++](https://www.learncpp.com/cpp-tutorial/for-statements/)
