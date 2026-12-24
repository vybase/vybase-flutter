<p align="center">
  <a href="https://vybase.in/"><img src="https://raw.githubusercontent.com/vybase/.github/main/vybase-icon.png" width="80" height="80" alt="Vybase"></a>
</p>
<p align="center">
  <a href="https://vybase.in/">Website</a> · <a href="https://docs.vybase.in/">Documentation</a> · <a href="https://console.vybase.in/">Console</a> · <a href="https://status.vybase.in/">Status</a>
</p>

# Vybase for Flutter and Dart

Add sign-in and session management to a Flutter app.

This package currently includes the **auth** module: email/password, OTP, OAuth, sessions, and user management. Full Vybase platform docs: [https://docs.vybase.in/](https://docs.vybase.in/).

```yaml
dependencies:
  vybase:
    git:
      url: https://github.com/vybase/vybase-flutter.git
```

```dart
import 'package:vybase/vybase.dart';

final zyv = Vybase(url: 'https://api.vybase.in', key: 'pk_…', storage: SecureStorage());

await zyv.auth.signUp(email: email, password: password);
await zyv.auth.signInWithPassword(email: email, password: password);

// Email / SMS / WhatsApp code
await zyv.auth.signInWithOtp(phone: '+919876543210', channel: OtpChannel.whatsapp);
await zyv.auth.verifyOtp(phone: '+919876543210', code: code);

// Native Google sign-in (google_sign_in package)
final g = await GoogleSignIn(serverClientId: '<web client id>').signIn();
await zyv.auth.signInWithIdToken(idToken: (await g!.authentication).idToken!);

// Browser OAuth (`OAuthProvider.google` or `OAuthProvider.zyvraon`) with flutter_web_auth_2
final url = await zyv.auth.getOAuthSignInUrl(provider: OAuthProvider.zyvraon, redirectTo: 'com.myapp://callback');
final result = await FlutterWebAuth2.authenticate(url: url.toString(), callbackUrlScheme: 'com.myapp');
await zyv.auth.exchangeCodeForSession(Uri.parse(result).queryParameters['code']!);

zyv.auth.onAuthStateChange.listen((s) => print(s.event));
final user = await zyv.auth.getUser();
await zyv.auth.signOut();
```

Errors are thrown as `VybaseException` with a stable `code` (`email_taken`, `invalid_credentials`,
`otp_invalid`, `rate_limited`, `network_error`, …).

Keep the session across app launches by passing a `VybaseStorage` — see `lib/src/storage.dart` for a
`flutter_secure_storage` adapter. Add your app's scheme (e.g. `com.myapp://callback`) in the Vybase Console (`https://console.vybase.in`) under
Auth → URL configuration.

Tests run against a real API: `VYBASE_TEST_URL=http://localhost:8787 VYBASE_TEST_ADMIN=dev dart test`.

[Documentation](https://docs.vybase.in/) · [AI reference](https://vybase.in/llms.txt) · [MIT license](LICENSE)
