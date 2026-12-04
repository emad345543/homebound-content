# HOMEBOUND content

حزم محتوى لعبة HOMEBOUND (النماذج والأشجار والحيوانات). نسخة الأندرويد تنزّلها تلقائيًا عند أول تشغيل.

- كل مجلد = إصدار حزمة (أول 12 حرفًا من sha256)، فيه `part_000...` و `manifest.json`.
- تُبنى بـ `tools/content/build_content.py` في المستودع الخاص للعبة.
- لا تحذف إصدارًا ما دامت نسخة منشورة من اللعبة تستعمله.

Models are third-party assets under their own licences (CC-BY and others); see `CREDITS.txt`.
