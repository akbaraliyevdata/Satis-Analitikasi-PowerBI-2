# Satis-Analitikasi-Power BI

Power BI ilə satış, plan və müqayisə analitikası. Üç səhifəli interaktiv hesabat
# Satış Analitikası — Power BI

Alıcı, plan və satış datası əsasında satış performansını izləyən üç səhifəli interaktiv Power BI hesabatı. Məqsəd plan gerçəkləşməsini, keçən il və keçən ay ilə müqayisəni şəhər, menecer və kuryer səviyyəsində göstərməkdir.

## Məqsəd və suallar
Bu hesabat aşağıdakı suallara cavab verir:
- Ümumi satış planın neçə faizi gerçəkləşib?
- Hansı şəhər, menecer və kuryer planı keçib, hansılar geri qalıb?
- Satış keçən illə və keçən ayla müqayisədə necə dəyişib?
- Hansı aylarda satış zirvəyə çatır və ya düşür?
- Hansı alıcılar ən çox böyüyür və ya geriləyir?

## Məlumat
- **Mənbə:** alıcı bazası, aylıq plan və satış (2021–2024), şəhər koordinatları
- **Anonimləşdirmə:** alıcı adları, əməkdaş adları və dəqiq ünvanlar dəyişdirilib
- **Məhdudiyyət:** 2024 datası natamamdır, buna görə illik müqayisələr ehtiyatla oxunmalıdır

## Data hazırlığı (Power Query)
- Excel nömrəsi və real tarix formatlarının vahid Date tipinə çevrilməsi
- Boş sətirlərin silinməsi, sütun başlıqlarının təyin edilməsi
- Koordinat cədvəlinin təmizlənməsi (başlıq sətirlərinin çıxarılması)
- Calendar cədvəlinin yaradılması və Date table kimi qeyd edilməsi
- Cədvəllər arasında əlaqələrin qurulması (Satış, Plan, Alıcı Bazası, Calendar, Koordinat)
- Alıcı kodunun unikallığının yoxlanması və açar sütununun düzəldilməsi

## Ölçülər (DAX)
- **Total Satış, Total Plan:** ümumi satış və plan cəmi
- **Plan Reallaşma %:** satış / plan
- **Satış SPLY:** keçən il eyni dövrün satışı
- **Satış YOY %:** illik artım faizi
- **Satış LM, Satış LM %:** keçən ayın satışı və aylıq artım
- **Alıcı sayı:** satış edilən unikal alıcılar

## Hesabat səhifələri

### 1. Xəritə Hesabatı
- Şəhər üzrə satış xəritəsi (dairənin ölçüsü satışa görə)
- Tooltip-də plan və alıcı sayı
- Coğrafi fərqlərin və ən güclü bölgələrin müəyyən edilməsi

### 2. Satış Hesabatı
- Azərbaycan, Bakı və Region üzrə gauge-lər: satış, plan və plan gerçəkləşmə faizi
- Alıcılar üzrə cədvəl: plan, satış və plan gerçəkləşmə
- Menecer və kuryer üzrə bar və line kombinasiyası: plan, satış və gerçəkləşmə faizi

**Əsas nəticə:** ümumi plan gerçəkləşməsi [X]% təşkil edir. [Ən yüksək və ən aşağı nəticəni göstərən menecer / şəhər adını yazın, real rəqəm olmadan.]

### 3. Satış Müqayisə Hesabatı
- Kartlar: ümumi satış, alıcı sayı, keçən aya görə satış, keçən ilə görə satış, artım faizləri
- Alıcılar üzrə cədvəl: satış və illik artım
- Top 10 şəhər üzrə line chart: cari il və keçən il müqayisəsi
- Aylar üzrə bar və line kombinasiyası: satış, keçən il və illik artım

**Əsas nəticə:** satış keçən illə müqayisədə [artım / azalma] göstərir. [Ən çox dəyişən ayı və ya alıcını qeyd edin.]

## Filtrlər
Bütün səhifələrdə: İL, Ay, Gün, Menecer, Kuryer. Filtrlər səhifələr arasında sinxronlaşdırılıb.

## Növbəti addımlar
- 2024 datasının tamamlanması
- Alıcı kodunun unikallığının yenidən yoxlanılması
- Plan hədəflərinin kateqoriya və ya məhsul üzrə bölünməsi
