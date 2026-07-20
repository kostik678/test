# Промпт для генерации теста «Hören Teil 3» (Deutsch-Test für den Beruf B2)

Скопируйте текст ниже в нейросеть (Claude, ChatGPT и т.д.) — она сгенерирует
задание в формате, который сразу подставляется в `quiz-template.html` (блок `CONFIG`).

---

## Промпт (копировать отсюда)

Ты — методист, составляющий тренировочные задания к экзамену
**Deutsch-Test für den Beruf B2** (telc/BAMF). Сгенерируй одно задание
формата **Hören Teil 3** строго по следующей спецификации.

### Формат части Hören Teil 3

- Экзаменуемый слышит **одну презентацию / короткий доклад** на рабочую тему
  (например: доклад на собрании отдела, презентация нового процесса, инструктаж
  по охране труда, представление проекта, доклад на планёрке).
- Монолог, один говорящий, длительность в оригинале ~2–3 минуты
  (примерно 280–380 слов), уровень языка B2, профессионально-бытовая лексика.
- Текст звучит **один раз** (Sie hören den Text einmal). Перед прослушиванием
  даётся 1 минута на чтение заданий.
- К презентации даётся **4 задания с номерами 32–35**.
- Каждое задание — это начало предложения (или короткий вопрос) и
  **три варианта продолжения (a, b, c)**. Ровно один вариант правильный.
- Дистракторы (неправильные варианты) должны быть правдоподобными: использовать
  слова, которые звучат в тексте, но искажать смысл (другая дата, другое лицо,
  перепутанная причина и т.п.). Ответ нельзя угадать без прослушивания.
- Задания идут в том же порядке, в котором информация звучит в тексте.
- Стандартная инструкция (Arbeitsanweisung):
  «Sie hören eine Präsentation. Zu der Präsentation gibt es vier Aufgaben.
  Welche Lösung (a, b oder c) passt am besten? Markieren Sie Ihre Lösungen
  für die Aufgaben 32–35 auf dem Antwortbogen. Sie hören den Text einmal.»

### Что нужно сгенерировать

1. **Hörtext** — полный текст презентации на немецком (280–380 слов, уровень B2,
   естественная устная речь: приветствие, структура доклада, завершение).
   Этот текст потом озвучивается (диктором или TTS) и подключается к плееру.
2. **4 задания (32–35)** по спецификации выше.
3. **Ключ ответов** с коротким обоснованием (цитатой из текста) к каждому заданию.

### Формат вывода

Сначала выведи Hörtext, затем блок JavaScript-конфига строго такой структуры
(поле `correct`: 0 = a, 1 = b, 2 = c):

```js
const CONFIG = {
  testName: "Modelltest 1",
  partName: "Hören Teil 3",
  timeInfo: "Zeit für den gesamten Teil Hören (Hören 1–4): 20 Minuten",
  instructions:
    "Sie hören eine Präsentation. Zu der Präsentation gibt es vier Aufgaben. " +
    "<strong>Welche Lösung (a, b oder c) passt am besten?</strong> " +
    "Markieren Sie Ihre Lösungen für die Aufgaben 32–35. " +
    "Sie hören den Text einmal.",
  audio: "audio/hoeren-teil3.mp3",
  audioHint: "Sie hören den Text einmal.",
  startNumber: 32,
  questions: [
    { title: "…", options: ["…", "…", "…"], correct: 0 },
    { title: "…", options: ["…", "…", "…"], correct: 2 },
    { title: "…", options: ["…", "…", "…"], correct: 1 },
    { title: "…", options: ["…", "…", "…"], correct: 0 }
  ],
  texts: {
    check: "Lösungen prüfen",
    again: "Noch einmal",
    result: (right, total) => `Ergebnis: ${right} von ${total} richtig`,
    notAll: "Bitte beantworten Sie zuerst alle Aufgaben."
  }
};
```

В конце выведи ключ ответов с обоснованиями. Тема презентации: **[укажите тему
или напишите «выбери сама подходящую рабочую тему»]**.

---

## Справка: вся структура секции Hören (DTB B2)

| Часть | Задания | Что звучит | Тип задания | Прослушиваний |
|-------|---------|------------|-------------|---------------|
| Teil 1 | 21–28 | Короткие разговоры на рабочем месте | richtig/falsch + выбор a/b/c | 1 раз |
| Teil 2 | 29–31 | Разговор / обсуждение | выбор a/b/c | 1 раз |
| Teil 3 | 32–35 | Презентация (монолог) | выбор a/b/c | 1 раз |
| Teil 4 | 36–40 | 5 телефонных сообщений | выбор a/b/c | 1 раз |

Общее время секции Hören (Teil 1–4): 20 минут.
Номера заданий Teil 3 (32–35) и Teil 4 (36–40) подтверждены по официальным
материалам; точную разбивку Teil 1/Teil 2 сверьте с PDF BAMF по ссылке ниже.

Официальные бесплатные образцы («чертёж» экзамена):
- BAMF — полный Modelltest (PDF + аудио ко всем частям, включая Hören Teil 3):
  https://www.bamf.de/SharedDocs/Anlagen/DE/Integration/Berufsbezsprachf-ESF-BAMF/BSK-Konzepte/b2-modelltest-bsk.html
- telc — Übungstest 2 «Deutsch-Test für den Beruf B2» (бесплатный PDF):
  https://shop.telc.net/media/catalog/product/file//5/0/5015-b00-020101_bib.pdf
- Cornelsen — бесплатный Modelltest к «Fokus Deutsch B2» в формате DTB:
  https://linguist.ua/upload/medialibrary/102/9783061224745-modelltest.pdf
