# ShowMasr releases

APKs served to the customer app and the admin app from raw.githubusercontent.com.
The app reads the release row in Supabase (`settings`, keys `release_customer` / `release_admin`) and
downloads only when the row's versionCode is greater than the installed one.

    apk/customer-<versionName>.apk
    apk/admin-<versionName>.apk

The same files stay in the ShowMasr Supabase `releases` bucket as a fallback.
