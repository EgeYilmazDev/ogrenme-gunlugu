# C++ dynamic_cast Kullanımı

## Nerede karşılaştım?
dynamic_cast yapısını ilk olarak Programlamaya Giriş dersi için proje ödevini yaparken karşılaştım

## Ne öğrendim?
dynamic_cast<> operatörü kalıtım hiyerarşisi içindeki işaretçi veya referansları çalışma zamanında tür güvenliği kontrolü yaparak dönüştürür. Çalışması için temel sınıfta
en az bir virtual fonksiyon bulunması gerekir ve başarısız bir dönüşümde nullptr döndürür.

## Örnek

```cpp
#include <iostream>
using namespace std;

class Hayvan {
public:
    virtual ~Hayvan() {}
};

class Kedi : public Hayvan {
public:
    void miyavla() {
        cout << "Miyav!" << endl;
    }
};

int main() {
    Hayvan* h = new Kedi();
    Kedi* k = dynamic_cast<Kedi*>(h);

    if (k != nullptr) {
        k->miyavla();
    } else {
        cout << "Donusum basarisiz." << endl;
    }

    delete h;
    return 0;
}
```

## Kaynak
[geeksforgeek](https://www.geeksforgeeks.org/cpp/dynamic-_cast-in-cpp/)
