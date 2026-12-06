 Regional Sales Breakdown and Genre Trends in Video Game Market

 1. Data Overview

- Dataset: vgsales.csv
- Ölçü: 16598 sətir, 11 sütun
- Kitabxanalar: pandas, matplotlib, seaborn


 2. Data Inspection

- `read_csv` ilə verilənlər DataFrame-ə yükləndi.
- `shape` ilə sətir və sütun sayı yoxlanıldı.
- `head()` ilə ilk sətirlərə baxıldı.
- Sütun adları siyahı şəklində çıxarıldı.
- `dtypes` yoxlanıldı, tip problemi aşkar edilmədi.
- `isnull().sum()` ilə boş (null) dəyərlər yoxlanıldı. Boşluqlar `Year` və `Publisher` sütunlarındadır.

3. Data Cleaning

- Year: boş olan **271 sətir silindi** (`dropna`). İli təxmin etmək illik trend analizini pozardı. Silinən hissə datanın təxminən 1.6%-dir.
- Publisher:** boş dəyərlər `"Unknown"` ilə dolduruldu. 

 4. Methodology

1. Top 10 reytinqlər: Genre, Platform və Publisher üzrə `Global_Sales` cəmi hesablandı, hər biri üçün ən çox satan ilk 10 çıxarıldı.
2. Regional pay: NA, EU və JP satışlarının `Global_Sales`-in neçə faizini təşkil etdiyi hesablandı.
   - NA: **49.13%**
   - EU: **27.31%**
   - JP: **14.56%**
   - Qalan hissə `Other_Sales`-dir.
3. **Hər regionda ən populyar janr:** Janr üzrə region satışları cəmləndi. Nəticə:
   - NA: Action
   - EU: Action
   - JP: Role-Playing
4. **İllik trend:** 1980-2016 aralığı üçün ayrıca DataFrame yaradıldı, illər üzrə `Global_Sales` cəmi hesablandı.
5. **Top 10 oyun:** Bütün dövr üçün `Global_Sales`-ə görə ilk 10 oyun, onların platforması və janrı çıxarıldı.

5. Visualizations

- **Stacked bar chart:** janr üzrə NA, EU, JP (və Other) satışlarının bölgüsü.
- **Line chart:** 1980-2016 illik qlobal satış trendi.(Ən pik il:2008)
- **Bar chart:** Global_Sales-ə görə top 10 publisher.

 6. Bonus Features

- İlləri onilliklərə böldük (ayrıca Decade sütunu) və hər onillikdə oyun başına orta Global_Sales-i (mean) hesabladıq. Ən yüksək orta satış [1980] onilliyindədir (oyun başına təxminən [1836976]).

- Top 5 janr: `Global_Sales`-ə görə ilk 5 janr tapıldı və onların NA, EU, JP satışları grouped bar chart ilə müqayisə edildi.

 7. Additional Analysis (for insights)

- Onilliklər üzrə lider region:** Bütün onilliklərdə ən yüksək satış **NA**-dadır.
- Hər region üzrə ilk 5 publisher:** Hər üç regionda birinci publisher **Nintendo**-dur.

 8. Regional Market Insights

Business Insights 

1:Şimali Amerika qlobal bazarın əsas mühərrikidir, Yaponiya isə ən kiçik və ən fərqli bazardır

Qlobal satışın təxminən 49%-i NA-da, 27%-i EU-da, 14%-i JP-də baş verir. NA satışı JP-dən təxminən 3.5 dəfə böyükdür. Yaponiya təkcə kiçik deyil, həm də zövqü fərqlidir: NA və EU-da ən çox satan janr Action olduğu halda, Yaponiyada birinci Role-Playing-dir (təxminən 350 milyon ədəd). Qərbdə güclü olan Shooter isə Yaponiyada ən zəif janrlardandır (təxminən 38 milyon ədəd).

Əsas gəlir NA və EU-dan gəldiyi üçün marketinq büdcəsinin və buraxılış planının mərkəzi bu iki regiona yönəlməlidir. Yaponiyada payı artırmaq istəyən şirkət Qərb hit-lərini sadəcə tərcümə etməklə kifayətlənməməli, RPG kimi yerli zövqə uyğun janrlara və yerli tərəfdaşlara üstünlük verməlidir.

2:Qərb bazarları eyni janrı seçir, Yaponiya fərqli janrı: NA demək olar bütün janrlarda liderdir, yeganə istisna Role-Playing-dir

Avropada (EU) ən çox satan janr Action-dır (516 milyon ədəd), Şimali Amerikada (NA) da birinci Action-dır (861 milyon). Yaponiyada (JP) isə birinci janr Role-Playing-dir (350 milyon). NA satışı Action (861), Sports (670), Shooter (575) kimi janrlarda EU və JP-dən xeyli yuxarıdır. Role-Playing-də isə JP (350) NA-nı (326) qabaqlayır, yəni NA-nın liderliyinin yeganə istisnasıdır.

 NA və EU zövq baxımından üst-üstə düşür, ona görə Action oyunu bu iki bazar üçün ortaq strategiya ilə satıla bilər. Yaponiya üçün isə ayrıca plan lazımdır: RPG studiyası Yaponiyanı ikinci dərəcəli bazar saymamalıdır, Shooter kimi Qərb janrları isə orada prioritet olmamalıdır.



3:1980-ci illərdən 2010-cu illərə qədər bütün dörd onillikdə ən yüksək satış Şimali Amerikaya (NA) aiddir. Bu, NA-nın bir dövrlük uğuru yox, uzunmüddətli üstünlüyü olduğunu göstərir.

NA hər dövrdə əsas gəlir bazarı olub, buna görə uzunmüddətli planlaşdırmada ilk prioritet kimi qalmalıdır.

4:Nintendo hər üç regionda birinci publisher-dir

Nintendo NA-da (~815), EU-da (~418) və JP-də (~454 milyon ədəd) birinci yerdədir. Yaponiya bazarı EU-dan kiçik olsa da, Nintendo orada EU-dakından çox satıb.

Nintendo-nun gücü bir regiona bağlı deyil, bu isə riski azaldır. Yeni publisher-lər onunla birbaşa rəqabət əvəzinə, onun daha zəif olduğu niş janrlara fokuslanmalıdı


9.Conclusion
Bu layihədə video oyun satış datasını təmizləyib janr, platforma, publisher, region və zaman üzrə analiz etdik. Nəticələr göstərdi ki, regionların oyun zövqü fərqlidir və biznes strategiyası da regiona görə qurulmalıdır.
