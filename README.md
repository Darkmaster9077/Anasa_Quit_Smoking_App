# Anasa_Quit_Smoking_App — Android test APK

This public repository contains the installable Android app only. The application source code remains in the private repository.

## Download

Download [Anasa-1.6.1.apk](https://github.com/Darkmaster9077/Anasa_Quit_Smoking_App/raw/refs/heads/main/Anasa-1.6.1.apk) and open it on an Android phone. Android may ask you to allow installation from the app used to open the file. Only install it if you trust the source.

- Version: 1.6.1 (version code 8)
- Android package: `gr.anasa.quit`
- Languages: Greek and English
- SHA-256: `37107f028bc2d85a3461d2b2d35239c7752532d990600e491da37e9b1cda1166`

The app stores profile and tracking information locally on the device. Estimates are informational and are not medical advice.

## Latest patch — Hourly cigarette log

A patched web build with the new **hourly cigarette log** feature is available as a drop-in replacement for the Capacitor `public/` folder:

[anasa-web-patched.zip](https://github.com/Darkmaster9077/Anasa_Quit_Smoking_App/raw/refs/heads/main/anasa-web-patched.zip)

What it adds:
- Records each cigarette with date and time whenever the user taps "Κάπνισα ένα τσιγάρο".
- New "Ανά ώρα" (Hourly) view accessible from the floating action button.
- Per-day timeline showing time of each cigarette and the gap from the previous one.
- Daily stats: total count, average gap, shortest gap.
- 24-hour bar chart distribution.
- Date navigation (previous / next day).
- CSV export (`anasa-hourly-YYYY-MM-DD.csv`).
- Bilingual (Greek / English), matching the rest of the app.

Data stays on the device: the log is stored inside the existing `anasa-data` localStorage object.

## Ελληνικά

Κατέβασε το [Anasa-1.6.1.apk](https://github.com/Darkmaster9077/Anasa_Quit_Smoking_App/raw/refs/heads/main/Anasa-1.6.1.apk) και άνοιξέ το σε Android κινητό. Το Android ίσως ζητήσει να επιτρέψεις εγκατάσταση από την εφαρμογή που άνοιξε το αρχείο. Εγκατέστησέ το μόνο εφόσον εμπιστεύεσαι την πηγή.

- Έκδοση: 1.6.1 (version code 8)
- Αναγνωριστικό Android: `gr.anasa.quit`
- Γλώσσες: Ελληνικά και Αγγλικά
- SHA-256: `37107f028bc2d85a3461d2b2d35239c7752532d990600e491da37e9b1cda1166`

Τα στοιχεία προφίλ και οι μετρήσεις αποθηκεύονται τοπικά στη συσκευή. Οι εκτιμήσεις είναι ενημερωτικές και δεν αποτελούν ιατρική συμβουλή.

## Τελευταία αλλαγή — Καταγραφή ανά ώρα

Μία διορθωμένη έκδοση του web layer με τη νέα λειτουργία **καταγραφής ανά ώρα** είναι διαθέσιμη ως drop-in αντικατάσταση του φακέλου `public/` του Capacitor:

[anasa-web-patched.zip](https://github.com/Darkmaster9077/Anasa_Quit_Smoking_App/raw/refs/heads/main/anasa-web-patched.zip)

Τι προσθέτει:
- Καταγράφει κάθε τσιγάρο με ημερομηνία και ώρα όταν ο χρήστης πατάει «Κάπνισα ένα τσιγάρο».
- Νέα οθόνη «Ανά ώρα» προσβάσιμη από το κυπαρίσσι κουμπί δράσης.
- Χρονοδιάγραμμα ανά ημέρα: ώρα κάθε τσιγάρου και διάστημα από το προηγούμενο.
- Ημερήσια στατιστικά: συνολικός αριθμός, μέσο διάστημα, συντομότερο διάστημα.
- Διάγραμμα κατανομής ανά ώρα (24ωρο).
- Πλοήγηση ανά ημερομηνία (προηγούμενη / επόμενη μέρα).
- Εξαγωγή CSV (`anasa-hourly-YYYY-MM-DD.csv`).
- Δίγλωσσο (Ελληνικά / Αγγλικά), όπως και η υπόλοιπη εφαρμογή.

Τα δεδομένα παραμένουν στη συσκευή: το ημερολόγιο αποθηκεύεται μέσα στο υπάρχον αντικείμενο `anasa-data` του localStorage.
