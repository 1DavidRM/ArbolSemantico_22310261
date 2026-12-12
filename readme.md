Para el funcionamiento del proyecto con deteccion de voz es necesario instalar SpeechRecognition 3.18.0

pip install SpeechRecognition pyaudio pyttsx3

(Nota adicional solo si usas Python 3.13 o superior): en versiones recientes de Python se eliminó el módulo estándar aifc y audioop; si llegaras a ver un error relacionado, instala también:

pip install standard-aifc audioop-lts

python -c "import speech_recognition, pyaudio, pyttsx3; print('Todo listo')"

Para compilar el programa:
python -m py_compile .\proposiciones.py .\interfaz.py

if ($LASTEXITCODE -eq 0) {
    python .\interfaz.py
}

