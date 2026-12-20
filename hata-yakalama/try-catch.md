# try-catch

## Nerede karşılaştım?
Programlamaya giriş dersi için verilen dönem sonu ödevinde sayiOku() adlı bir fonksiyonu yazarken karşılaştım.

## Ne öğrendim?
Fonksiyonda bir maksimum değer tanımlamam gerekiyordu ancak kullanıcı çok yüksek basamaklı bir sayı girdiğinde (int sınırlarını aşan) program çöküyordu. İnternette yaptığım araştırma
sonucunda try-catch yapısı ile karşılaştım ve programıma uyguladığımda sorunu çözmüş oldu. Artık kullanıcı her ne kadar yüksek değerli bir sayı girerse girsin program çökmek yerine hata
mesajını veriyor.

## Örnek

```cpp
#include <iostream>
using namespace std;

int main()
{
    int n = 10;
    int m = 0;

    try {
        if (m == 0)
            throw "Division by zero";
        cout << "Answer: " << n / m;
    }
    catch (const char* msg) {
        cout << "Error: " << msg;
    }

    return 0;
}
```

## Kaynak
[geeksforgeeks](https://www.geeksforgeeks.org/cpp/exception-handling-c/)

