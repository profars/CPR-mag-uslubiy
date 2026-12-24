# CPR-mag-uslubiy

Ushbu repositoryda Kiberxavfsizlik yo'nalishi magistr talabalari uchun amaliy ishlarni bajarishda foydalaniladigan uslubiy ko'rsatma joylangan.

**Fan:** Kriptografik protokollar  
**Mutaxassislik:** 70610201 – Kriptografiya va kriptoanaliz (magistratura)  
**Mualliflar:** S.M. Bozorov, A.A. Karimov – Muhammad al-Xorazmiy nomidagi TATU, "Kriptologiya" kafedrasi

## Amaliy ishlar

Har bir katalogda bitta amaliy ishning uslubiy ko'rsatmasi (DOCX) va unga tegishli kodlar arxivi (ZIP) joylashgan.

| № | Mavzu | Uslubiy ko'rsatma | Kodlar |
|---|---|---|---|
| 1 | Oracle VM VirtualBox gipervizorini o'rnatish va SPAN+AVISPA vositasini joylashtirish | [DOCX](1-amaliy_ish/1-amaliy_ish_VirtualBox_SPAN_AVISPA.docx) | [ZIP](1-amaliy_ish/1-amaliy_ish_kodlar.zip) |
| 2 | Xavfsizlik protokollarini CAS+ tilida tavsiflash | [DOCX](2-amaliy_ish/2-amaliy_ish_CAS%2B.docx) | [ZIP](2-amaliy_ish/2-amaliy_ish_kodlar.zip) |
| 3 | Xavfsizlik protokollarini HLPSL tilida tavsiflash | [DOCX](3-amaliy_ish/3-amaliy_ish_HLPSL.docx) | [ZIP](3-amaliy_ish/3-amaliy_ish_kodlar.zip) |
| 4 | Oddiy protokollarni HLPSL tilida tavsiflash va SPAN+AVISPA vositalarida tekshirish | [DOCX](4-amaliy_ish/4-amaliy_ish_HLPSL_oddiy_protokollar.docx) | [ZIP](4-amaliy_ish/4-amaliy_ish_kodlar.zip) |
| 5 | Kalit almashish protokollarini HLPSL tilida tavsiflash va SPAN+AVISPA vositalarida tekshirish | [DOCX](5-amaliy_ish/5-amaliy_ish_HLPSL_kalit_almashish.docx) | [ZIP](5-amaliy_ish/5-amaliy_ish_kodlar.zip) |
| 6 | Zamonaviy protokollarni HLPSL tilida tavsiflash va SPAN+AVISPA vositalarida tekshirish | [DOCX](6-amaliy_ish/6-amaliy_ish_HLPSL_zamonaviy_protokollar.docx) | [ZIP](6-amaliy_ish/6-amaliy_ish_kodlar.zip) |
| 7 | Protokollarni ProVerif vositasi yordamida tekshirish | [DOCX](7-amaliy_ish/7-amaliy_ish_ProVerif.docx) | [ZIP](7-amaliy_ish/7-amaliy_ish_kodlar.zip) |
| 8 | Protokollarni Tamarin Prover vositasi yordamida tekshirish | [DOCX](8-amaliy_ish/8-amaliy_ish_Tamarin.docx) | [ZIP](8-amaliy_ish/8-amaliy_ish_kodlar.zip) |

## Kodlarni ishga tushirish

| Fayl turi | Vosita | Ishga tushirish |
|---|---|---|
| `.cas`, `.hlpsl` | SPAN 1.6 + AVISPA (OFMC, CL-AtSe) | SPAN oynasida File menyusi orqali ochiladi, modul tanlanib, Execute bosiladi |
| `.pv` | ProVerif 2.05 | `proverif fayl.pv` |
| `.spthy` | Tamarin Prover 1.10.0 | `tamarin-prover --prove fayl.spthy` |

## Tashqi manbalardan olingan modellar

Quyidagi fayllar vositalar mualliflarining tayyor modellari bo'lib, o'quv maqsadida o'zgartirishsiz joylangan. Ularga asl loyihalarning litsenziya shartlari amal qiladi.

| Fayl | Manba |
|---|---|
| `TLS.hlpsl`, `Kerb-basic.hlpsl` (6-ish) | AVISPA protokollar kutubxonasi, [SPAN 1.6](https://people.irisa.fr/Thomas.Genet/span/) paketi tarkibidan |
| `NeedhamSchroederPK.pv`, `NeedhamSchroederPK-corr.pv` (7-ish) | ProVerif 2.05 distributivi, `examples/pitype/secr-auth` (INRIA, CNRS) |
| `NSPK3.spthy`, `NSLPK3.spthy` (8-ish) | [Tamarin Prover 1.10.0](https://github.com/tamarin-prover/tamarin-prover/tree/1.10.0/examples/classic), `examples/classic` |

1-ishdagi `exercise0`, `exercise1` va NSPK modellari T. Genet'ning "A short SPAN+AVISPA tutorial" qo'llanmasidagi tavsif asosida, 4-ishdagi `NSPK-KS` modeli esa AVISPA qo'llanmasidagi namuna asosida tuzilgan.

## Eslatma

Zaif protokol modellari faqat o'quv maqsadida, izolyatsiyalangan laboratoriya muhitida tahlil qilish uchun mo'ljallangan.
