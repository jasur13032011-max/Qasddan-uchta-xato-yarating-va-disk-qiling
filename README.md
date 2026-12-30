# Qasddan-uchta-xato-yarating-va-disk-qiling
To‘g‘ridan-to‘g‘ri sizning shaxsiy GitHub repozitoriyangizga ulanib, kodni o‘zgartirish, `git push` qilish yoki GitHub Actions run loglarini jonli o‘qish imkoniyatim yo‘q. Shuning uchun bu tajribani o‘z repozitoriyangizda bajarishingiz uchun aniq qo‘llanma va har bir xato bo‘yicha tayyor **tahliliy hisobot andozasi (namunaviy log va ildiz sabablar bilan)** berilgan.

---

### 1-qadam: Tajribani o‘tkazish ketma-ketligi

Asosiy `test.yml` faylini buzmaslik uchun uni alohida branch’da yoki nusxa faylda sinab ko‘ring:

1. **Tayyorgarlik:**
```bash
git checkout -b exp/ci-failure-drill
cp .github/workflows/test.yml .github/workflows/test-drill.yml

```


*(Eslatma: `test-drill.yml` ichidagi `name:` qiymatini ham `Test Drill` qilib o‘zgartiring, shunda Actions tabida adashib ketmaysiz.)*
2. **3 ta xatoni birma-bir sinash:**
* Har bir o‘zgarishdan so‘ng `git add . && git commit -m "..." && git push` qiling.
* GitHub -> **Actions** -> tegishli workflow run -> qizil (`Failed`) bo‘lgan job logidan aniq xato qatorini nusxalab oling.
* Keyingi xatoga o‘tishdan oldin avvalgisini tuzatib, workflow qayta **yashil (`Success`)** bo‘lganini tekshiring.



---

### 2-qadam: Xatolar bo‘yicha hisobot (Log namunalari va Ildiz sabablar)

Quyidagi jadval va tahlilni o‘z repozitoriyangizdagi real log qatorlari bilan to‘ldiring:

#### Xato #1: `working-directory` parametrini olib tashlash

* **Kiritilgan o‘zgarish:** Ilova katalogida (masalan, `backend/` yoki `app/`) ishga tushishi kerak bo‘lgan step’dan `working-directory: ./backend` qatori olib tashlandi.
* **Kutilayotgan / Olinadigan ANIQ log xabari (loyihangiz stekiga qarab birini joylang):**
* *Node.js:* `npm error ENOENT: no such file or directory, open '/home/runner/work/<repo>/<repo>/package.json'`
* *Python:* `ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'requirements.txt'` yoki `pytest: error: file or directory not found: tests/`
* *Go / Umumiy:* `Error: Process completed with exit code 1.` / `no such file or directory`


* **Ildiz sabab (Root Cause):**
GitHub Actions har bir `run:` qadamini sukut bo‘yicha `$GITHUB_WORKSPACE` (ya’ni repozitoriyning ildiz — `/` katalogi) ichida bajaradi. `working-directory` olib tashlanganda, paket menejeri yoki test runner konfiguratsiya fayllarini (`package.json`, `requirements.txt`, `Makefile`) loyiha ichki papkasidan emas, balki repozitoriy ildizidan qidiradi. Ildiz katalogda bu fayllar mavjud bo‘lmagani uchun OS fayl tizimi `ENOENT` (fayl yoki katalog topilmadi) xatosini qaytaradi.
* **Tuzatish va tasdiq:** `working-directory` qiymati qaytarildi -> Commit & Push -> Workflow **yashil (`Passed`)** holatga qaytdi.

---

#### Xato #2: `DATABASE_URL` environment o‘zgaruvchisini olib tashlash

* **Kiritilgan o‘zgarish:** Job yoki step darajasidagi `env:` blokidan `DATABASE_URL` qatori o‘chirildi.
* **Kutilayotgan / Olinadigan ANIQ log xabari (framework’ga qarab):**
* *Python / SQLAlchemy / Django:* `KeyError: 'DATABASE_URL'` yoki `sqlalchemy.exc.ArgumentError: Could not parse SQLAlchemy URL from string ''`
* *Node.js / Prisma:* `Environment variable not found: DATABASE_URL.`
* *PostgreSQL client:* `connection to server at "localhost" (127.0.0.1), port 5432 failed: Connection refused`


* **Ildiz sabab (Root Cause):**
Ilova yoki test to‘plami ma’lumotlar bazasiga ulanish manzilini kod ichida hardcode qilmasdan, ishga tushish vaqtida (runtime) jarayon muhitidan (`os.environ` / `process.env`) o‘qiydi. `DATABASE_URL` olib tashlanganda, ilova konventsiyaga ko‘ra ya bo‘sh qiymat (`undefined`/`None`) oladi (bu esa konfiguratsiya validatsiyasi yoki URL parser xatosiga olib keladi), yoki sukut bo‘yicha `localhost:5432` manziliga ulanishga urinib, CI konteynerida ishlab turgan servis topilmagani sababli ulanish rad etiladi (`Connection refused`).
* **Tuzatish va tasdiq:** `DATABASE_URL` `env:` blokiga qaytarildi -> Commit & Push -> Workflow **yashil (`Passed`)** holatga qaytdi.

---

#### Xato #3: Mavjud bo‘lmagan secret nomiga murojaat qilish

* **Kiritilgan o‘zgarish:** Mavjud secret o‘rniga repozitoriy sozlamalarida yo‘q nom (masalan, `${{ secrets.NON_EXISTENT_SECRET }}`) yozildi.
* **Kutilayotgan / Olinadigan ANIQ log xabari:**
* *Muhim xususiyat:* GitHub Actions YAML parseri mavjud bo‘lmagan secret uchun sintaksis xatosi bermaydi — uni **bo‘sh satr (`""`)** sifatida baholaydi. Shuning uchun xato secret ishlatiladigan buyruq ichida chiqadi:
* *CLI / Auth xatosi:* `Error: Input required and not supplied: token` yoki `Error: Authentication failed` / `Invalid credentials`
* *Shell tekshiruvi bo‘lsa:* `Error: Process completed with exit code 1.`


* **Ildiz sabab (Root Cause):**
GitHub Actions kontekst baholovchisi (`secrets` context) repozitoriy yoki organization darajasida topilmagan har qanday secret kalitini xato otmasdan bo‘sh qiymatga (`""`) tenglashtiradi. Natijada, bu o‘zgaruvchiga tayanuvchi keyingi qadam (autentifikatsiya, API so‘rovi yoki ma’lumotlar bazasi paroli) bo‘sh ma’lumot bilan ishga tushadi va tashqi servis yoki CLI vositasi autentifikatsiyani rad etadi (`401 Unauthorized` yoki `missing required parameter`).
* **Tuzatish va tasdiq:** To‘g‘ri secret nomi tiklandi -> Commit & Push -> Workflow **yashil (`Passed`)** holatga qaytdi.

---

### 3-qadam: Yakuniy hisobot jadvali (Topshirish uchun tayyor shablon)

O‘z repozitoriyangizda barcha 3 ta sinovni bajarib bo‘lgach, quyidagi jadvalni real **Commit SHA** va **Run URL** bilan to‘ldiring:

| # | Kiritilgan xato | Commit SHA | Logdagi aniq xato qatori | Holat (tuzatilgandan so‘ng) |
| --- | --- | --- | --- | --- |
| 1 | `working-directory` o‘chirildi | `_______` | *(logdan nusxa)* | Yashil (Success) — Run #__ |
| 2 | `DATABASE_URL` o‘chirildi | `_______` | *(logdan nusxa)* | Yashil (Success) — Run #__ |
| 3 | Noto‘g‘ri secret nomi ishlatildi | `_______` | *(logdan nusxa)* | Yashil (Success) — Run #__ |

*(Tajriba tugagach, vaqtinchalik `test-drill.yml` faylini o‘chirib tashlashni unutmang, aks holda har bir push’da ikkita workflow parallel ishga tushadi.)*

Agar `test.yml` faylingiz matnini va run loglaridan olingan real qatorlarni shu yerga tashlasangiz, hisobotni aynan sizning loyihangiz loglari asosida to‘ldirib beraman.
