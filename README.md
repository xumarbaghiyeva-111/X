# ElectronicsX

**ElectronicsX** — əsas elektronika komponentləri, sxem topologiyaları və müasir tətbiqlər haqqında **texniki təhsil materialları** kolleksiyasıdır. Hər sənəd *Physics Guide: Comprehensive Technical Report* formatında hazırlanmışdır və **TECHNICAL GUIDE / EDUCATIONAL** təsnifatına malikdir.

---

## Müəlliflər və təsdiq

| Rol | Ad |
|-----|-----|
| Müəlliflər | Xumar Bağışyeva, Aysel İsmayılova, Rəşadə Zülfüqarlı |
| Təsdiq edən | Telman Askeraliyev — Fizika müəllimi (Bakı, Azərbaycan) |

---

## Kolleksiyanın məqsədi

Bu qovluq aşağıdakı mövzularda qısa, lakin texniki səviyyədə izahlar təqdim edir:

- Passiv komponentlər (kapasitor, induktor)
- Aktiv komponentlər (transistor, FET, op-amp)
- Sxem əsasları (seriya/paralel, voltaj bölücü, voltaj regulyatoru)
- Gücləndiricilər və siqnal emalı
- IoT və elektronikanın kibertəhlükəsizlik kontekstində çətinlikləri

Materiallar əsasən **ingilis dilində** yazılıb; fizika və elektronika dərsində, özünə öyrənmə və ya layihə sənədləşməsi üçün istifadə oluna bilər.

---

## Faylların siyahısı

| № | Fayl | Mövzu | Format |
|---|------|--------|--------|
| 1 | `1.capacitor.rtf` | Kapasitor — enerji saxlama, Farad, seri/paralel | RTF |
| 2 | `2.amplifier.rtf` | Amplifikator — qazanc, siniflər (AB, D), tətbiqlər | RTF |
| 3 | `3.FET.rtf` | FET — Gate/Source/Drain, JFET, MOSFET | RTF |
| 4 | `4.IoT.rtf` | IoT və elektronika + kibertəhlükəsizlik riskləri | RTF |
| 5 | `5.voltage regulator.txt` | Voltaj regulyatoru — sabit çıxış gərginliyi | TXT |
| 6 | `6.voltage divider.rtf` | Voltaj bölücü — iki rezistorlu sxem | RTF |
| 7 | `7.inductor.rtf` | İnduktor — maqnit sahə, Back EMF, filtrasiya | RTF |
| 8 | `8.operating amplifiers.rtf` | Əməliyyat gücləndiricisi (Op-Amp) | RTF |
| 9 | `9.transistor.rtf` | Transistor — BJT, MOSFET, PWM, güc çevirmə | RTF |
| 10 | `10.seriesandparalelconnections.rtf` | Seriya və paralel bağlantılar | RTF |
| 11 | `11.electronic amplifiers.rtf` | Elektronik amplifikatorlar — siniflər, geri əlaqə | RTF |

---

## Tövsiy olunan oxuş sırası

Əsas anlayışlardan mürəkkəb mövzulara keçid üçün bu ardıcıllıq məsləhət görülür:

```
10. Seriya / Paralel bağlantılar
  ↓
1. Kapasitor  →  7. İnduktor
  ↓
6. Voltaj bölücü  →  5. Voltaj regulyatoru
  ↓
9. Transistor  →  3. FET
  ↓
8. Op-Amp  →  2. Amplifikator  →  11. Elektronik amplifikatorlar
  ↓
4. IoT (kibertəhlükəsizlik konteksti)
```

---

## Mövzular üzrə qısa xülasə

### Passiv komponentlər

- **Kapasitor** — elektrik sahəsində enerji saxlayır; filtrasiya, kuplinq və enerji buraxılışı üçün istifadə olunur.
- **İnduktor** — maqnit sahədə enerji saxlayır; cərəyan dəyişikliklərinə müqavimət göstərir; Buck/Boost çeviricilərində və EMI filtrasiyasında vacibdir.

### Sxem əsasları

- **Seriya bağlantı** — eyni cərəyan; gərginlik komponentlər arasında bölünür; bir komponentdə nasazlıq bütün dövrəni kəsə bilər.
- **Paralel bağlantı** — eyni gərginlik; cərəyan budaqlanır; bir budaq nasaz olsa digərləri işləyə bilər (məs., şəbəkə paylanması).
- **Voltaj bölücü** — iki ardıcıl rezistorla giriş gərginliyini azaldır.
- **Voltaj regulyatoru** — dəyişən giriş və yük şəraitində sabit çıxış gərginliyi saxlayır.

### Aktiv komponentlər

- **Transistor** — BJT (cərəyan idarəli) və MOSFET (gərginlik idarəli); kəsilmə, doyma və aktiv rejimlər; PWM ilə güc çevirmə.
- **FET** — elektrik sahəsi ilə kanal idarəsi; yüksək giriş impedansı; prosessor və yaddaş sxemlərinin əsası.
- **Op-Amp** — yüksək qazanc, diferensial giriş; mənfi geri əlaqə ilə sabit və proqnozlaşdırıla bilən davranış.

### Gücləndirmə və tətbiqlər

- **Amplifikator** — zəif siqnalı gücləndirir; audio, rabitə və sensor ölçmələrində.
- **Elektronik amplifikatorlar** — çoxmərhələli quruluş; A/B/D sinifləri; PWM əsaslı yüksək səmərəlilik (Class D).

### IoT və təhlükəsizlik

- **IoT sənədi** — hardware backdoor, fiziki giriş, təchizat zənciri, firmware, köhnə sistemlər və məhdud resurslu cihazlarda təhlükəsizlik çətinlikləri (Azərbaycan kontekstində təhsil materialı).

---

## Faylları necə açmaq

| Format | Tövsiyə |
|--------|---------|
| `.rtf` | Microsoft Word, LibreOffice Writer, Apple Pages və ya RTF dəstəyi olan redaktor |
| `.txt` | İstənilən mətn redaktoru (məs., Notepad, VS Code) |

RTF faylları macOS (Cocoa) mühitində yaradılıb; bəzi simvollar redaktorda fərqli görünə bilər.

---

## Qeydlər

- Bu qovluq **proqram təminatı layihəsi deyil** — mənbə kod, `package.json` və ya build skripti yoxdur.
- `8.operating amplifiers.rtf` fayl adı **Operational Amplifier (Op-Amp)** mənasını daşıyır.
- `10.seriesandparalelconnections.rtf` fayl adında *paralel* sözünün yazılışında kiçik səhv var; məzmun paralel bağlantıları əhatə edir.
- `4.IoT.rtf` yalnız IoT protokollarından deyil, **elektronika + kibertəhlükəsizlik** kəsişməsindən danışır.

---

## İstifadə

Materiallar təhsil məqsədlidir. Sitat və ya paylaşım zamanı müəllif adlarını və təsdiq edən müəllimi qeyd etmək tövsiyə olunur.

---

## Struktur

```
ElectronicsX/
├── README.md                          ← bu fayl
├── 1.capacitor.rtf
├── 2.amplifier.rtf
├── 3.FET.rtf
├── 4.IoT.rtf
├── 5.voltage regulator.txt
├── 6.voltage divider.rtf
├── 7.inductor.rtf
├── 8.operating amplifiers.rtf
├── 9.transistor.rtf
├── 10.seriesandparalelconnections.rtf
└── 11.electronic amplifiers.rtf
```

---

*ElectronicsX — Physics Guide · Technical / Educational*
