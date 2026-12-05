# Ban Command — Ban Members With Role Checks

> A ready /ban slash command: bans a member with an optional reason and deletes their messages from the last 0 to 7 days, with role checks (the target must be below you and below the bot), and it can ban by ID even if the user already left.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/ban-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Ban` `Moderation` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `ban.js` file inside the `commands` folder of your bot project (works with the command handler on this site)
2. Give the bot the Ban Members permission, and make sure its role is above the roles of the members you ban
3. Start it with the {{Run command}} then use `/ban user:@member reason:Reason delete_days:1`

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `ban.js` داخل مجلد `commands` في مشروع البوت (يعمل مع هاندلر الأوامر الموجود في الموقع)
2. أعطِ البوت صلاحية Ban Members، وتأكد إن رتبته أعلى من رتب الأعضاء اللي بتحظرهم
3. شغّل المشروع عن طريق {{أمر التشغيل}} ثم استخدم `/ban user:@عضو reason:السبب delete_days:1`

## 💻 Code

See [`ban.js`](ban.js).

## 📝 بالعربي

**كود أمر حظر الأعضاء**

أمر سلاش /ban جاهز: يحظر عضو بسبب اختياري ويحذف رسائله من آخر 0 إلى 7 أيام، مع فحص الرتب (رتبة العضو أقل من رتبتك ومن رتبة البوت)، ويحظر بالآيدي حتى لو العضو طالع من السيرفر.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/ban-command/releases)
