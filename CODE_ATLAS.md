# Tadazz · תוספי עוזרים

[תיקיות מימוש](.github/code-atlas/MODULES.md) · [עץ מלא](.github/code-atlas/TREE.txt) · [מפתח נתיבים](.github/code-atlas/paths.tsv) · [הצהרות נבחרות](.github/code-atlas/symbols.tsv)

**בחירת גרסה** · המדריך להלן מתייחס לענף ברירת המחדל `main`. לפני עריכה השוו את ענף העבודה ואת מזהה הגרסה. המפה מתעדת את מבנה הפרויקט ואינה מעניקה הרשאות כתיבה.

**davidpovarsky/tadazz-plugins** · [עץ הגרסה](https://github.com/davidpovarsky/tadazz-plugins/tree/549f7adf9d861533c91bf8fd839ec6d3ab236541/) · 16 נתיבים

`main` · `549f7adf9d861533c91bf8fd839ec6d3ab236541`

מקור ההשוואה — אין מקור השוואה במרשם. בדקו היסטוריית Git, קוד מיובא ותלויות לפני עריכה.

## משימה לדוגמה · עדכון הוראות יצירת חידון

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| מיומנויות Codex | [`openai/tadazz/skills`](https://github.com/davidpovarsky/tadazz-plugins/tree/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/skills) | [`openai/tadazz/skills/tadazz-quiz-workflow/SKILL.md`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/skills/tadazz-quiz-workflow/SKILL.md)  | אין מקור להשוואה |
| מיומנויות Claude | [`claude/tadazz/skills`](https://github.com/davidpovarsky/tadazz-plugins/tree/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/skills) | [`claude/tadazz/skills/tadazz-quiz-workflow/SKILL.md`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/skills/tadazz-quiz-workflow/SKILL.md)  | אין מקור להשוואה |
| רישום Codex | [`openai/tadazz/.codex-plugin/plugin.json`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/.codex-plugin/plugin.json) | ↩  | אין מקור להשוואה |
| רישום Claude | [`claude/tadazz/.claude-plugin/plugin.json`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/.claude-plugin/plugin.json) | ↩  | אין מקור להשוואה |

זהו מאגר הפצה של תוספים. בדקו תקינות JSON ושמות נתיבים בשתי האריזות. מימוש המשחק והשרת נמצא ב־Razzia.

## איפה משלבים שינוי

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| נכסי תצוגה | [`openai/tadazz/assets`](https://github.com/davidpovarsky/tadazz-plugins/tree/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/assets) | [`openai/tadazz/assets/tadazz-directory-icon.png`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/assets/tadazz-directory-icon.png)  | אין מקור להשוואה |
| נכסי תצוגה | [`claude/tadazz/assets`](https://github.com/davidpovarsky/tadazz-plugins/tree/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/assets) | [`claude/tadazz/assets/tadazz-directory-icon.png`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/assets/tadazz-directory-icon.png)  | אין מקור להשוואה |
| הוראות התקנה | [`README.md`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/README.md) | ↩  | אין מקור להשוואה |

הטבלה מתארת סדר בדיקה מומלץ. הדוגמאות בתיקיות הן נקודות עיון. התאימו את השינוי למחלקה או לממשק הקיימים לאחר בדיקת הקריאות והבעלות.

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים. קראו את הוראות המאגר והוראות התיקיות החלות על הקובץ. 
2. השוו את שורות היעד למקור ולהיסטוריה. שמרו את קוד המקור ואת החוזים הקיימים. הרחבה מקומית שייכת לשכבת הפורק. נתיב חדש או שונה אינו הוכחת בעלות.
3. ודאו שהקובץ נכלל ביעד, בחבילה או ברישום הנכון. אתרו את הוראות הבנייה במאגר ובצרכן.
4. התחילו בבדיקה הקרובה לפעולה, שחזרו את המקרה המקורי והוסיפו מקרה גבול. לא זוהה קובץ בדיקה ייעודי לפי שמות. בדקו הוראות במאגר ובצרכן.
5. ודאו שההפרש כולל רק את השינוי שלכם. תעדו גרסה, קבצים ובדיקות בפועל.

```sh
git status --short --branch
git rev-parse HEAD
git log -5 --oneline -- "openai/tadazz/skills"
git diff --check
```

## עץ ברמה העליונה

```text
  claude/  (6)
  openai/  (8)
```

## אינדקס לפי שמות ונתיבים

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| בנייה וכלים | 6 | [`openai/tadazz/mcp.json`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/openai/tadazz/mcp.json) · [`claude/tadazz/.mcp.json`](https://github.com/davidpovarsky/tadazz-plugins/blob/549f7adf9d861533c91bf8fd839ec6d3ab236541/claude/tadazz/.mcp.json) |

העץ משקף את גרסת המקור שלפני הוספת המדריך. הסיווג האוטומטי הוא כלי איתור. סימוני ההצהרות נלקחו מסריקה טקסטואלית של קובצי מפתח לפי מזהה Git. היקף הבדיקות במדריך הוא המלצה בלבד.
