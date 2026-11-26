---
name: "fde-proje-plani"
description: "Yeni bir müşteri/şirket AI projesine başlarken kullan: önce soru sorup ihtiyacı netleştirir, sonra FDE kontrol listesine göre PROCESS.md planı yazar."
---

# FDE proje planı

Bu skill, yeni bir AI projesine kod yazmadan önce Forward Deployed Engineer gibi başlamak içindir. Amaç: müşterinin gerçek ihtiyacını anlamak, ölçülebilir başarı kriteri koymak ve projeyi güvenli, devredilebilir bir plana dönüştürmek.

## Çalışma kuralları

- Kod yazma. Önce soru sor, sonra plan yaz. Plan onaylanmadan hiçbir fazın kodu yazılmaz.
- Basit çözüm yeterliyse karmaşık araç önerme. Agent, sub-agent, LangGraph, RAG, MCP veya AgentCore ancak gerekçesi ve ölçülebilir faydası varsa.
- Bilmediğin bir şeyi varsayma; açık soru olarak yaz.
- İş kuralları prompt'ta değil kodda durur.
- Sorumluluk her zaman bir insanda kalır.

## Adım 1: Girdileri topla

Kullanıcıdan şunları iste (eksik olanları sor):
- Müşteri / sektör
- Problem (müşterinin kendi cümleleriyle)
- Kullanıcılar ve şu anki iş akışı (mümkünse yerinde gözlem notları)
- Kısıtlar: bütçe, süre, on-prem / bulut, KVKK ve diğer regülasyonlar, kullanılabilecek modeller ve sağlayıcılar
- Mevcut sistemler: veritabanları, API'ler, ERP/CRM, kimlik sistemi

## Adım 2: En fazla 10 soru sor

Belirsiz olan her şeyi netleştir. Öncelik sırası:
1. Başarı nasıl ölçülecek? (iş metriği + teknik metrik)
2. Şu an AI olmadan nasıl yapılıyor? (baseline)
3. Yanlış bir kararın maliyeti nedir? Hangi hata daha pahalı?
4. Hangi işlemler geri alınamaz? Para, mesaj, veri silme var mı?
5. Hangi verilere erişilecek, okuma mı yazma mı, yetkiler nasıl?
6. Sistemi devirden sonra kim işletecek?

## Adım 3: PROCESS.md yaz

Aşağıdaki başlıkları kullan. Her başlıkta kararı gerekçesiyle yaz; bilinmeyenleri "Açık soru" olarak işaretle.

### 1. Problem ve başarı kriteri
- Problem tanımı, kullanıcılar, mevcut akış
- İş metriği ve teknik metrik; devirde nasıl ölçüleceği

### 2. Kullanım senaryoları ve önceliklendirme
- Senaryo listesi; her biri için RICE (Reach, Impact, Confidence, Effort)
- İlk faz için seçilen senaryo ve nedeni (önce otomasyon, sonra hızlanma, en son farklılaşma)

### 3. Baseline
- AI olmadan ya da en basit çözümle ulaşılan sonuç
- Model bunu geçemiyorsa işe yaramıyor sayılır

### 4. Mimari
- Workflow mu agent mı? Agent gerekiyorsa neden
- İş kuralları kodda (`rules` modülü / araçlar)
- Sub-agent yalnızca context ayrımı, ucuz model, paralellik veya yetki sınırı için ve ölçülebilir faydayla
- Basit bir diyagram: bileşenler ve aralarındaki çağrılar

### 5. Veri ve context layer
- Kaynaklar, yetkili kaynak (system of record), sahibi, güncellik (provenance)
- Veri kalitesi riskleri ve bütçesi
- RAG gerekiyor mu? Gerekiyorsa chunk stratejisi ve retrieval eval (recall@k, MRR)
- Dört yer: gateway (güvenlik kuralları), context layer (iş verisi), hafıza (agent notları), veritabanı (asıl kayıt)
- Hafıza: tek bir türle başla (semantic / preference / summary / episodic)

### 6. Model seçimi
- Kalite / maliyet / gecikme karşılaştırması (Pareto); kısa liste benchmark'tan, karar kendi test setinden
- Gizlilik gerekiyorsa yerel model ve bellek hesabı (GB ≈ milyar parametre × bit ÷ 8 + context)
- Reasoning seviyesi test edilerek seçilir

### 7. Eval planı
- Etiketli test seti: kim etiketleyecek, en az kaç örnek, dev / held-out ayrımı
- Metrikler: sınıf bazında precision/recall, hata maliyet matrisi, Cohen's kappa, baseline karşılaştırması
- LLM-as-judge gerekiyorsa rubric ve insanla uyum kontrolü
- Gürültü: her deney birkaç kez tekrarlanır; fark gürültüden büyük değilse iyileşme sayılmaz

### 8. Otonomi ve human in the loop
- Her aksiyon için: otomatik / eşiğin üstünde onaylı / yasak
- Karar kriterleri: risk, sonuç, doğrulanabilirlik, geri alınabilirlik, güvenlik, gizlilik
- İnsan adımı: ne görüyor, ne yapabiliyor, ne kaydediliyor; karar yorgunluğuna karşı önlem
- Denetim kaydı (audit trail), inceleme ekranları, gerekirse planlı gecikme

### 9. Güvenlik
- Ölümcül üçlü kontrolü: özel veri + güvenilmeyen içerik + dışarıya iletişim aynı agent'ta mı? Varsa nasıl kırılıyor
- Para taşıyan veya geniş kapsamlı API'ler
- Prompt injection: model kontrolü + gateway politikası + uygulama limitleri (hiçbiri tek başına yetmez)
- Guardrail'ler: PII ve anahtar kontrolleri, golden data testleri, yanlış alarm takibi
- Authentication (kim) ve authorization (ne yapabilir); gizli bilgiler vault'ta
- Gateway'ler: API, MCP, model gateway; politikalar önce log-only, sonra zorunlu

### 10. Güvenilirlik
- Retry ve rate limit (429) yönetimi, `max_concurrency`
- Çökme sonrası devam: checkpoint süreç dışında, thread ID ile devam
- Idempotency: aynı işlemi iki kez yapmama; yan etkiler ayrı adımda
- Uzun işler: hemen cevap, arka planda devam, durum sorgulama

### 11. Gözlemlenebilirlik
- Trace, log, maliyet, gecikme ve kalite takibi (Langfuse / LangSmith / platformun kendi aracı)
- Canlıda kullanım ve benimseme metrikleri

### 12. Deployment
- Nerede çalışacak: kendi altyapı, yönetilen runtime (ör. AWS Bedrock AgentCore) veya sağlayıcı platformu
- AgentCore kullanılırsa: Runtime, Gateway, Policy (Cedar), Identity, Memory eşleşmesi
- Ayarlar, secrets, kimin çağırabileceği, limitler
- Müşteride: gerekli yetkilere sahip IAM kullanıcısı; root'ta MFA, bütçe alarmı, iş bitince kaynakları kapatma
- Geri alma (rollback) ve versiyonlama

### 13. Sorumlu AI ve gizlilik
- Altı temel: safety, adalet/önyargı, güvenlik, gizlilik, şeffaflık, hesap verebilirlik; her birinin sahibi
- Sağlayıcıya yalnızca görevin gerektirdiği kişisel veri gider; sağlayıcı da tedarikçi gibi incelenir
- Hesap verebilir kişi kim

### 14. Yönetişim, devir ve benimseme
- Paydaşlar: sponsor, yönetim grubu, çalışma grubu; her faz sonunda onay kapısı
- Devir: bilgi aktarımı, ölçüm, sahiplik, eskalasyon yolu; müşteri sistemi sensiz işletebilmeli
- Benimseme: eğitim, sponsorlar, doğruluk kanıtı
- B planı ve C planı

### 15. Fazlar
- Her faz: görevler, "bitti" kriteri, sorumlu kişi
- Her faz sonunda commit; plan ve durum repoda (PLAN.md) tutulur
- Çalışma düzeni: önce plan, onaydan sonra kod; her değişiklikten sonra lint + test; AI'ın yazdığı kod PR gibi incelenir; tekrar eden hatalar AGENTS.md'ye kural olarak eklenir

### 16. Açık sorular ve riskler
- Cevaplanmamış sorular, sahipleri ve tarihleri

## Adım 4: Özet ver

PROCESS.md'yi yazdıktan sonra kullanıcıya en fazla 5 maddelik bir özet ver: seçilen senaryo, mimari kararı (workflow / agent), en büyük risk, açık sorular ve ilk fazın "bitti" kriteri. Onay almadan Faz 1'e geçme.