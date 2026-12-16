# 中文 ចិន–ខ្មែរ (华文 ភាគ១–១២)

កម្មវិធីរៀនពាក្យចិន–ខ្មែរ។ ទិន្នន័យ និងកម្មវិធីមេរត់លើ **Google Apps Script**។
ចំណែក repo នេះគឺជា "សំបក" (PWA) សម្រាប់ដាក់លើ **GitHub Pages** ដើម្បីឱ្យអាចតំឡើងលើទូរស័ព្ទ ដូច app ពិតប្រាកដ មាន icon ស្អាត និងបើកពេញអេក្រង់។

## រចនាសម្ព័ន្ធ
```
index.html              ← ទំព័រសំបក (បើក Apps Script ពេញអេក្រង់ + splash logo)
manifest.webmanifest    ← ឈ្មោះ app, ពណ៌, icon
sw.js                   ← service worker (cache តែសំបក)
icons/                  ← logo.svg, icon-192/512.png, maskable, apple-touch-icon, favicon
apps-script/            ← Code.gs និង Index.html (កូដរបស់ Apps Script សម្រាប់បម្រុងទុក)
.nojekyll
```

## ដាក់លើ GitHub Pages
1. បង្កើត repository ថ្មីលើ GitHub (ឧ. `huawen-app`) ជា **Public**។
2. ចុច **Add file → Upload files** ហើយអូសយកឯកសារ និងថត **ទាំងអស់** ក្នុងថតនេះ (រួមទាំង `.nojekyll`) → **Commit changes**។
3. ចូល **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **(root)** → **Save**។
4. រង់ចាំ ១–២ នាទី ទំព័ររបស់អ្នកនឹងនៅ `https://<ឈ្មោះអ្នកប្រើ>.github.io/huawen-app/`។

## តំឡើងលើទូរស័ព្ទ
- **Android (Chrome):** បើកតំណ → ម៉ឺនុយ ⋮ → **Install app** / **Add to Home screen**។
- **iPhone (Safari):** បើកតំណ → ប៊ូតុង Share → **Add to Home Screen**។

## ពេលកែ Apps Script
- ប្រើ **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy** ដើម្បីឱ្យតំណ `/exec` នៅដដែល។ (កុំជ្រើស "New deployment" ព្រោះតំណនឹងប្តូរ)។
- ប្រសិនបើតំណប្តូរ សូមកែតែបន្ទាត់ `APP_URL` ក្នុង `index.html`។

## ចំណាំ
- Apps Script ត្រូវកំណត់ **Who has access: Anyone** ទើបបើកក្នុង iframe បានដោយមិនចាំបាច់ចូលគណនី Google។
- ប្រសិនបើបង្ហាញអេក្រង់ស ឬមិនផ្ទុក ចុចប៊ូតុង **"បើកដោយផ្ទាល់"** ដែលលេចឡើងក្រោយ ៩ វិនាទី។
