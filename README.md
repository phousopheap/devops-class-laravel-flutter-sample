# DevOps Conception Class
- Student: [Phou Sopheap]

## Lesson 2: My CI/CD pipeline
- Project: Flutter app (`idg006`) + Laravel API (`idg006_laravel`): "Display Welcome"
- Trigger: Push to practice branch
- Target: Staging (Laravel on port 9000) + test device (Android emulator)

### What the project does
You type a welcome message on a Laravel web page. The Flutter app gets the active message from the Laravel API and shows it on screen.

```
Web page /welcome-messages  ──save──►  SQLite: welcome_messages
                                              │
Flutter DisplayWelcomeScreen ◄── GET /api/welcome (the active message)
```

### Pipeline design
Develop -> Test -> Prepare Release -> Deploy -> Feedback

1. Develop: [action]=build the Laravel backend (migration, `WelcomeMessage` model, web input page, `GET /api/welcome`) and the Flutter screen (model, service, Riverpod provider, `DisplayWelcomeScreen`) | [person]=Developer | [output]=code pushed to the practice branch | [auto/manual]=manual
2. Test: [action]=run `php artisan test` and `flutter test`, then go through the review checklist below | [person]=CI + Developer | [output]=test report (pass/fail) | [auto/manual]=auto (unit tests) + manual (checklist)
3. Prepare Release: [action]=run `php artisan migrate`, set the API base URL (`10.0.2.2:9000` for the emulator, `127.0.0.1:9000` for web/Windows), tag the version (for example `v0.1.0`) | [person]=Group owner | [output]=tagged release, ready to deploy | [auto/manual]=manual
4. Deploy: [action]=start Laravel with `php artisan serve --port=9000` on staging, install the app with `flutter run` on the test device | [person]=Group owner | [output]=app running on staging and the emulator | [auto/manual]=manual
5. Feedback: [action]=the group checks the screen on the device and reports problems as GitHub issues or PR comments | [person]=Group + teacher | [output]=list of fixes for the next change | [auto/manual]=manual

### Controls
- **On test failure:** stop the pipeline. Do not tag or deploy. Fix the code on the branch and push again.
- **Release approval by:** group owner, after the PR is reviewed and all tests pass.
- **After deployment, check:** open `http://127.0.0.1:9000/welcome-messages`, save a message with "Show in app", then pull down to refresh in Flutter. The same title, subtitle, message and colour must appear.
- **If it fails:** go back to the last working tag (`git checkout <previous-tag>`) and deploy that version again. Then open an issue.
- **Feedback for the next change:** add a GitHub Actions workflow so `php artisan test` and `flutter test` run on every push.

### Review checklist (Test stage)
- [ ] Add a message on the web page → it appears in the phone preview
- [ ] Flutter screen shows the same title, subtitle, message and colour
- [ ] Change the message → pull down in Flutter → the new text appears
- [ ] Mark another message "Show in app" → Flutter switches to it
- [ ] Delete all messages → Flutter shows "No welcome message yet"
- [ ] Stop Laravel → Flutter shows the error view with a retry button

### How to run
```bash
# 1. Laravel
cd idg006_laravel
php artisan migrate          # first time only
php artisan serve --port=9000   # port 8000 is reserved by Windows on this PC

# 2. Open http://127.0.0.1:9000/welcome-messages
#    type a message, tick "Show in app", save

# 3. Flutter
cd idg006
flutter run
#    tap 👋 or Menu → Welcome, then pull down to reload
```

Optional drawing: ![My pipeline](pipeline.png)
