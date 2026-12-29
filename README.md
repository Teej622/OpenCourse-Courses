# OpenCourse official catalog

[Learning to Learn](learning-to-learn.json) is a 30-minute beginner course for OpenCourse v0.0.3-beta.2 and later. Start with three café orders, practise recall and spacing, explain an idea in plain language and make a seven-day plan. The video, calendar and three practice decks work offline.

Choose **Courses → Browse → Learning to Learn → Install**. The local app also selects it on a fresh install. After the lesson, use **Practice → The regulars** to check the orders again.

The lesson references point to the [IES study guide](https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/20072004.pdf). The café exercise and sample review dates are illustrative.

## For authors

Load [blank.json](blank.json) through **Courses → Create**, change the ID and replace the placeholders. The first answer is correct. Keep at least five questions per module.

For OpenCourse v0.0.3-beta.2 and later this is the default online source. Open **Courses → Updates → Check now** to refresh it. No GitHub account is required.

Use the [community publisher](https://github.com/Teej622/OpenCourse-Community/blob/main/tools/publish.mjs) from a separate app checkout. Keep course IDs stable and increase the course version when package bytes change. The catalog supports a featured course and a minimum reader version for each entry. Preserve the signing revision and publish the matching JSON files and signature together. See [signing instructions](https://github.com/Teej622/OpenCourse-Community/blob/main/docs/signing.md).
