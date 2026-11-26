<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,40:7C3AED,75:EC4899,100:F43F5E&height=210&section=header&text=Mood-Aware%20AI%20Wellness&fontSize=44&fontColor=F8FAFC&fontAlignY=38&desc=Personalized%20Nutrition%20%2B%20Activity%20Recommendations%20%E2%80%A2%20Flutter%20%C2%B7%20FastAPI%20%C2%B7%20PyTorch&descSize=15&descAlignY=62&animation=fadeIn" width="100%" alt="Mood-Aware AI Wellness Banner" />

<br/>

<a href="https://github.com/yorukokan/ai-powered-mood-analysis-personalized-nutrition-activity-recommendation">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=900&color=EC4899&center=true&vCenter=true&width=780&lines=AI+Facial+Emotion+Analysis+%2B+Emoji+Hybrid+Fusion;Health-Filtered+Nutrition+%2B+Activity+Recommendations;Yapay+Zeka+Destekli+Duygu+Analizi+ve+Kisisel+Oneri+Sistemi;Flutter+%C2%B7+FastAPI+%C2%B7+Transformers+%C2%B7+PostgreSQL+%C2%B7+Firebase" alt="Typing SVG" />
</a>

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/Flutter-Mobile_App-02569B?style=for-the-badge&logo=flutter&logoColor=white&labelColor=0B0F19" alt="Flutter" />
  <img src="https://img.shields.io/badge/FastAPI-Backend_API-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=0B0F19" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Transformers-Emotion_AI-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black&labelColor=0B0F19" alt="Transformers" />
  <a href="https://github.com/yorukokan">
    <img src="https://img.shields.io/badge/GitHub-yorukokan-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=0B0F19" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/okanyoruk">
    <img src="https://img.shields.io/badge/LinkedIn-Okan_Yoruk-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0B0F19" alt="LinkedIn" />
  </a>
  <a href="mailto:okanyoruk.tr@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0B0F19" alt="Email" />
  </a>
</p>

</div>

---

## 🎯 Overview · Proje Özeti

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🇬🇧 English</h3>
      <p>
        <b>AI-Powered Mood Analysis &amp; Personalized Nutrition / Activity Recommendation</b> (<code>ddgyaosproje</code>) is a full-stack mobile wellness application that brings emotional state directly into daily health recommendations.
      </p>
      <p>
        Users can check in with <b>12 mood emojis</b> and optionally capture or upload a face photo. The FastAPI backend detects and crops faces with <b>OpenCV Haar Cascades</b> (<code>haarcascade_frontalface_default.xml</code>), loads RGB images via <b>Pillow (<code>PIL.Image</code>)</b>, classifies 7 FER-2013 facial emotions using a local <b>Hugging Face Transformers (<code>pipeline("image-classification")</code>) + PyTorch</b> model, blends the AI prediction with the selected emoji through a <b>7×12 Hybrid Decision Matrix</b>, fetches science-backed nutrition &amp; activity items from <b>PostgreSQL</b>, and dynamically filters out items conflicting with the user's allergies, sensitivities, diseases, or special conditions stored in <b>Firebase Firestore</b>.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🇹🇷 Türkçe</h3>
      <p>
        <b>Duygu Durumu Analizi ile Kişiselleştirilmiş Beslenme ve Aktivite Öneri Uygulaması</b> (<code>ddgyaosproje</code>), fiziksel sağlık verilerinin yanında kullanıcının anlık zihinsel durumunu da öneri sürecine dahil eden uçtan uca bir mobil sağlık uygulamasıdır.
      </p>
      <p>
        Kullanıcılar <b>12 farklı emoji</b> arasından seçim yapabilir ve isterlerse kamera/galeri üzerinden yüz fotoğrafı ekleyebilir. FastAPI backend katmanı; <b>OpenCV Haar Cascade</b> (<code>haarcascade_frontalface_default.xml</code>) ile yüzü kırpar, <b>Pillow (<code>PIL.Image</code>)</b> ile RGB dönüşümü yapar, yerel <b>Hugging Face Transformers (<code>pipeline("image-classification")</code>) + PyTorch</b> modeliyle 7 FER-2013 duygu sınıfını tahmin eder, sonucu <b>7×12 Hibrit Karar Matrisi</b> ile emoji seçimiyle harmanlar, <b>PostgreSQL</b> üzerinden bilimsel açıklamalı besin ve aktivite önerilerini çeker ve kullanıcının <b>Firebase Firestore</b>'daki alerji, hassasiyet, hastalık ve özel durumlarına göre filtreleyerek sunar.
      </p>
    </td>
  </tr>
</table>

---

## ✨ Key Features · Öne Çıkan Özellikler

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 Hybrid Facial AI + Emoji Fusion</h4>
      <p>
        <b>EN:</b> Detects faces via OpenCV (<code>haarcascade_frontalface_default.xml</code>), converts cropped images with <code>PIL.Image</code>, runs a local Hugging Face <code>transformers</code> <code>image-classification</code> pipeline across 7 FER-2013 classes (<code>angry</code>, <code>disgust</code>, <code>fear</code>, <code>happy</code>, <code>sad</code>, <code>surprise</code>, <code>neutral</code>), and merges them with 12 user emojis into 11 actionable wellness states. Falls back cleanly to emoji-only mode when no photo is provided.<br/>
        <b>TR:</b> OpenCV ile yüz kırpma, Pillow ile görüntü hazırlama ve yerel Hugging Face <code>transformers</code> pipeline ile 7 sınıflı duygu tahminini, 12 manuel emoji seçimiyle 7×12 hibrit matriste birleştirerek 11 proje duygu durumuna dönüştürür. Fotoğraf seçilmezse yalnızca emoji ile sorunsuz çalışır.
      </p>
      <code>Backend/model/fer_ready_model.py</code> · <code>Backend/logic/decision_engine.py</code>
    </td>
    <td width="50%" valign="top">
      <h4>🛡️ Health-Aware Recommendation Filtering</h4>
      <p>
        <b>EN:</b> Automatically excludes foods and activities that clash with a user's allergies, sensitivities, chronic diseases, or special conditions (including custom user-added tags) by matching Firestore preferences sent in <code>health_data</code> against PostgreSQL array columns.<br/>
        <b>TR:</b> Kullanıcının Firestore'da saklanan ve <code>health_data</code> ile gönderilen alerji, hassasiyet, hastalık ve özel durumlarını (özel eklenen etiketler dahil) PostgreSQL'deki <code>icerik_etiketleri</code>, <code>riskli_hastaliklar</code> ve <code>ozel_durum_uyarisi</code> dizileriyle karşılaştırarak güvenli öneriler üretir.
      </p>
      <code>Backend/main.py</code> · <code>Flutter/lib/screens/health_preferences_screen.dart</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🍽️ Science-Backed Food &amp; Activity Cards</h4>
      <p>
        <b>EN:</b> Interactive card decks for both nutrition and activity recommendations featuring allergen/safety badges, detailed scientific benefits, consumption/application guidance, instant completion tracking, and one-tap addition to the daily plan.<br/>
        <b>TR:</b> Besin ve aktivite önerilerini alerjen/uyarı rozetleri, bilimsel fayda detayları, tüketim/uygulama rehberleri, "Tamamladım" kaydı ve "Planıma Ekle" aksiyonlarıyla etkileşimli kart yığınları halinde sunar.
      </p>
      <code>Flutter/lib/screens/food_suggestion_screen.dart</code> · <code>activity_suggestion_screen.dart</code>
    </td>
    <td width="50%" valign="top">
      <h4>📅 Daily Plan, Streaks &amp; End-of-Day Review</h4>
      <p>
        <b>EN:</b> Tracks today's added food and activity tasks with a live completion progress bar, plus a 9-emoji end-of-day reflection that atomically updates consecutive daily streaks via Firestore transactions.<br/>
        <b>TR:</b> Günlük plana eklenen önerileri canlı ilerleme çubuğuyla takip eder; 9 emojili gün sonu değerlendirmesiyle Firestore transaction kullanarak günlük kullanım serisini (<code>streakCount</code>) günceller.
      </p>
      <code>Flutter/lib/screens/daily_plan_screen.dart</code> · <code>end_day_review_screen.dart</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 Dual-Line Weekly Mood Analytics</h4>
      <p>
        <b>EN:</b> Custom-painted weekly chart (<code>ChartPainter</code>) comparing intraday mood analyses against end-of-day evaluations, alongside daily check-in counts, weekly completion rate, food vs. activity breakdown, and top completed items.<br/>
        <b>TR:</b> Gün içi duygu analizleri ile gün sonu değerlendirmelerini karşılaştıran özel çizimli haftalık grafik (<code>ChartPainter</code>), günlük kontrol sayısı, haftalık görev başarısı ve "Sana İyi Gelenler" özetini gösterir.
      </p>
      <code>Flutter/lib/screens/statistics_screen.dart</code>
    </td>
    <td width="50%" valign="top">
      <h4>🔔 Scheduled Local Reminders &amp; Profile</h4>
      <p>
        <b>EN:</b> Timezone-aware daily local notifications at <b>10:00</b> (morning mood check), <b>18:00</b> (daily plan), and <b>21:00</b> (end-of-day review), customizable per user alongside Firebase Auth, password reset, and DiceBear avatars.<br/>
        <b>TR:</b> Saat dilimi destekli yerel bildirimlerle <b>10:00</b> (mood), <b>18:00</b> (plan) ve <b>21:00</b> (gün sonu) hatırlatmaları, kullanıcıya özel aç/kapa ayarları, Firebase Auth ve DiceBear avatar seçimi sunar.
      </p>
      <code>Flutter/lib/services/notification_service.dart</code> · <code>profile_screen.dart</code>
    </td>
  </tr>
</table>

---

## 🏗️ Architecture · Mimari

```text
+-------------------------------------------------------------------------+
|                       FLUTTER MOBILE APP (Dart)                         |
|  AuthGate -> HomeScreen -> MoodSelectionScreen (12 Emojis + Camera/Img) |
|  ResultScreen -> Recommendations -> Food / Activity Detail -> DailyPlan |
|  EndDayReview -> StatisticsScreen (ChartPainter) -> Profile & Settings  |
+-------------------+---------------------------------+-------------------+
                    |                                 |
                    | Firebase SDK                    | HTTP Multipart POST
                    | (Auth + Firestore)              | /analyze-emotion
                    v                                 | (file?, emoji, health_data)
+--------------------------------------+              v
|           FIREBASE CLOUD             |  +-------------------------------------------+
|  * Firebase Auth (Email/Password)    |  |            FASTAPI BACKEND                |
|  * Firestore Collections:            |  |             Backend/main.py               |
|    - users (healthPreferences,       |  +---------------------+---------------------+
|      streakCount, notifications)     |                        |
|    - moodHistory                     |        1. Face Crop & AI Prediction (optional)
|    - dailyPlans                      |           Backend/model/fer_ready_model.py
|    - dailyEvaluations                |           (OpenCV Haar Cascade + PIL.Image +
|    - completedRecommendations        |            Transformers image-classification)
+--------------------------------------+                        |
                                                                v
                                                2. Hybrid 7x12 Decision Matrix
                                                   Backend/logic/decision_engine.py
                                                                |
                                                                v
                                                3. Normalize & Map to DB ID (0..10)
                                                   Backend/logic/db_emotion_mapper.py
                                                                |
                                                                v
                                                4. Fetch & Health-Filter Results
                                                   Backend/db/queries.py -> PostgreSQL
                                                   (besin_onerileri, aktivite_onerileri)
                                                   + filter_foods() / filter_activities()
                                                                |
                                                                v
                                                5. JSON Response -> Flutter ResultScreen
```

### 📡 Backend API Reference · API Referansı

| Method | Endpoint | Parameters · Parametreler | Description · Açıklama |
|---|---|---|---|
| `GET` | `/` | — | Service heartbeat · Servis durum mesajı (`{"message": "Backend çalışıyor"}`) |
| `GET` | `/health` | — | Health check · Sağlık kontrolü (`{"status": "ok"}`) |
| `POST` | `/analyze-emotion` | `emoji` (Form, required), `file` (File, optional), `health_data` (Form JSON string, default `"{}"`) | Runs optional facial AI + hybrid matrix + PostgreSQL lookup + health filtering |

Actual JSON response shape from `Backend/main.py` & `Backend/db/queries.py`:

```json
{
  "success": true,
  "filename": "photo.jpg",
  "selected_emoji": "😬",
  "model_result": {
    "emotion": "angry",
    "confidence": 0.8912,
    "all_results": [
      { "label": "angry", "score": 0.8912 },
      { "label": "neutral", "score": 0.0641 }
    ]
  },
  "final_emotion": "yüksek_stres",
  "duygu_id": 0,
  "food_recommendations": [
    {
      "id": 1,
      "isim": "Bitter Çikolata",
      "kart_kisa_aciklama": "Magnezyum ve flavonoid içeriğiyle stres yanıtını destekler.",
      "bilimsel_fayda_detay": "...",
      "tuketim_onerisi": "...",
      "gorsel_url": "assets/images/foods/bitter_cikolata.jpg",
      "icerik_etiketleri": ["kafein"],
      "riskli_hastaliklar": ["reflü"],
      "ozel_durum_uyarisi": [],
      "type": "food"
    }
  ],
  "activity_recommendations": [
    {
      "id": 1,
      "isim": "Tempolu Yürüyüş",
      "kart_kisa_aciklama": "Kortizol seviyesini dengelemeye yardımcı olur.",
      "bilimsel_fayda_detay": "...",
      "uygulama_onerisi": "...",
      "gorsel_url": "assets/images/activities/yuruyus.jpg",
      "riskli_hastaliklar": [],
      "ozel_durum_uyarisi": [],
      "type": "activity"
    }
  ]
}
```

### 🗄️ PostgreSQL Emotion Mapping · Duygu ID Eşleştirmesi

Mapped in `Backend/logic/db_emotion_mapper.py` and queried via `Backend/db/queries.py`:

| `duygu_id` | Emotion Key · Duygu Anahtarı | Mapped Emojis · Eşleşen Emojiler |
|---|---|---|
| `0` | `yuksek_stres` | 😬 |
| `1` | `ofke_gerginlik` | 😠 |
| `2` | `kaygi_anksiyete` | 😕, 🥺 |
| `3` | `dusuk_enerji_yorgunluk` | 🫩 |
| `4` | `motivasyon_eksikligi` | 🫠 |
| `5` | `depresif_huzunlu` | 😞 |
| `6` | `uyku_huzursuzluk` | 🥱 |
| `7` | `odak_eksikligi` | 🤯 |
| `8` | `heyecan_yuksek_enerji` | 😃 |
| `9` | `mutluluk` | ☺️ |
| `10` | `notr_genel_denge` | 🙂 |

---

## 🛠️ Tech Stack · Teknoloji Yığını

<div align="center">

**Mobile · Mobil**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white&labelColor=0D1117)
![Dart](https://img.shields.io/badge/Dart_3.11+-0175C2?style=for-the-badge&logo=dart&logoColor=white&labelColor=0D1117)
![Firebase](https://img.shields.io/badge/Firebase_Auth_%2B_Firestore_%2B_Storage-FFCA28?style=for-the-badge&logo=firebase&logoColor=black&labelColor=0D1117)

<sub>Key Flutter packages (<code>Flutter/pubspec.yaml</code>): <code>firebase_core</code> · <code>firebase_auth</code> · <code>cloud_firestore</code> · <code>firebase_storage</code> · <code>image_picker</code> · <code>http</code> · <code>flutter_local_notifications</code> · <code>timezone</code></sub>

**Backend & AI · Sunucu ve Yapay Zekâ**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=0D1117)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=0D1117)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white&labelColor=0D1117)
![HuggingFace](https://img.shields.io/badge/Hugging_Face_Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black&labelColor=0D1117)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white&labelColor=0D1117)
![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=0D1117)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white&labelColor=0D1117)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white&labelColor=0D1117)

**Database · Veri Tabanı**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white&labelColor=0D1117)

</div>

---

## 📂 Project Structure · Proje Yapısı

```text
ai-powered-mood-analysis-personalized-nutrition-activity-recommendation/
├── Backend/
│   ├── main.py                              # FastAPI app (/, /health, /analyze-emotion & health filters)
│   ├── requirements.txt                     # Python dependencies (install transformers separately too)
│   ├── db/
│   │   ├── database.py                      # PostgreSQL connection (psycopg2)
│   │   └── queries.py                       # SQL queries for besin_onerileri & aktivite_onerileri
│   ├── logic/
│   │   ├── decision_engine.py               # 12-emoji map & 7x12 hybrid fusion matrix
│   │   └── db_emotion_mapper.py             # Turkish normalization & emotion -> DB ID (0..10)
│   └── model/
│       └── fer_ready_model.py               # OpenCV Haar Cascade face crop + PIL + Transformers pipeline
│                                            # (expects local weights in local_emotion_model/, gitignored)
├── Flutter/
│   ├── pubspec.yaml                         # Flutter/Dart package manifest (ddgyaosproje)
│   └── lib/
│       ├── main.dart                        # Firebase & Notification init + AuthGate
│       ├── theme/
│       │   └── app_theme.dart               # AppColors, AppShadows & Material light theme
│       ├── services/
│       │   ├── auth_service.dart            # Firebase Auth + initial Firestore user profile
│       │   ├── user_service.dart            # Current user Firestore fetcher
│       │   └── notification_service.dart    # Daily 10:00 / 18:00 / 21:00 local notifications
│       ├── widgets/
│       │   ├── app_bottom_nav_bar.dart      # 4-tab bottom navigation bar
│       │   └── app_image.dart               # Asset image widget with fallback placeholder
│       └── screens/
│           ├── login_screen.dart            # Email/password login
│           ├── register_screen.dart         # New account registration
│           ├── home.dart                    # Home dashboard, streak & end-of-day card
│           ├── mood_selection.dart          # 12-emoji selector + camera/gallery + API call
│           ├── result_screen.dart           # AI vs. emoji comparison & fused final emotion
│           ├── recommendations_screen.dart  # Nutrition & activity overview cards
│           ├── food_suggestion_screen.dart  # Interactive nutrition card deck
│           ├── food_detail_screen.dart      # Food scientific benefit, advice & add to plan
│           ├── activity_suggestion_screen.dart  # Interactive activity card deck
│           ├── activity_detail_screen.dart  # Activity scientific benefit, guide & add to plan
│           ├── daily_plan_screen.dart       # Today's checklist & completion progress bar
│           ├── end_day_review_screen.dart   # 9-emoji daily reflection & streak transaction
│           ├── statistics_screen.dart       # Dual-line weekly mood ChartPainter & metrics
│           ├── profile_screen.dart          # DiceBear avatars, profile edit & password reset
│           ├── health_preferences_screen.dart   # Allergies, sensitivities, diseases & conditions
│           └── notification_settings_screen.dart # Per-reminder notification toggles
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started · Kurulum ve Çalıştırma

### 1. Clone the Repository · Repoyu Klonla

```bash
git clone https://github.com/yorukokan/ai-powered-mood-analysis-personalized-nutrition-activity-recommendation.git
cd ai-powered-mood-analysis-personalized-nutrition-activity-recommendation
```

### 2. PostgreSQL Database Setup · Veri Tabanı Kurulumu

Create the required tables matching `Backend/db/queries.py` in your local PostgreSQL instance (configured in `Backend/db/database.py` as `host=localhost`, `port=5432`, `database=postgres`, `user=postgres`):

```sql
CREATE TABLE duygular (
    label_id INTEGER PRIMARY KEY,
    duygu_adi VARCHAR(50) NOT NULL,
    beslenme_genel_ozet TEXT,
    aktivite_genel_ozet TEXT
);

CREATE TABLE besin_onerileri (
    id SERIAL PRIMARY KEY,
    duygu_id INTEGER REFERENCES duygular(label_id),
    isim VARCHAR(100) NOT NULL,
    kart_kisa_aciklama TEXT,
    bilimsel_fayda_detay TEXT,
    tuketim_onerisi TEXT,
    gorsel_url TEXT,
    icerik_etiketleri TEXT[],
    riskli_hastaliklar TEXT[],
    ozel_durum_uyarisi TEXT[]
);

CREATE TABLE aktivite_onerileri (
    id SERIAL PRIMARY KEY,
    duygu_id INTEGER REFERENCES duygular(label_id),
    isim VARCHAR(100) NOT NULL,
    kart_kisa_aciklama TEXT,
    bilimsel_fayda_detay TEXT,
    uygulama_onerisi TEXT,
    gorsel_url TEXT,
    riskli_hastaliklar TEXT[],
    ozel_durum_uyarisi TEXT[]
);
```

### 3. Backend Setup · Backend Kurulumu

> [!IMPORTANT]
> Before launching `uvicorn`, note three repository-specific requirements:
> 1. **Package namespace (`app.*`):** `Backend/main.py` and `Backend/db/queries.py` import `app.model`, `app.logic`, and `app.db`, while the directories sit directly inside `Backend/`. Create a local symlink (`ln -s . app` on macOS/Linux) or move `model/`, `logic/`, and `db/` into `Backend/app/` so Python resolves `app.*` imports without `ModuleNotFoundError`.
> 2. **Transformers package:** `Backend/model/fer_ready_model.py` imports `transformers`, which is not listed in `Backend/requirements.txt` — install it explicitly (`pip install transformers`).
> 3. **Local AI model weights:** Large model weights (`Backend/model/local_emotion_model/`, `*.safetensors`, `*.pt`, `*.pth`, `*.h5`, `*.onnx`) are excluded via `.gitignore`. Download a FER-2013 7-class Hugging Face image-classification model (with `config.json`, preprocessor config, and weights) into `Backend/model/local_emotion_model/` before starting the server.

```bash
cd Backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install transformers
ln -s . app                     # Resolves `from app.* import ...` imports locally
uvicorn main:app --reload
```

Interactive Swagger UI · Swagger Dokümantasyonu:

```text
http://127.0.0.1:8000/docs
```

### 4. Flutter Mobile App · Flutter Mobil Uygulama

> [!IMPORTANT]
> Firebase config files (`Flutter/android/app/google-services.json`, `Flutter/ios/Runner/GoogleService-Info.plist`, `Flutter/lib/firebase_options.dart`) are gitignored for security. Add your own Firebase project credentials before running. If testing on a physical device or Android emulator, update `baseUrl` in `Flutter/lib/screens/mood_selection.dart` (default: `http://127.0.0.1:8000`; use `http://10.0.2.2:8000` for Android Emulator).

```bash
cd Flutter
flutter pub get
flutter run
```

---

## 👥 Academic Context & Team · Akademik Bilgi ve Ekip

This project is developed within the **Department of Computer Engineering, Faculty of Engineering and Architecture, Necmettin Erbakan University** for the *Computer Engineering Application Design (Bilgisayar Mühendisliği Uygulama Tasarımı)* course.

| Role · Rol | Name · İsim |
|---|---|
| Developer · Geliştirici | **Okan Yörük** |
| Developer · Geliştirici | **Zeynep Çiğdem Şahin** |
| Advisor · Danışman | **Dr. Öğr. Üyesi Ayşe Merve Acılar** |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,40:7C3AED,75:EC4899,100:F43F5E&height=100&section=footer" width="100%" alt="Footer Banner" />

<sub>⚡ <b>Okan Yörük</b> · AI-Powered Mood Analysis &amp; Wellness Recommendations · <a href="https://github.com/yorukokan">github.com/yorukokan</a></sub>

</div>
