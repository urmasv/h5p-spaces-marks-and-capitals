# H5P.SpacesMarksAndCapitals

*[English](#english) · [Eesti](#eesti)*

---

## English

**Spaces, Marks and Capitals** is an H5P content type in which learners restore missing spaces and punctuation marks / symbols in sentences and correct lowercase and uppercase letters.

It combines two earlier content types into one:

- [H5P.AddSpaces](https://github.com/urmasv/h5p-add-spaces) – restoring spaces and marks
- [H5P.CapitalLetters](https://github.com/urmasv/h5p-capital-letters) – correcting capital letters

### How it works

- The author writes the sentences in their **correct** form.
- The author chooses which activities are expected from the learner. Each one can be switched on or off separately:
  - **Add spaces**
  - **Add punctuation marks / symbols**
  - **Capital / lowercase letter**
- The player removes the selected spaces and symbols (the list of removable symbols can be changed). When **Capital / lowercase letter** is selected, the letters are shown in lowercase.
- Clicking a **letter** toggles it between lowercase and uppercase.
- Clicking the **narrow area after a character** opens an input field there. The learner types the space or mark from the keyboard or inserts it with a mark button above the text.
- On **Check**, the answer is scored, correct, wrong and missing items are marked, the response area is locked and the correct sentence can be shown. **Try again** resets the task (when enabled).
- If no activity is selected, the learner sees a message instead of the task.

### Scoring

- Every place where spaces or symbols were removed gives one point, and every uppercase letter gives one point.
- Every wrong item (a wrong or missing mark or space, a letter in the wrong case) subtracts one point. The score never goes below zero.
- When both **Add spaces** and **Add punctuation marks / symbols** are selected:
  - a space typed before a comma, full stop, exclamation mark, question mark, colon or semicolon is accepted;
  - extra spaces next to a mark are counted as one space.
- When only one of them is selected, a space before a mark is an error.
- The quotation marks “ and ‘ are treated as opening marks only when typed after a space; otherwise they stay where the learner typed them (so the Estonian „Tere“, is correct).

### Details

- Machine name: `H5P.SpacesMarksAndCapitals`
- Version: 1.0.5
- Core API: 1.24
- Embed type: iframe
- Dependencies: H5P core only (`H5P.EventDispatcher`)
- Interface languages: de, en, es, et, ru
- License: MIT, see [LICENSE](LICENSE)

### Author

UrmasV

---

<a id="eesti"></a>

## Eesti

**Tühikud, kirjamärgid ja suur algustäht** (Spaces, Marks and Capitals) on H5P sisutüüp, kus õppija taastab lausetes puuduvad tühikud ja kirjavahemärgid / sümbolid ning parandab väike- ja suurtähed.

See ühendab kaks varasemat sisutüüpi:

- [H5P.AddSpaces](https://github.com/urmasv/h5p-add-spaces) – tühikute ja märkide taastamine
- [H5P.CapitalLetters](https://github.com/urmasv/h5p-capital-letters) – suurtähtede parandamine

### Kuidas töötab

- Autor kirjutab laused **õiges** kujus.
- Autor valib, milliseid tegevusi õppijalt oodatakse. Igaüht saab eraldi sisse või välja lülitada:
  - **Lisa tühikud**
  - **Lisa kirjavahemärgid / sümbolid**
  - **Suur / väike algustäht**
- Mängija eemaldab valitud tühikud ja sümbolid (eemaldatavate sümbolite loendit saab muuta). Kui **Suur / väike algustäht** on valitud, kuvatakse tähed väiketähtedena.
- **Tähele** klõpsates vahetub see väike- ja suurtähe vahel.
- **Märgi järel olevale kitsale alale** klõpsates avaneb seal sisestusväli. Õppija kirjutab tühiku või märgi klaviatuurilt või lisab selle teksti kohal olevast märginupust.
- **Kontrolli** vajutamisel vastus hinnatakse, õiged, valed ja puuduvad kohad märgitakse, vastusala lukustatakse ja õige lause saab kuvada. **Proovi uuesti** lähtestab ülesande (kui lubatud).
- Kui ühtegi tegevust pole valitud, näeb õppija ülesande asemel teadet.

### Hindamine

- Iga koht, kust eemaldati tühikud või sümbolid, annab ühe punkti, ja iga suurtäht annab ühe punkti.
- Iga viga (vale või puuduv märk või tühik, vale suurusega täht) lahutab ühe punkti. Tulemus ei lange alla nulli.
- Kui sees on nii **Lisa tühikud** kui ka **Lisa kirjavahemärgid / sümbolid**:
  - tühik enne koma, punkti, hüüumärki, küsimärki, koolonit või semikoolonit loetakse õigeks;
  - märgi kõrval olevad liigsed tühikud loetakse üheks tühikuks.
- Kui sees on ainult üks neist, on tühik enne märki viga.
- Jutumärke “ ja ‘ loetakse avamärgiks ainult siis, kui need on sisestatud tühiku järele; muidu jäävad need sinna, kuhu õppija need trükkis (nii on eesti „Tere“, õige).

### Üksikasjad

- Masinanimi: `H5P.SpacesMarksAndCapitals`
- Versioon: 1.0.5
- Core API: 1.24
- Embed-tüüp: iframe
- Sõltuvused: ainult H5P core (`H5P.EventDispatcher`)
- Kasutajaliidese keeled: de, en, es, et, ru
- Litsents: MIT, vt [LICENSE](LICENSE)

### Autor

UrmasV
