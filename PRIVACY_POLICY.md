# Privacy Policy for NoteCam

**Effective Date:** November 13, 2026  
**Last Updated:** November 13, 2026  
**Developer:** Pinku Lab (Pinku Nayak)  
**Contact Email:** [pinkunayak01@gmail.com](mailto:pinkunayak01@gmail.com)  
**App:** NoteCam — GPS Field Camera & Notes

---

## 1. Introduction & Overview

Welcome to **NoteCam**, developed and operated by **Pinku Lab** ("we", "our", or "us"), founded and designed by **Pinku Nayak**. 

We respect your privacy and are committed to protecting it. NoteCam is engineered with an **Offline-First Privacy Architecture**. This means that your photos, videos, notes, geographic locations, and metadata belong exclusively to you and remain strictly on your device. We do not operate remote databases or cloud servers to secretly collect, track, store, or sell your personal data.

This Privacy Policy explains how NoteCam handles device permissions, local data storage, user choices, and future advertising practices in full compliance with **Google Play Developer Program Policies**.

---

## 2. Information We Collect and Process (On-Device Only)

NoteCam processes certain information locally on your Android device to provide its core functionality:

### A. Camera & Media Capture
* **What is processed:** Live camera frames, captured high-resolution photographs, videos, and document scans.
* **Purpose:** To allow you to capture photos and videos with customized visual notes, dates, timestamps, and GPS metadata stamps.
* **Storage:** All captured media files are saved locally into your device's isolated application storage or your chosen public storage location via Android's Storage Access Framework (SAF). Media is **never** uploaded to external servers by our app.

### B. Geographic Location (GPS & Telemetry)
* **What is processed:** Precise GNSS latitude, longitude, altitude/elevation, heading, and accuracy metrics.
* **Purpose:** If you enable the Location toggle, NoteCam burns the current GPS coordinates into the on-screen watermark/stamp on your photo or video.
* **User Control:** Location access is **strictly opt-in (disabled by default)**. You can use NoteCam with full camera and note functionality with Location turned completely OFF. Location coordinates are never tracked in the background, never transmitted over the internet, and never compiled into user movement profiles.

### C. Audio & Microphone
* **What is processed:** Audio captured by the device microphone during video recording sessions only.
* **Purpose:** To provide standard audio tracks when you explicitly choose to record a video.
* **Privacy Guard:** The microphone is never accessed in the background and is never monitored outside of an active, user-initiated video recording.

### D. User Notes & Custom Templates
* **What is processed:** Text descriptions, project titles, tags, and custom templates you create.
* **Purpose:** To render clean typographic overlays onto your images and enable local search and organization.
* **Storage:** Persisted locally within an encrypted/isolated SQLite Room database on your device.

---

## 3. Permissions Used & Prominent Disclosures

NoteCam requests only the minimum Android runtime permissions strictly required to perform user-visible camera and field documentation features:

1. **`android.permission.CAMERA`** (Required at point of camera preview):
   * **Purpose:** To display live camera frames, auto-focus, take photos, capture document scans, and record user-directed field video clips.
   * **Policy Compliance:** The camera is activated only while you are actively on the Camera Screen. No background frame capture is ever performed.

2. **`android.permission.ACCESS_FINE_LOCATION` & `android.permission.ACCESS_COARSE_LOCATION`** (Optional, strictly user-controlled):
   * **Prominent In-App Disclosure:** NoteCam accesses device location (GNSS satellite coordinates, elevation, and accuracy) **solely** to stamp real-time GPS metadata directly onto your captured photos, videos, and PDF field reports.
   * **Privacy Guarantee:** Location data is processed **100% locally on your device**. NoteCam does **NOT** track your location in the background, does **NOT** transmit your coordinates over the internet, and does **NOT** share or sell location data to any third party or cloud server.
   * **Graceful Degradation:** If you deny location permission or toggle off GPS, NoteCam continues to function with full photo, video, note, and scan capabilities without GPS stamps.

3. **`android.permission.RECORD_AUDIO`** (Optional, video mode only):
   * **Purpose:** Required only if you choose to record video with an audio track. Audio is never accessed during still photo capture or in the background.

*Google Play Compliance Note:* NoteCam declares **NO `android.permission.INTERNET`** and requests **NO background location (`ACCESS_BACKGROUND_LOCATION`)**, **NO untyped foreground services (`FOREGROUND_SERVICE`)**, and **NO SMS/Call/Contacts access**.

---

## 4. 100% Ad-Free, Zero Trackers & Zero Advertising ID

* **100% Ad-Free:** NoteCam contains **zero commercial advertisements** (no banners, no interstitials, no rewarded video ads).
* **Zero Advertising Identifiers:** NoteCam does not access, collect, transmit, or utilize the Google Advertising ID (`AAID`) or any device fingerprinting identifiers.
* **Zero Third-Party SDKs:** We do not bundle third-party analytics trackers, behavioral profiling engines, or data brokers.
* **Offline-First Guarantee:** Because NoteCam contains no internet permission, your photos, notes, client names, project coordinates, and inspection reports cannot be secretly leaked or transmitted off your device.

---

## 5. Third-Party Services & Analytics

* **No Secret Tracking:** NoteCam does not embed third-party analytics trackers, crash data brokers, or marketing telemetry SDKs in its production releases.
* **External Sharing:** When you tap "Share", "Print", or "Open In", NoteCam utilizes native Android `Intent` and `FileProvider` mechanisms. Content is transferred only to the specific application (e.g., WhatsApp, Gmail, Google Drive, Print Service) that you manually choose.

---

## 6. Data Retention, Control & Deletion

Because all your data is stored locally on your device:
* **Immediate Deletion:** Deleting a photo or note within NoteCam immediately and permanently purges the file and its SQLite record from your device storage.
* **Complete App Reset:** You can erase all NoteCam data at any time via Android System Settings:  
  `Settings > Apps > NoteCam > Storage & Cache > Clear Storage`.
* **Uninstalling:** Uninstalling NoteCam permanently removes all application databases, configuration preferences, and sandboxed photos from your device.

---

## 7. Children's Privacy (COPPA Compliance)

NoteCam does not knowingly collect or solicit any personal identifiable information from children under the age of 13. As NoteCam operates entirely offline without user account creation or remote servers, no children's data is ever gathered or stored by Pinku Lab.

---

## 8. Security Measures

We enforce rigorous security standards within the NoteCam architecture:
* Sandboxed file paths preventing unauthorized access from other installed applications.
* Protection against path traversal and ZIP-slip vulnerabilities during backup and restore.
* SHA-256 cryptographic verification checksums for every captured original and rendered photo.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in our practices or applicable legal and regulatory requirements. When changes are made, the "Last Updated" date at the top of this document will be revised, and the updated policy will be accessible directly within the app settings and our public documentation.

---

## 10. Developer Contact & Inquiries

If you have questions, feedback, or inquiries regarding this Privacy Policy or NoteCam, please contact us:

* **Developer Entity:** Pinku Lab
* **Designer & Founder:** Pinku Nayak
* **Official Support Email:** [pinkunayak01@gmail.com](mailto:pinkunayak01@gmail.com)
* **Tagline:** Ideas → Apps → Reality
