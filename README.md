# Bolo: voice form filler (Java + Sarvam AI)

Speak in any Indian language (or English). Bolo shows what you said, translates it to English,
fills the form, checks the values, and reads the form back to you in your language.
No Python, no Maven, no libraries. Only a JDK (version 11 or newer, tested on 25).

## Run (Windows)

1. Check Java: open Command Prompt and type `javac -version`.
2. Open this folder, click the address bar, type `cmd`, press Enter.
3. Create the key file:
   ```
   copy .env.example .env
   notepad .env
   ```
   Put your Sarvam key after `SARVAM_API_KEY=`, save, close. No quotes, no spaces.
4. Start the server:
   ```
   java Server.java
   ```
5. Open the address printed on the last line (usually http://127.0.0.1:5000) in Chrome or Edge.
   Allow the microphone.

If port 5000 is busy the server tries the next ports automatically.

## Features

- Any language in, English form out (Sarvam Saaras, translate mode)
- Shows the original-language text next to the English
- Fills the form with Sarvam-105B, using both texts so spoken digits are read correctly
- Recordings up to 2 minutes (split into 28 s parts, Sarvam's limit is 30 s per request)
- Four forms (Techfest registration, college admission, clinic visit, job application).
  Switching form re-fills it from the same speech
- Checks phone, email, PIN, date of birth and age, and lists what to double-check
- Reads the form back in the speaker's language (Sarvam Mayura + Bulbul)
- Voice corrections ("change my phone number to ..."), "Updated" tags, Undo last fill
- Save as PDF, Download JSON, Copy JSON
- Offline demo button (no mic, no internet) for emergencies
- Space bar to start/stop, Fullscreen, Presentation size

## Change the forms

Edit the `FORMS` list at the top of the `<script>` in `index.html`.

## Notes

- Filling the form takes about 5 to 12 seconds (Sarvam-105B thinks before answering).
  The transcript and English translation appear first, so talk through them while it works.
- The key stays on the server. Never put it in index.html. Do not share `.env`.
- Open the page once with internet before presenting so the fonts load.
