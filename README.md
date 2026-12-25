<img src=".github/banner.jpg" alt="Arkademi App above a video scrubber: two lessons saved, three still to download" width="100%">

# Arkademi App

A Flutter player for one video course, made so you can keep watching without a connection. Every lesson has a "Tonton Offline" (watch offline) button.

**How does offline work?**
The button saves the lesson to the phone, changes to "Tersimpan" (saved), and from then on the lesson plays from disk. Tap it again to delete the file. The lesson list itself is loaded from the internet each time.

**Which course?**
Whatever `engineer-test-eight.vercel.app` returns. It is a test API with a single course, shown as a list of sections and lessons with their length and your progress.

**What can the player do?**
Play, pause, start over and skip 10 seconds ahead. It runs on VLC.

**What is still open?**
- The Sebelumnya and Selanjutnya buttons (previous and next) and the Ikhtisar and Lampiran tabs are placeholders
- Deleting one saved lesson also clears the list of saved lessons, so the others show as not saved after a restart

**Are the downloads encrypted?**
No. There is an AES helper in `lib/domain/services/encryption.dart`, but it is switched off, so files are saved as plain MP4.

**How do I run it?**
`flutter pub get`, then `flutter run`. The unit and widget tests run with `flutter test`.

Built with `flutter_bloc`, `dio`, `get_it`, `flutter_vlc_player` and `flutter_secure_storage`.
