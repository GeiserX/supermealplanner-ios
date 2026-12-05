# Privacy

The app has no developer-operated service, analytics, crash reporting, ads or third-party SDKs.
It connects to the SuperMealPlanner server you choose. Your household runs that server.

When you pair, the app sends the code and your phone's name to that server. While paired, it sends
your shopping changes, recipe votes and any entries you choose to log, such as weight and waist
measurements. Your household manages the data on its server. Ask the server administrator to
delete any records you want removed.

The app stores the following on your phone.

- The token for that server, in the iOS keychain.
- The server address and details of the paired household and phone.
- Recent server responses, so the app and its widget can show information offline.

**Try the demo** uses sample data built into the app. It works offline and needs no token.

To clear the pairing and saved responses on the phone, open **Me > Server** and tap **Unpair this phone**.
To revoke a phone's access on the server, unpair it under **Me > Paired phones** or use `/devices` in
the household's Telegram bot. Revoking a phone keeps existing meal plans and log entries on the server.

For privacy questions, open an issue at https://github.com/GeiserX/supermealplanner-ios/issues
