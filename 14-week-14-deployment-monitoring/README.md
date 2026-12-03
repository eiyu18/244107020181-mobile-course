# Week 14-week-14-deployment-monitoring

![](./Screenshots/pubgetpng)
![](./Screenshots/pubget2.png)
![](./Screenshots/dartformat.png)
![](./Screenshots/analyze-fatal.png)
![](./Screenshots/fluttertest.png.png)
![](./Screenshots/flutterbuildappbundle.png.png)

# Reflection

1. **What evidence is needed before expanding a beta release?**
    Before inviting more testers, I need to confirm exactly what the current testers have: the version, the commit, and that all checks passed. Then I want real users to install the app and try login, search, and announcements on their own phones. Dashboards are worth checking too, but only once I've proven the monitoring actually works, since an empty dashboard can simply mean no reports ever arrived. Every reported problem also needs reproduction steps and a decision. If the app only worked on my own phone, I would not expand yet.

2. **How would you decide to hold or continue a release?**
    I would hold the release if a core daily feature such as login or announcements breaks, if multiple testers experience crashes, or if user data could be exposed. I would continue if the issues are minor, a fix is already planned, and users can still use the app. Before deciding, I would reproduce the problem and trace it in a stack trace, because metrics like crash-free users only signal that something may be wrong, not what. Either way, I would document the reason, the evidence, and who is responsible for the fix.

3. **What data does a monitoring service not need to receive?**
    It doesn't need anything personal or sensitive: passwords, tokens, emails, phone numbers, user IDs, or what users type, such as search text or chat messages. To understand usage, an action name and a screen name are enough. My events send only those, and the assistant masks numbers and emails before any message leaves the phone.
