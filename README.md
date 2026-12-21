# Baraka content

The files that the Baraka app downloads when someone chooses them: Quran pages,
translations, Hadith books, Adhkar recordings and lessons. The app itself is not
here.

Baraka is free and has no advertising. Contact: barakaislamicapp@gmail.com or
[Telegram](https://t.me/barakaislamicapp).

## Rules for this project

- **Nothing is removed or rewritten.** Each version of the app asks for its files
  at one fixed commit and checks the size and SHA-256 of each one. An older app
  must still find them.
- **A correction is a new commit.** The next version of the app then names it.
- **Texts stay as their publishers wrote them.**
- Files are added from the app project with `tool/compact_assets.py`.

## Whose work this is

These works belong to their authors and publishers. Baraka claims no ownership
and gives no licence to them. If a work of yours is here and you want it changed
or removed, please write to us.

| Files | Work | Terms |
| --- | --- | --- |
| `assets/madani` | Madani Mushaf 1405, page pictures published by [Quran.com](https://files.quran.app/hafs/madani/zips/images_1260.zip) | Rights belong to the publisher |
| `third_party/quran_flutter/assets/translations` | Quran translations from [Tanzil](https://tanzil.net/trans/) | For non-commercial use. Each belongs to its translator |
| `assets/data/bukhari.json`, `muslim.json`, `nawawi40.json`, `riyad_assalihin.json` | Hadith books in Arabic and English, collected by [AhmedBaset](https://github.com/AhmedBaset/hadith-json) | Translations belong to their translators |
| `assets/data/prophet_duas.json` | Hadith from [HadeethEnc.com](https://hadeethenc.com) and [QuranEnc.com](https://quranenc.com), unchanged | Reuse with the source and version named, without change |
| `assets/data/names.json` | The 99 Names of Allah as narrated by at-Tirmidhi, in the order, Arabic and spelling of [allah.org](https://www.allah.org/en/names). Meanings and explanations from IslamHouse books, [QuranEnc.com](https://quranenc.com), [HadeethEnc.com](https://hadeethenc.com) and allah.org, each named in the file | Unchanged, with each source named |
| `assets/audio/names` | Each Name said once. The files name Mirza Abid Ali Baig. Published on [Wikimedia Commons](https://commons.wikimedia.org/wiki/User:Sadiqmmm) by Mohammed Sadiq, from GraphicJunction.com. The MP3 files are those of [soachishti/Asma-ul-Husna](https://github.com/soachishti/Asma-ul-Husna/tree/b87ad4c56c0f055180f27bd0521b45f0df7ea843), unchanged | CC BY-SA 4.0 on Wikimedia Commons. The files say Creative Commons Attribution-NoDerivatives |
| `assets/data/adhkar_*.json` | Hisn al-Muslim by Sa‘id ibn ‘Ali ibn Wahf al-Qahtani in Amharic, Afaan Oromoo, Somali and Tigrinya, from [IslamHouse](https://islamhouse.com) | Unchanged, with the source named |
| `assets/audio/adhkar` | Recitation by Muhammad Jumah for [OpenDua](https://opendua.org) | [CC BY 4.0](licences/OpenDua-audio-CC-BY-4.0.txt) |
| `assets/images/adhkar` | Fluent Emoji 3D by Microsoft, made smaller | [MIT](licences/Fluent-Emoji-MIT.txt) |
| `assets/data/word_study.txt` | Word by word meanings by [SadaqaWorks](https://github.com/SadaqaWorks/Word-By-Word-Quran-Android) | [MIT](licences/SadaqaWorks-MIT.txt) |
| `assets/recitations` | Sizes and fingerprints of recitation files, partly from [Maqra](https://github.com/Abdalla-Eldoumani/maqra). No sound | [MIT](licences/Maqra-MIT.txt) |
| `assets/essentials` | Lessons in the words of published books, with drawings for wudu and prayer. Each `.json` file names its books under `sources` | As its publishers state |
| `android/app/src/main/res/raw/azan_first`, `azan_second`, `azan_dawn` | Azan by [Ahmed Khalaf](https://github.com/nandxorandor/Athan) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `azan_madinah`, `azan_malmo` in the same folder | Azan by [ejaz215](https://commons.wikimedia.org/wiki/File:33937_ejaz215_call-to-prayer-from-the-prophet-s-mo.ogg) and [Islamic Center Malmö, Besim Azemi](https://commons.wikimedia.org/wiki/File:Eid_al-Fitr_Fajr_azan_at_Malm%C3%B6_Mosque_-_19_August_2012.webm), shortened, level adjusted | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| `azan_qassas`, `azan_qassas_fajr` in the same folder | Azan by Sheikh Muhammad bin Marwan Qassas, from [Tilawat al-Haramain](https://tilawatalharamain.com/miscellanies/1730) | Rights belong to the owner |
