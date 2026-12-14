# NoteKeeper

## Опис проєкту / Project description

**UA:** NoteKeeper — вебзастосунок для ведення нотаток. Користувач створює нотатки, позначає їх тегами («навчання», «проєкт», «особисте») і швидко знаходить потрібний запис. У репозиторії зберігаються дані проєкту та ноутбук Google Colab з аналізом нотаток за тегами.

**EN:** NoteKeeper is a web application for keeping notes. Users create notes, label them with tags and quickly find what they need. The repository holds the project data and a Google Colab notebook that counts notes by tag.

## Команда й ролі / Team and roles

| Роль / Role | Відповідальність / Responsibility | GitHub |
|---|---|---|
| Керівник проєкту / Project manager | планування, ТЗ, доступи / planning, spec, access | Admin |
| Розробник / Developer | код, репозиторій / code, repository | Write |
| Тестувальник / Tester | перевірка, рецензія PR / testing, PR review | Triage |
| Аналітик даних / Data analyst | дані, ноутбук Colab / data, Colab notebook | Write |
| Ментор (викладач) / Mentor | консультації, оцінювання / guidance, grading | Read |

## Структура репозиторію / Repository structure

```
note-keeper/
├── README.md
├── .gitignore
├── data/
│   ├── note_data.csv
│   └── note_data.json
└── NK_Nb_Analysis_v01_2026-12-15.ipynb   (гілка feature/analysis-report)
```

## Формати даних / Data formats

| Поле CSV | Ключ JSON | Тип | Опис / Description |
|---|---|---|---|
| Заголовок | `title` | рядок / string | назва нотатки / note title |
| Тег | `tag` | рядок / string | навчання, проєкт, особисте |
| Дата | `date` | рядок YYYY-MM-DD / date string | дата створення / created on |

CSV — кодування UTF-8, роздільник кома. JSON — масив об'єктів з ключами `title`, `tag`, `date`.

## Запуск аналізу в Colab / Running the analysis in Colab

1. Відкрийте ноутбук `NK_Nb_Analysis_v01_2026-12-15.ipynb` у Google Colab (Файл → Відкрити блокнот → GitHub → `note-keeper`).
2. Виконайте першу клітинку й дозвольте доступ до Google Drive.
3. Переконайтеся, що CSV лежить у `MyDrive/NK_NoteKeeper/03_Дані/`.
4. Запустіть усі клітинки (Середовище виконання → Виконати все). Діаграма збережеться у `05_Код_і_Colab/`.

Open the notebook in Colab, mount Google Drive, make sure the CSV is in `MyDrive/NK_NoteKeeper/03_Дані/` and choose *Runtime → Run all*.
