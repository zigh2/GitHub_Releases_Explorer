# incoming/

**EN —** Drop **one** `.zip` of the whole project here and push (or upload it from the GitHub web UI / phone).
The *Incoming update* workflow then:

1. unpacks the archive safely (no path traversal, no symlinks, size limits),
2. runs a verification build (lint + tests + import check) — **if it fails, nothing is changed**,
3. replaces the project files (never `.git`, `.github`, `incoming`),
4. deletes the zip, commits, tags `v<VERSION>` and publishes the Windows build as a GitHub Release.

**Other ways to release — دون zip:** when new project files reach `main` with a new `VERSION` (synced with GitHub Zip Sync, a commit, a web upload),
the *Release on VERSION change* workflow creates the tag `v<VERSION>` and publishes the release. You can also run it by hand from the Actions tab,
or push a tag `v<VERSION>` to run *Release*. If that version already has a release, nothing happens.
Bump the `VERSION` file in every archive; an existing tag is never overwritten.
One-time setup: **Settings → Actions → General → Workflow permissions → Read and write**.

**AR —** ضع **ملف zip واحداً** للمشروع كاملاً هنا ثم ادفعه (أو ارفعه من واجهة GitHub / الموبايل).
يفكّه الـ Action بأمان، ويجري بناء تحقق (فحص + اختبارات)، فإن نجح استبدل ملفات المشروع (عدا `.git` و`.github` و`incoming`)،
ثم يحذف الـ zip ويُنشئ commit ووسم `v<VERSION>` وينشر إصدار ويندوز. غيّر ملف `VERSION` في كل أرشيف.
إعداد لمرة واحدة: **Settings ← Actions ← General ← Workflow permissions ← Read and write**.

**Note / ملاحظة:** the archive can never replace `.github/` (a workflow may not rewrite workflows). Changes to workflow files must be uploaded to the repository by hand.
لا يستطيع الأرشيف استبدال مجلد `.github`؛ أي تعديل على ملفات الـ workflows يُرفع يدوياً إلى المستودع.
