Asystent Mistrza Gry RPG – Transkrypcja i Podsumowanie Sesji

Skrypt w języku Python, który automatycznie zamienia nagranie wideo lub audio z sesji RPG na tekst (za pomocą modelu OpenAI Whisper), a następnie generuje uporządkowane podsumowanie dla Mistrza Gry przy użyciu Google Gemini API.

Funkcje

• Lokalna transkrypcja mowy na tekst: Wykorzystuje model whisper large-v3-turbo na karcie graficznej (CUDA) do szybkiej transkrypcji języka polskiego.
• Podsumowanie fabularne i mechaniczne: Analizuje przebieg sesji i dzieli notatki na 5 przejrzystych sekcji (podsumowanie fabuły, główne wydarzenia, bohaterowie i NPC, mechanika/rzuty oraz notatki na kolejną sesję).
• Formatowanie pod Notatnik (.txt): Wynikowe pliki są pozbawione znaczników Markdown, dzięki czemu wyglądają czytelnie w zwykłym systemowym Notatniku.

Wymagania wstępne

1. Python 3.10+
2. Karta graficzna NVIDIA z obsługą CUDA (lub zmiana device='cuda' na device='cpu' w kodzie).
3. FFmpeg zainstalowany w systemie (wymagany przez bibliotekę Whisper do odczytu plików wideo/audio).
	• Instalacja w Windows (PowerShell):powershell
winget install Gyan.FFmpeg
Używaj kodu z rozwagą.
4. Klucz API Google Gemini – można go wygenerować bezpłatnie w Google AI Studio.

Instalacja

Zainstaluj wymagane biblioteki Pythona za pomocą pip:
bash
pip install openai-whisper google-genai

(Uwaga: Jeśli używasz karty graficznej NVIDIA, upewnij się, że masz zainstalowaną wersję torch ze wsparciem dla CUDA).

Konfiguracja i uruchomienie

1. Umieść nagranie z sesji (np. .mp4, .mkv, .mp3) w tym samym folderze co skrypt.

2. Otwórz plik ze skryptem i uzupełnij dwie zmienne na samej górze:python

PLIK_Z_DZWIEKIEM = "nazwa_twojego_nagrania.mp4"
KLUCZ_API_GOOGLE = "TWOJ_KLUCZ_API_GEMINI"


3. Uruchom skrypt:bash
python transkrypcja.py

Wynik działania

Po zakończeniu pracy w folderze powinny pojawić sie :
• nazwa_twojego_nagrania.txt – pełna transkrypcja rozmów z podziałem na zdania.
• nazwa_twojego_nagrania_podsumowanie.txt – gotowe streszczenie sesji dla Mistrza Gry.
