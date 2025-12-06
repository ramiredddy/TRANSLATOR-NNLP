# TRANSLATOR-NNLP

A simple and intuitive desktop-based language translator built using Python, Tkinter, and GoogleTranslator (deep_translator library).
The application takes user input and translates it into a selected target language in real-time.

🚀 Features

✔️ User-friendly Tkinter GUI

✔️ Supports multiple languages (English, Hindi, French, German, Spanish, Italian, Japanese)

✔️ Real-time translation using deep_translator

✔️ Automatic source language detection

✔️ Error handling for smoother experience

🖼️ Application Preview

(Add screenshot here if needed)
Example:

Real-time Translator GUI
+-------------------------------+
|        Language Translator    |
| Enter Text:  [input field]    |
| Output:      [result box]     |
| Choose Language [Dropdown]    |
| [Translate Button]            |
+-------------------------------+

📦 Requirements

Install the required packages before running the app:

pip install deep-translator
pip install tk


Note: Tkinter usually comes pre-installed with Python on Windows & macOS.
If you face issues, install Python from the official website.

🛠️ How to Run the Application

Clone or download this project.

Open the folder in your terminal.

Run the script:

python translator.py


This will open the desktop GUI application.

🧩 Code Structure
Main Components:

Tk() – Creates the GUI window

Entry() – Input text field

Text() – Output text area

ttk.Combobox() – Dropdown for language selection

GoogleTranslator – Performs the translation

📚 Supported Languages
Language
English
French
German
Spanish
Hindi
Italian
Japanese

You can extend this list anytime.

🔧 How Translation Works

The Translate() function:

Reads text from the input field

Detects source language automatically

Translates text to the selected target language

Displays output in the text box

translation = GoogleTranslator(source='auto', target=dest_lang.get()).translate(Input_text.get())

🧨 Error Handling

If translation fails (e.g., no internet), an error message is printed:

except Exception as e:
    print(f"Translation error: {e}")

📌 Future Enhancements (Optional)

Add voice-to-text & text-to-speech

Support for more languages

Save translations to a file

Add dark mode UI

🏁 Conclusion

This Real-time Translator is a lightweight yet powerful tool demonstrating GUI development and API integration in Python.
Perfect for beginners and great for showcasing Tkinter skills in portfolios or interviews.
