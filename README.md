# AEGIS · Accessibility Evaluation and Guided Improvement System

[English](#english) · [Türkçe](#türkçe)

**İstanbul Kültür University · Software Development with Standards (SEN0421) · SDS-09**

## English

AEGIS is a local workspace for developers and reviewers who need to investigate web accessibility issues, keep the original evidence and check what changed after a proposed fix. It combines selected WCAG 2.1 Level A and AA checks with a separate record of human observations.

### My contribution

I’m Emre Men. In our six-person team, I was responsible for requirements and standards traceability. I helped define the scope of the audit and connect requirements to WCAG criteria, software modules and verification evidence. A central question in my work was how a reviewer could tell which observations an automated test actually supports.

### An example from the project

A page can have a language tag in the wrong format. AEGIS can propose a narrow correction to an existing declaration. A reviewer still needs to check whether the declared language matches the content.

| Step | Result in the controlled example |
| --- | --- |
| Scan the offline baseline | 6 findings |
| Approve the language-tag adjustment on a local copy and rescan | 5 findings |
| Undo the change and rescan | 6 findings |

The original site stays untouched. The comparison shows that the change is reversible on this example. A finding count alone cannot establish accessibility.

### From a requirement to evidence

| Review question | What AEGIS records | What remains for a person |
| --- | --- | --- |
| Can an image be understood without seeing it? | Selected checks for missing alternatives and the affected element, linked to WCAG 1.1.1 | Judge whether the alternative conveys the intended meaning. |
| Can someone navigate using a keyboard? | Sampled focus behavior and interface test results | Check order, visibility, traps and task completion in context. |
| Does the language declaration match the page? | A proposed adjustment to the format of an existing tag and a comparison, linked to WCAG 3.1.1 | Confirm the actual language. |

### Workflow and technical scope

1. Inspect a bundled example or a permitted public page. The URL workflow examines a limited static representation.
2. Filter findings by impact, criterion or element. Keep the original report available for comparison.
3. Record human observations separately. Untested checks retain their **Not tested** status.
4. Review supported edits on an offline copy. Compare, undo and rescan.
5. Export the saved evidence as JSON or a printable HTML report.

The team used TypeScript, Node.js, Express, Playwright, Chromium, axe-core and SQLite. Our R05 project report records 56 passing automated tests, six example pages and 14 keyboard or responsive interface states. Manual keyboard usability and screen reader testing remained open in that report. AEGIS does not issue a conformance certificate.

## Türkçe

AEGIS, geliştiricilerin ve erişilebilirlik incelemesi yapan kişilerin bir web sayfasındaki sorunları incelemesine, bulguları saklamasına ve önerilen değişiklikleri çevrimdışı bir kopyada denemesine yardımcı olur. Seçili WCAG 2.1 A ve AA ölçütlerini kapsar.

### Projedeki rolüm

Altı kişilik SDS-09 ekibinde gereksinimlerden ve standartların izlenebilirliğinden sorumluydum. Denetimin kapsamını tanımlamaya, gereksinimleri ilgili WCAG ölçütleriyle eşleştirmeye ve her gereksinimin hangi modül ve testle doğrulandığını belgelemeye katkıda bulundum.

### Örnek inceleme

Bir sayfada dil etiketi bulunabilir ama biçimi hatalı olabilir. Kontrollü örnekte yerel kopyadaki dil etiketi düzeltildiğinde bulgu sayısı 6’dan 5’e düştü. Değişiklik geri alınıp sayfa tekrar tarandığında sayı yeniden 6 oldu. Sayfada gerçekten hangi dilin kullanıldığına ise içeriği inceleyen kişi karar veriyor.

### Kullanım ve sınırlar

- Hazır örnekleri veya inceleme izni bulunan herkese açık sayfaları tara.
- Bulguları etki düzeyi, ölçüt ve sayfa öğesine göre filtrele. İlk taramanın kayıtlarını koru.
- İnsan değerlendirmelerini ayrı kaydet. Yapılmayan kontrolleri **Test edilmedi** olarak bırak.
- Desteklenen düzeltmeleri yerel kopyada dene, farkı incele ve gerekirse geri al.
- Sonuçları JSON veya yazdırılabilir HTML olarak dışa aktar.

Proje raporunda 56 otomatik test, altı örnek sayfa ve 14 arayüz durumu için sonuçlar yer alıyor. Gerçek klavye kullanımı ve ekran okuyucu değerlendirmeleri raporda açık bırakıldı. Otomatik tarama tek başına erişilebilirlik uygunluğunu kanıtlamaz.

---

**Portfolio scope** · Project overview and traceability examples by Emre Men, based on the SDS-09 R05 report and AEGIS 1.1.0 documentation. This repository contains documentation only.

[WCAG 2.1 · W3C](https://www.w3.org/TR/WCAG21/)
