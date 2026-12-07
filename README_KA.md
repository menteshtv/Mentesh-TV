# Geo TV 1.1 — X96Q Full Screen

განახლებული პროექტი X96Q Android TV Box-ისთვის (2GB RAM / 16GB), სრულეკრანიანი immersive რეჟიმით.

## განახლება
- Android-ის სტატუს- და ნავიგაციის ზოლები იმალება.
- ეკრანი იკავებს სრულ 16:9 ლანდშაფტურ სივრცეს.
- პულტით ფოკუსირებადი M3U დამატების ღილაკი და არხების სია.
- ExoPlayer ვიდეოპლეერი.
- HTTPS M3U ბმულის ჩატვირთვა.

## APK-ის აგება
Android Studio-ში გახსენი პროექტი, დაელოდე Gradle Sync-ს და აირჩიე:
Build → Build Bundle(s) / APK(s) → Build APK(s).

APK-ის მისამართი: `app/build/outputs/apk/debug/app-debug.apk`.

პროექტი არ შეიცავს ქართული არხების სტრიმებს. დაამატე მხოლოდ კანონიერად ხელმისაწვდომი M3U სია.


## ავტომატური APK შექმნა GitHub-ზე (კომპიუტერზე Android Studio-ის გარეშე)

1. შექმენი უფასო GitHub ანგარიში: https://github.com
2. შექმენი ახალი repository, მაგალითად `GeoTV`.
3. ატვირთე ამ პროექტის ყველა ფაილი repository-ში (მათ შორის დამალული `.github` საქაღალდე).
4. GitHub-ში გახსენი **Actions** ჩანართი.
5. აირჩიე **Build Geo TV APK** და დააჭირე **Run workflow** (ან ატვირთე ცვლილება `main` branch-ზე).
6. როცა workflow მწვანედ დასრულდება, გახსენი მისი გაშვება და ქვემოთ **Artifacts**-ში ჩამოტვირთე `GeoTV-APK`.
7. ZIP-იდან ამოიღე `app-debug.apk` და სურვილისამებრ გადაარქვი `GeoTV.apk`.

GitHub Actions ავტომატურად აკომპილებს APK-ს. ეს workflow ქმნის debug APK-ს ტესტირებისთვის და არა Play Store-ისთვის ხელმოწერილ release APK-ს. არხების სტრიმები ცალკე უნდა დაამატო კანონიერად ხელმისაწვდომი M3U სიით.
