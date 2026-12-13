# AppName — VS Code ve Terminal (.NET CLI) ile Proje Oluşturma Eğitim Rehberi

Bu proje, büyük ve ağır IDE sihirbazlarına bağımlı kalmadan yalnızca **Visual Studio Code (VS Code)** ve **terminal (`.NET CLI`) komutları** kullanarak çok katmanlı (**N-Tier**) bir **.NET 10** uygulamasının sıfırdan nasıl oluşturulacağını gösteren uygulamalı bir eğitim örneğidir.

> **Neden Terminal ve VS Code?**  
> Terminal komutlarıyla proje oluşturmayı öğrenmek; çözüm (`.slnx`), proje (`.csproj`), katman referansları, SDK sürüm yönetimi ve NuGet paketleri arasındaki ilişkileri perde arkasında tam olarak anlamanızı sağlar. Ayrıca **Windows**, **macOS** ve **Linux** ortamlarının tamamında birebir aynı akışla çalışmanıza imkân tanır.

---

## İçindekiler

- [1. Ön Gereksinimler ve Geliştirme Ortamının Hazırlanması](#1-ön-gereksinimler-ve-geliştirme-ortamının-hazırlanması)
- [2. Mimari Genel Bakış ve Hedef Klasör Yapısı](#2-mimari-genel-bakış-ve-hedef-klasör-yapısı)
- [3. Adım Adım Terminal Komutları ile Proje Kurulumu](#3-adım-adım-terminal-komutları-ile-proje-kurulumu)
  - [Adım 1: Proje Klasörünü Oluşturma ve VS Code ile Açma](#adım-1-proje-klasörünü-oluşturma-ve-vs-code-ile-açma)
  - [Adım 2: Git Deposu ve Kök Dosyalarını Hazırlama](#adım-2-git-deposu-ve-kök-dosyalarını-hazırlama)
  - [Adım 3: .NET SDK Sürümünü Sabitleme (`global.json`)](#adım-3-net-sdk-sürümünü-sabitleme-globaljson)
  - [Adım 4: Çözüm (Solution) Dosyasını Oluşturma (`AppName.slnx`)](#adım-4-çözüm-solution-dosyasını-oluşturma-appnameslnx)
  - [Adım 5: `src/` Altında Katman Projelerini Oluşturma](#adım-5-src-altında-katman-projelerini-oluşturma)
  - [Adım 6: Projeleri Çözüme (`AppName.slnx`) Ekleme](#adım-6-projeleri-çözüme-appnameslnx-ekleme)
  - [Adım 7: Katmanlar Arası Proje Referanslarını Bağlama](#adım-7-katmanlar-arası-proje-referanslarını-bağlama)
  - [Adım 8: NuGet Paketi Ekleme (`Utilities.585`)](#adım-8-nuget-paketi-ekleme-utilities585)
- [4. Projeyi Derleme, Çalıştırma ve Hata Ayıklama](#4-projeyi-derleme-çalıştırma-ve-hata-ayıklama)
- [5. Tek Seferde Kurulum Komutları (Hızlı Başvuru)](#5-tek-seferde-kurulum-komutları-hızlı-başvuru)
- [6. Sık Kullanılan .NET CLI Komutları ve VS Code Kısayolları](#6-sık-kullanılan-net-cli-komutları-ve-vs-code-kısayolları)
- [7. Sık Karşılaşılan Hatalar ve Çözümleri](#7-sık-karşılaşılan-hatalar-ve-çözümleri)
- [8. Sonraki Adımlar ve Lisans](#8-sonraki-adımlar-ve-lisans)

---

## 1. Ön Gereksinimler ve Geliştirme Ortamının Hazırlanması

Başlamadan önce bilgisayarınızda aşağıdaki araçların kurulu olduğundan emin olun:

1. **.NET 10 SDK** (bu örnekte `10.0.404` sürümü kullanılmıştır)
2. **Visual Studio Code (VS Code)**
3. **Git** (sürüm kontrolü için)

### 1.1. Kurulumları Terminalden Doğrulama

Terminali açıp aşağıdaki komutlarla araçların hazır olduğunu kontrol edin:

```bash
dotnet --version      # Aktif .NET SDK sürümünü gösterir (örn. 10.0.404)
dotnet --list-sdks    # Bilgisayarda yüklü tüm .NET SDK sürümlerini listeler
git --version         # Git sürümünü gösterir
code --version        # VS Code CLI aracının erişilebilir olduğunu doğrular
```

> **macOS Kullanıcıları İçin `code` Komutu Notu:**  
> Terminalde `code: command not found` hatası alıyorsanız VS Code'u açın, `Cmd + Shift + P` ile **Command Palette**'i açın ve **`Shell Command: Install 'code' command in PATH`** komutunu çalıştırın. Windows'ta VS Code kurulumu sırasında **"Add to PATH"** seçeneğinin işaretli olması yeterlidir.

### 1.2. VS Code için Önerilen Eklentiler (Extensions)

.NET projelerini VS Code içinde verimli biçimde yönetmek için **C# Dev Kit** eklentisini kurmanız önerilir. Bu eklenti **C#** dil desteğini, **Solution Explorer** (Çözüm Gezgini) görünümünü, IntelliSense kod tamamlama özelliğini ve hata ayıklama (Debug) araçlarını otomatik olarak birlikte kurar.

- **Arayüzden kurmak için:** VS Code'da `Ctrl + Shift + X` (macOS: `Cmd + Shift + X`) tuşlarına basın, arama kutusuna `C# Dev Kit` yazın ve **Install** butonuna tıklayın.
- **Terminalden tek komutla kurmak için:**

```bash
code --install-extension ms-dotnettools.csdevkit
```

### 1.3. VS Code Dahili Terminali (Integrated Terminal)

Tüm terminal komutlarını harici bir pencereye geçmeden doğrudan VS Code içinden çalıştırabilirsiniz:

- **Kısayol:** `` Ctrl + ` `` (Windows, Linux ve macOS)
- **Menüden:** `Terminal > New Terminal`
- Aynı anda birden fazla terminal açmak için terminal panelindeki `+` simgesini, ekranı bölmek için **Split Terminal** simgesini kullanabilirsiniz.

---

## 2. Mimari Genel Bakış ve Hedef Klasör Yapısı

Bu örnek proje, sorumlulukların net biçimde ayrıldığı **4 katmanlı (N-Tier)** bir yapıyı temel alır. Katmanlar arasındaki bağımlılık **tek yönlüdür** ve her katman yalnızca hemen altındaki katmana referans verir:

```mermaid
flowchart LR
    UI["AppName.UI.Web (ASP.NET Core MVC)"] --> BIZ["AppName.Business (Class Library)"]
    BIZ --> DATA["AppName.Data (Class Library)"]
    DATA --> CORE["AppName.Core (Class Library)"]
    CORE --> PKG["Utilities.585 (NuGet Paketi)"]
```

```text
AppName.UI.Web  ──▶  AppName.Business  ──▶  AppName.Data  ──▶  AppName.Core  ──▶  Utilities.585
```

### Katman Sorumlulukları

| Katman / Proje | Şablon Türü | Sorumluluğu | Doğrudan Bağımlılığı |
| :--- | :--- | :--- | :--- |
| **`AppName.Core`** | `classlib` | Çekirdek katman: Varlıklar (Entities), DTO'lar, Enum'lar, arayüzler (Interfaces) ve ortak yardımcı yapılar. Hiçbir katmana bağımlı değildir. | `Utilities.585` (NuGet) |
| **`AppName.Data`** | `classlib` | Veri erişim katmanı: `DbContext`, Repository uygulamaları, veri yapılandırmaları ve migration dosyaları. | `AppName.Core` |
| **`AppName.Business`** | `classlib` | İş mantığı katmanı: Servis sınıfları, iş kuralları, doğrulamalar ve DTO/Entity dönüşümleri. | `AppName.Data` |
| **`AppName.UI.Web`** | `mvc` | Sunum katmanı: Controller, View (Razor), statik dosyalar (`wwwroot`), `Program.cs` ve bağımlılık enjeksiyonu (DI) yapılandırması. | `AppName.Business` |

> **Geçişli Bağımlılık (Transitive Reference) Notu:**  
> .NET'te proje referansları geçişlidir. Yani `AppName.UI.Web`, `AppName.Business`'a; o da `AppName.Data` üzerinden `AppName.Core`'a bağlı olduğu için `Core` katmanındaki modeller ve `Utilities.585` paketi üst katmanlara da taşınır. Ancak temiz mimari kuralları gereği **UI katmanından doğrudan veri erişim (`Data`) nesnelerine dokunulmamalı**, iletişim daima `Business` servisleri ve `Core` sözleşmeleri üzerinden yürütülmelidir.

### Hedef Klasör Yapısı

Adımlar tamamlandığında ortaya çıkan proje ağacı aşağıdaki gibidir:

```text
AppName/
├── .gitignore
├── AppName.slnx
├── LICENSE
├── README.md
├── global.json
└── src/
    ├── AppName.Core/
    │   └── AppName.Core.csproj
    ├── AppName.Data/
    │   └── AppName.Data.csproj
    ├── AppName.Business/
    │   └── AppName.Business.csproj
    └── AppName.UI.Web/
        ├── AppName.UI.Web.csproj
        ├── Program.cs
        ├── appsettings.json
        ├── appsettings.Development.json
        ├── Controllers/
        ├── Models/
        ├── Properties/
        │   └── launchSettings.json
        ├── Views/
        └── wwwroot/
```

---

## 3. Adım Adım Terminal Komutları ile Proje Kurulumu

Aşağıdaki her adım, `AppName` projesinin mevcut yapısını sıfırdan birebir oluşturur.

### Adım 1: Proje Klasörünü Oluşturma ve VS Code ile Açma

Önce proje için boş bir kök klasör oluşturun, içine girin ve VS Code ile açın:

```bash
mkdir AppName
cd AppName
code .
```

VS Code açıldıktan sonra `` Ctrl + ` `` kısayolu ile dahili terminali açın. Bundan sonraki tüm komutları **proje kök dizininde (`AppName/`)** çalıştıracağız.

---

### Adım 2: Git Deposu ve Kök Dosyalarını Hazırlama

Projeyi sürüm kontrolüne almak ve .NET'in ürettiği geçici derleme dosyalarının (`bin/`, `obj/`, `.vs/`, `.env` vb.) Git'e eklenmesini önlemek için kök dosyaları hazırlayın:

```bash
# Yeni bağımsız bir Git deposu başlatmak için (mevcut bir repo içinde çalışmıyorsanız)
git init

# .NET projeleri için resmi .gitignore şablonunu oluşturur
dotnet new gitignore
```

Ardından proje dokümantasyonu (`README.md`) ve lisans (`LICENSE`) dosyalarını oluşturun:

- **macOS / Linux:**

```bash
touch README.md LICENSE
```

- **Windows (PowerShell):**

```powershell
New-Item README.md, LICENSE -ItemType File
```

> **İpucu:** Bu dosyaları VS Code sol panelindeki **Explorer** bölümünden **New File** simgesine tıklayarak da oluşturabilirsiniz. Bu projede `LICENSE` dosyası olarak **MIT Lisansı** kullanılmıştır.

---

### Adım 3: .NET SDK Sürümünü Sabitleme (`global.json`)

Bir bilgisayarda aynı anda birden fazla .NET SDK sürümü (örneğin .NET 8, .NET 9 ve .NET 10) yüklü olabilir. Ekip üyelerinin ve derleme (CI/CD) sunucularının tamamında aynı SDK sürümünün kullanılmasını garanti altına almak için proje kökünde `global.json` oluşturulur.

Önce yüklü SDK sürümünüzü kontrol edin:

```bash
dotnet --list-sdks
```

Ardından SDK sürümünü `global.json` dosyasına sabitleyin:

```bash
dotnet new globaljson --sdk-version 10.0.404 --roll-forward latestPatch
```

Bu komut kök dizinde aşağıdaki `global.json` dosyasını oluşturur:

```json
{
  "sdk": {
    "rollForward": "latestPatch",
    "version": "10.0.404"
  }
}
```

- **`version`:** Kullanılacak hedef .NET SDK sürümü.
- **`rollForward: "latestPatch"`:** Aynı ana ve özellik bandındaki (`10.0.4xx`) daha yeni güvenlik/hata düzeltme yamalarının (patch) otomatik kullanılmasına izin verir, ancak farklı bir ana sürüme geçilmesini engeller.

---

### Adım 4: Çözüm (Solution) Dosyasını Oluşturma (`AppName.slnx`)

Birden fazla projeyi tek bir çatı altında toplamak, birlikte derlemek ve VS Code **Solution Explorer** üzerinde düzenli görmek için çözüm (solution) dosyası oluşturulur:

```bash
dotnet new sln -n AppName
```

> **.NET 10 ile Gelen Yenilik — `.slnx` Formatı:**  
> .NET 10 SDK ile birlikte `dotnet new sln` komutu varsayılan olarak yeni nesil XML tabanlı **`.slnx`** dosyasını (`AppName.slnx`) üretir. Eski `.sln` dosyalarındaki karmaşık GUID satırları yerine okunabilir XML yapısına sahiptir ve Git birleştirmelerinde (merge conflict) çok daha sorunsuzdur.  
> Eski format gerekirse `dotnet new sln -n AppName --format sln` komutu kullanılabilir.

---

### Adım 5: `src/` Altında Katman Projelerini Oluşturma

Kaynak kodları kök dizindeki yapılandırma, lisans ve ileride eklenebilecek `tests/` klasörlerinden ayırmak için tüm uygulama projelerini **`src/`** klasörü altında oluşturmak iyi bir yazılım mühendisliği standardıdır.

> Kullanabileceğiniz tüm şablonları görmek için istediğiniz zaman `dotnet new list` komutunu çalıştırabilirsiniz.

Katman projelerini sırayla oluşturun:

```bash
# 1. Çekirdek katmanı (Class Library)
dotnet new classlib -n AppName.Core -o src/AppName.Core

# 2. Veri erişim katmanı (Class Library)
dotnet new classlib -n AppName.Data -o src/AppName.Data

# 3. İş mantığı katmanı (Class Library)
dotnet new classlib -n AppName.Business -o src/AppName.Business

# 4. Web sunum katmanı (ASP.NET Core MVC)
dotnet new mvc -n AppName.UI.Web -o src/AppName.UI.Web
```

**Parametre Açıklamaları:**

- `-n` / `--name`: Projenin (`.csproj`) ve varsayılan ad alanının (`namespace`) adını belirler.
- `-o` / `--output`: Projenin oluşturulacağı hedef klasör yolunu belirler.
- `-f` / `--framework`: İsteğe bağlı olarak hedef framework belirler (.NET 10 SDK ile varsayılan olarak `net10.0` seçilir).

#### Varsayılan `Class1.cs` Dosyalarını Temizleme

`classlib` şablonu her sınıf kütüphanesinde boş bir `Class1.cs` dosyası oluşturur. Projeyi temiz tutmak için bu şablon dosyalarını silin:

- **macOS / Linux:**

```bash
rm src/AppName.Core/Class1.cs src/AppName.Data/Class1.cs src/AppName.Business/Class1.cs
```

- **Windows (PowerShell):**

```powershell
Remove-Item src/AppName.Core/Class1.cs, src/AppName.Data/Class1.cs, src/AppName.Business/Class1.cs
```

---

### Adım 6: Projeleri Çözüme (`AppName.slnx`) Ekleme

Oluşturulan projelerin çözüm dosyası tarafından tanınması için `dotnet sln add` komutunu çalıştırın:

```bash
dotnet sln add src/AppName.Core/AppName.Core.csproj
dotnet sln add src/AppName.Data/AppName.Data.csproj
dotnet sln add src/AppName.Business/AppName.Business.csproj
dotnet sln add src/AppName.UI.Web/AppName.UI.Web.csproj
```

> **Kısa Yol:** Tüm projeleri tek komutla da ekleyebilirsiniz:  
> `dotnet sln add src/AppName.Core/AppName.Core.csproj src/AppName.Data/AppName.Data.csproj src/AppName.Business/AppName.Business.csproj src/AppName.UI.Web/AppName.UI.Web.csproj`  
> (.NET 10'da `dotnet solution add ...` yazımı da eşdeğerdir.)

Projeler `src/` klasöründe bulunduğu için CLI, çözüm içinde otomatik olarak `/src/` çözüm klasörünü oluşturur. İşlem sonunda `AppName.slnx` dosyası şu hâli alır:

```xml
<Solution>
  <Folder Name="/src/">
    <Project Path="src/AppName.Business/AppName.Business.csproj" />
    <Project Path="src/AppName.Core/AppName.Core.csproj" />
    <Project Path="src/AppName.Data/AppName.Data.csproj" />
    <Project Path="src/AppName.UI.Web/AppName.UI.Web.csproj" />
  </Folder>
</Solution>
```

Çözüme eklenen projeleri terminalden doğrulamak için:

```bash
dotnet sln list
```

---

### Adım 7: Katmanlar Arası Proje Referanslarını Bağlama

Katmanlı mimari bağımlılık yönüne (`UI.Web -> Business -> Data -> Core`) uygun olacak şekilde proje referanslarını tanımlayın:

```bash
# Data katmanı Core katmanına erişebilir
dotnet add src/AppName.Data/AppName.Data.csproj reference src/AppName.Core/AppName.Core.csproj

# Business katmanı Data katmanına erişebilir
dotnet add src/AppName.Business/AppName.Business.csproj reference src/AppName.Data/AppName.Data.csproj

# UI.Web katmanı Business katmanına erişebilir
dotnet add src/AppName.UI.Web/AppName.UI.Web.csproj reference src/AppName.Business/AppName.Business.csproj
```

> **.NET 10 Alternatif Sözdizimi:**  
> .NET 10 CLI ile yeni isim-fiil sırası da desteklenir:  
> `dotnet reference add src/AppName.Core/AppName.Core.csproj --project src/AppName.Data/AppName.Data.csproj`

Bu komutlar ilgili `.csproj` dosyalarına `<ProjectReference>` etiketini ekler. Örneğin `src/AppName.Data/AppName.Data.csproj` dosyası şu şekildedir:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <ItemGroup>
    <ProjectReference Include="..\AppName.Core\AppName.Core.csproj" />
  </ItemGroup>

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

Bir projenin referanslarını kontrol etmek için:

```bash
dotnet list src/AppName.UI.Web/AppName.UI.Web.csproj reference
```

---

### Adım 8: NuGet Paketi Ekleme (`Utilities.585`)

Bu projede ortak yardımcı araçları barındıran `Utilities.585` (`10.4.1-alpha`) paketi `AppName.Core` katmanına eklenmiştir:

```bash
dotnet add src/AppName.Core/AppName.Core.csproj package Utilities.585 --version 10.4.1-alpha
```

> **Ön Sürüm (Prerelease) Paketler Hakkında:**  
> Sürüm numarasında `-alpha`, `-beta`, `-rc` gibi ekler bulunan paketler **ön sürüm (prerelease)** kabul edilir. Bu paketleri kurarken ya yukarıdaki gibi `--version 10.4.1-alpha` ile tam sürüm verilmeli ya da en güncel ön sürümü almak için `--prerelease` bayrağı eklenmelidir:
>
> ```bash
> dotnet add src/AppName.Core/AppName.Core.csproj package Utilities.585 --prerelease
> ```
>
> (.NET 10 modern sözdizimi ile: `dotnet package add Utilities.585 --version 10.4.1-alpha --project src/AppName.Core/AppName.Core.csproj`)

İşlem sonunda `src/AppName.Core/AppName.Core.csproj` dosyasına şu blok eklenir:

```xml
<ItemGroup>
  <PackageReference Include="Utilities.585" Version="10.4.1-alpha" />
</ItemGroup>
```

Yüklü paketleri görmek veya bir paketi kaldırmak için:

```bash
# Yüklü paketleri listeler
dotnet list src/AppName.Core/AppName.Core.csproj package

# Gerekirse paketi kaldırır
dotnet remove src/AppName.Core/AppName.Core.csproj package Utilities.585
```

---

## 4. Projeyi Derleme, Çalıştırma ve Hata Ayıklama

### 4.1. Terminal Üzerinden Derleme ve Çalıştırma

Çözüm kök dizininde (`AppName/`) aşağıdaki komutları kullanabilirsiniz:

```bash
# NuGet bağımlılıklarını indirir / doğrular
dotnet restore

# Çözümdeki tüm projeleri bağımlılık sırasına göre (Core -> Data -> Business -> UI.Web) derler
dotnet build

# Derleme çıktılarını (bin/ ve obj/) temizler
dotnet clean
```

Web uygulamasını çalıştırmak için başlangıç projesini `--project` ile belirtin:

```bash
# Varsayılan HTTP profili ile çalıştırır (http://localhost:5235)
dotnet run --project src/AppName.UI.Web

# HTTPS profili ile çalıştırır (https://localhost:7193 ve http://localhost:5235)
dotnet run --project src/AppName.UI.Web --launch-profile https
```

Kod değiştirdikçe uygulamanın otomatik yeniden derlenmesi ve yenilenmesi (**Hot Reload**) için:

```bash
dotnet watch --project src/AppName.UI.Web
```

> **Portlar ve Çalışma Profilleri (`launchSettings.json`):**  
> Uygulamanın hangi port ve ortam değişkenleriyle çalışacağı `src/AppName.UI.Web/Properties/launchSettings.json` dosyasında tanımlıdır. Bu projede:
> - `http` profili: `http://localhost:5235`
> - `https` profili: `https://localhost:7193` ve `http://localhost:5235`
>
> İlk kez HTTPS profilini kullandığınızda tarayıcıda sertifika uyarısı alırsanız geliştirme sertifikasına güvenmek için şu komutu bir kez çalıştırabilirsiniz:
>
> ```bash
> dotnet dev-certs https --trust
> ```

### 4.2. VS Code Arayüzü ile Çalışma ve Hata Ayıklama (Debug)

**C# Dev Kit** eklentisi kurulu olduğunda VS Code içinde şu kolaylıklara sahip olursunuz:

1. **Solution Explorer:** Sol taraftaki Explorer panelinin alt kısmında **Solution Explorer** bölümü açılır. Buradan projelere sağ tıklayarak yeni sınıf/arayüz ekleyebilir, **Build** edebilir veya `AppName.UI.Web` projesine sağ tıklayıp **Debug > Start New Instance** ile uygulamayı başlatabilirsiniz.
2. **Breakpoint ve Hata Ayıklama:**
   - Herhangi bir `.cs` dosyasında satır numarasının soluna tıklayarak (veya `F9` ile) **Breakpoint** koyun.
   - `F5` tuşuna basıp **C#** / **`AppName.UI.Web`** profilini seçerek uygulamayı hata ayıklama modunda başlatın.
   - Çalışma durduğunda `F10` (**Step Over**), `F11` (**Step Into**) ve `F5` (**Continue**) ile kodu adım adım izleyin.
3. **Command Palette (`Ctrl + Shift + P` / `Cmd + Shift + P`):** `.NET: Build`, `.NET: New Project...`, `.NET: Open Solution` gibi işlemlere tek yerden erişebilirsiniz.

---

## 5. Tek Seferde Kurulum Komutları (Hızlı Başvuru)

Sıfırdan tüm `AppName` iskeletini tek akışta oluşturmak için aşağıdaki komut bloğunu referans alabilirsiniz *(macOS / Linux için; Windows PowerShell'de `touch` yerine `New-Item`, `rm` yerine `Remove-Item` kullanın)*:

```bash
# 1. Klasör oluştur ve VS Code'da aç
mkdir AppName && cd AppName
code .

# 2. Git ve kök dosyalarını hazırla
git init
dotnet new gitignore
touch README.md LICENSE

# 3. SDK sürümünü sabitle ve çözüm dosyasını oluştur
dotnet new globaljson --sdk-version 10.0.404 --roll-forward latestPatch
dotnet new sln -n AppName

# 4. Katman projelerini oluştur
dotnet new classlib -n AppName.Core -o src/AppName.Core
dotnet new classlib -n AppName.Data -o src/AppName.Data
dotnet new classlib -n AppName.Business -o src/AppName.Business
dotnet new mvc -n AppName.UI.Web -o src/AppName.UI.Web

# 5. Varsayılan Class1.cs dosyalarını temizle
rm src/AppName.Core/Class1.cs src/AppName.Data/Class1.cs src/AppName.Business/Class1.cs

# 6. Projeleri çözüme ekle
dotnet sln add src/AppName.Core/AppName.Core.csproj
dotnet sln add src/AppName.Data/AppName.Data.csproj
dotnet sln add src/AppName.Business/AppName.Business.csproj
dotnet sln add src/AppName.UI.Web/AppName.UI.Web.csproj

# 7. Katman referanslarını bağla (UI.Web -> Business -> Data -> Core)
dotnet add src/AppName.Data/AppName.Data.csproj reference src/AppName.Core/AppName.Core.csproj
dotnet add src/AppName.Business/AppName.Business.csproj reference src/AppName.Data/AppName.Data.csproj
dotnet add src/AppName.UI.Web/AppName.UI.Web.csproj reference src/AppName.Business/AppName.Business.csproj

# 8. NuGet paketini ekle
dotnet add src/AppName.Core/AppName.Core.csproj package Utilities.585 --version 10.4.1-alpha

# 9. Derle ve çalıştır
dotnet build
dotnet run --project src/AppName.UI.Web
```

---

## 6. Sık Kullanılan .NET CLI Komutları ve VS Code Kısayolları

### Temel `.NET CLI` Komutları

| Komut | Açıklama |
| :--- | :--- |
| `dotnet --info` | Kurulu SDK, Runtime ve işletim sistemi ayrıntılarını gösterir. |
| `dotnet new list` | Kullanılabilir tüm proje ve dosya şablonlarını listeler. |
| `dotnet new <şablon> -h` | Belirli bir şablonun alabileceği tüm parametreleri gösterir (örn. `dotnet new mvc -h`). |
| `dotnet sln list` | Çözüm dosyasına kayıtlı projeleri listeler. |
| `dotnet list <proje> reference` | Projenin diğer proje referanslarını listeler. |
| `dotnet list <proje> package` | Projede yüklü NuGet paketlerini listeler. |
| `dotnet build` | Çözümü veya aktif dizindeki projeyi derler. |
| `dotnet run --project <proje>` | Belirtilen çalıştırılabilir projeyi derleyip başlatır. |
| `dotnet watch --project <proje>` | Dosya değişikliklerini izleyip Hot Reload ile çalıştırır. |
| `dotnet test` | Çözümdeki birim/entegrasyon testlerini çalıştırır. |

### Önemli `VS Code` Kısayolları

| İşlem | Windows / Linux | macOS |
| :--- | :--- | :--- |
| Dahili Terminali Aç / Kapat | `` Ctrl + ` `` | `` Ctrl + ` `` |
| Command Palette (Komut Paleti) | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Hızlı Dosya Arama (Quick Open) | `Ctrl + P` | `Cmd + P` |
| Eklentiler (Extensions) Paneli | `Ctrl + Shift + X` | `Cmd + Shift + X` |
| Hata Ayıklamayı Başlat (Debug) | `F5` | `F5` |
| Breakpoint Ekle / Kaldır | `F9` | `F9` |
| Hızlı Düzeltme / `using` Ekle (Quick Fix) | `Ctrl + .` | `Cmd + .` |
| Kodu Biçimlendir (Format Document) | `Shift + Alt + F` | `Shift + Option + F` |

---

## 7. Sık Karşılaşılan Hatalar ve Çözümleri

| Sorun / Hata | Olası Neden | Çözüm |
| :--- | :--- | :--- |
| `dotnet: command not found` | .NET SDK kurulu değil veya `PATH` ortam değişkeninde yok. | [.NET SDK](https://dotnet.microsoft.com/download) kurun ve terminali yeniden başlatın. |
| `code: command not found` | VS Code CLI komutu `PATH`'e eklenmemiş (özellikle macOS). | VS Code'da `Cmd + Shift + P` -> `Shell Command: Install 'code' command in PATH` çalıştırın. |
| `The command could not be loaded... global.json` | `global.json` içinde istenen `10.0.404` (veya uyumlu patch) SDK bilgisayarda yüklü değil. | `dotnet --list-sdks` ile yüklü sürümü görün; eksikse .NET 10 SDK kurun veya `global.json` sürümünü güncelleyin. |
| `Unable to find package Utilities.585` | Ön sürüm (`-alpha`) paket için sürüm veya `--prerelease` belirtilmemiş. | `--version 10.4.1-alpha` veya `--prerelease` parametresini ekleyin. |
| Kök dizinde `dotnet run` hata veriyor | Çözüm kökünde doğrudan çalıştırılabilir tek bir `.csproj` bulunmuyor. | `dotnet run --project src/AppName.UI.Web` şeklinde web projesini açıkça belirtin. |
| Döngüsel bağımlılık (Circular Dependency) | Alt katmanın üst katmana referans verilmeye çalışılması (örn. `Core -> Data`). | Tek yönlü akışı koruyun: `UI.Web -> Business -> Data -> Core`. |
| Tarayıcıda HTTPS güvenlik uyarısı | Yerel ASP.NET Core geliştirme sertifikasına henüz güvenilmemiş. | Terminalde `dotnet dev-certs https --trust` komutunu çalıştırın. |

---

## 8. Sonraki Adımlar ve Lisans

Bu iskelet kurulum tamamlandıktan sonra proje geliştirmeye aşağıdaki klasör düzeniyle devam edebilirsiniz:

- **`src/AppName.Core/`:** `Entities/`, `DTOs/`, `Enums/`, `Interfaces/` (Repository ve Service sözleşmeleri)
- **`src/AppName.Data/`:** `Contexts/` (`AppDbContext`), `Repositories/`, `Configurations/`, `Migrations/`
- **`src/AppName.Business/`:** `Services/`, `Mappings/`, `Validators/`
- **`src/AppName.UI.Web/`:** `Controllers/`, `Views/`, `Models/` ve `Program.cs` içinde servis/veritabanı DI kayıtları

### Lisans

Bu proje **MIT Lisansı** ile lisanslanmıştır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.
