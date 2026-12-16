# Bolo: speak in any language, get the form filled in English

Bolo is a voice form filler for Indian languages. You speak in Hindi, Tamil, Bengali, Gujarati, Marathi, Telugu, Kannada, Malayalam, Punjabi, Odia or English. Bolo shows what you said, translates it to English, fills in the form, checks the values, and reads the form back to you in your own language.

Built with **Java** and **Sarvam AI**. No Python, no Maven, no libraries: only a JDK.

![Bolo filling a form from Hindi speech](screenshot.png)

*A real run: Hindi speech in, English form out, read back in Hindi.*

## Why it exists

Filling forms is hard when the form is in English and you think in another language. Bolo lets people say the details in the language they are comfortable with and gets a correct English form out of it.

## Features

- **Any language in, English out.** Sarvam Saaras detects the language and translates.
- **Shows what you said.** The original-language text appears next to the English.
- **Reads numbers correctly.** The form-filling model sees both texts, so a phone number spoken as digit words is read from the original even if the translation gets a digit wrong.
- **Four forms.** Techfest registration, college admission, clinic visit and job application. Switch the form and it re-fills from the same speech.
- **Checks the values.** Flags phone numbers without 10 digits, incomplete emails, bad PIN codes, and impossible birth years or ages.
- **Reads it back in your language.** Sarvam Mayura translates the summary and Sarvam Bulbul speaks it.
- **Voice corrections.** Say "change my phone number to ..." and the field updates, with an "Updated" tag.
- **Long recordings.** Up to 2 minutes, split into 28 second parts.
- **Export.** Save as PDF, download JSON, or copy JSON.
- **Stage ready.** Offline demo button, fullscreen, presentation size and a Space bar shortcut.

## How it works

```
Browser (index.html)                 Java server (Server.java)              Sarvam AI
--------------------                 -------------------------              ---------
record voice  --WAV--------------->  /api/transcribe  ------------------>   Saaras (translate + transcribe)
original + English text  <---------  relays the reply
both texts + form fields --JSON--->  /api/chat        ------------------>   Sarvam-105B (fills the form)
filled fields  <-------------------  relays the reply
summary text --JSON--------------->  /api/translate   ------------------>   Mayura (to your language)
                                     /api/tts         ------------------>   Bulbul (speaks it)
```

The API key stays on the server in a `.env` file. The browser never sees it.

## Run it

You need a JDK (version 11 or newer, tested on 25) and a Sarvam AI API key.

1. Check Java: `javac -version`
2. Create the key file: copy `.env.example` to `.env` and put your key in it:
   ```
   SARVAM_API_KEY=sk_your_key_here
   ```
3. Start the server from this folder:
   ```
   java Server.java
   ```
4. Open the address printed on the last line (usually http://127.0.0.1:5000) in Chrome or Edge and allow the microphone.

If port 5000 is busy, the server tries the next ports automatically.

## Change the forms

Edit the `FORMS` list at the top of the script in `index.html`. Each field has a label, a type, a hint for the AI, and an optional check (`phone`, `email`, `pin`, `dob`, `age`).

## Project files

| File | What it does |
| --- | --- |
| `Server.java` | Small web server. Keeps the API key private and relays requests to Sarvam. |
| `index.html` | The whole interface: recording, waveform, forms, checks, read-back, export. |
| `.env.example` | Template for your API key file. |

## Known limits

- Filling the form takes about 5 to 12 seconds, because Sarvam-105B reasons before it answers. The transcript appears first.
- Recordings are cut into 28 second parts for Sarvam's speech API, so a word at a cut can be lost.
- It needs an internet connection, except for the offline demo button.
- Mixed-language sentences and very noisy rooms are not tested yet.
- Form data is not stored anywhere. Nothing is saved after you close the page.

## Ideas for next

- A Discord or WhatsApp bot that fills a form from voice notes
- Streaming speech so the form fills while you talk
- Custom forms loaded from a file

## Credits

Speech, language and voice models by [Sarvam AI](https://www.sarvam.ai): Saaras, Sarvam-105B, Mayura and Bulbul.

Built for the Techfest AI workshop at IIT Bombay.
