# Privacy Policy — Baseline (Private Family Lab Vault)

**Effective Date:** December 10, 2026  
**App Name:** Baseline: Private Lab Vault (`com.blackzshaik.baseline`)  
**Developer:** Blackzshaik  
**Contact:** `[YOUR_SUPPORT_EMAIL]` *(replace with your Google Play Console developer email before publishing)*

---

## 1. Plain-English Summary

Baseline is a **Local-First Private Health Vault**.

- **Your health data never leaves your phone.** All imported lab PDFs, camera scans, extracted biomarker values, family profile names, notes, and exported Doctor Trend PDFs are stored strictly on your device.
- **No cloud accounts or health servers.** Baseline does not require an account, does not sync your medical records to any cloud server, and does not sell, share, or train AI models on your health data.
- **Transparent operational services.** Baseline uses internet connectivity solely for standard app operations — **Google Play Billing** (Pro subscriptions/purchases), and (where enabled) **privacy-safe crash diagnostics**, **anonymous product analytics**, and **user-initiated feedback**. None of these services ever receive your lab reports, biomarker values, or personal health information.

---

## 2. Health Data & On-Device Storage

When you import a printed lab report (PDF or photo) into Baseline:

1. **On-Device Processing Only:** Text extraction, optical character recognition (OCR), password-protected PDF decryption, and biomarker parsing run 100% locally on your device. PDF passwords are used strictly in memory to unlock the document and are never written to disk or transmitted anywhere.
2. **Encrypted Local Vault:** All verified lab observations, family profiles, and report metadata are stored in a local database encrypted with **SQLCipher (AES-256)** using an encryption key protected by the **Android Keystore**. Android OS automatic cloud backup is explicitly disabled (`android:allowBackup="false"`).
3. **Explicit Verification:** Baseline never silently auto-saves extracted numbers. Every extracted value is presented alongside a cropped image of your original report for you to verify before saving.
4. **Encrypted Local Backups (`.baseline`):** If you choose to export a backup, Baseline encrypts your vault locally using **AES-256-GCM** with a passphrase you choose (key derived via **PBKDF2**) and saves it only to the storage location you select via Android's Storage Access Framework. We cannot recover your passphrase or access your backup files.
5. **Doctor-Ready PDF Exports:** Trend summary PDFs are generated locally on your device and are shared only if and when you explicitly share them using Android's system share sheet.

---

## 3. Operational Services & Permissions

While your health records stay strictly on-device, Baseline uses `android.permission.INTERNET` for limited, non-health operational purposes:

- **Google Play Billing:** If you purchase Baseline Pro (Annual subscription or Lifetime unlock), payment processing, receipts, and entitlement status are handled directly by Google Play in accordance with [Google's Privacy Policy](https://policies.google.com/privacy). Baseline does not collect or store your payment card details.
- **Crash Diagnostics (e.g., Firebase Crashlytics, when enabled):** Collects technical crash reports (device model, Android OS version, app version, and anonymized stack traces) strictly to identify and fix app crashes. Crash logs are configured to exclude health data, biomarker values, file names, and patient details.
- **Anonymous Product Analytics (when enabled):** Measures aggregate, non-identifying app usage (such as app launches or screen navigation counts) to improve usability. No health records, lab values, biomarker names, or personally identifiable information are ever logged.
- **User-Initiated Feedback & Alias Requests:** If you choose to contact us for support or submit an unrecognized lab test name ("alias request"), we receive only the information you explicitly choose to send. Please avoid including sensitive personal health details in feedback messages.

### Device Permissions Used
- **Camera / Photo Picker / File Picker (Optional):** Used only when you choose to scan a paper lab report or select a PDF/image from your device.
- **Biometrics (Optional):** Used only if you enable Biometric Vault Lock in Settings; biometric authentication is handled entirely by Android's BiometricPrompt API and Baseline never accesses your fingerprint or face data.

---

## 4. Not a Medical Device

Baseline is a **personal health record organizer** designed to help you store and track your own laboratory reports. Baseline does **not** provide medical advice, clinical interpretations, diagnostic scores, or treatment recommendations. Extracted values are compared solely against the reference range printed on each individual lab report. Always consult a qualified healthcare professional regarding your medical results.

---

## 5. Data Retention & Deletion

Because Baseline stores your health vault exclusively on your device:

- You can delete individual lab reports, biomarker entries, or entire family profiles at any time directly inside the app.
- Uninstalling Baseline from your device permanently deletes the encrypted local database and all stored lab records.
- If you have exported encrypted `.baseline` backup files or Doctor PDFs to your own storage, you control and can delete those files directly.
- For any support emails you have sent us, you may request deletion by emailing `[YOUR_SUPPORT_EMAIL]`.

---

## 6. Children's Privacy

Baseline is intended for adults (**18+**) managing personal and family health records. Baseline does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your jurisdiction).

---

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time (for example, when adding optional operational features). Any updates will be posted on this page with a revised **Effective Date**. Our core commitment — that your lab reports and health data remain strictly on-device — will never change without explicit, opt-in user consent.

---

## 8. Contact Us

If you have any questions about this Privacy Policy or how Baseline protects your privacy, please contact us at:

- **Email:** `[YOUR_SUPPORT_EMAIL]`
- **App Package:** `com.blackzshaik.baseline`
