import os
import whisper
from google import genai

PLIK_Z_DZWIEKIEM = "xxxxx.mp4" # trzeba tu wpisać dokładną nazwę filmiku z którego chcesz zrobić transkrypcje i podsumowanie sesji może być format mp4 
KLUCZ_API_GOOGLE = "XXX" # teraz działa tylko ten gemini-3.5-flash-lite link jest tutaj (https://aistudio.google.com/docs/get-started)



def transkrypcja ():
    print("wczytaj model")
    wczytywanie_modelu = whisper.load_model('large-v3-turbo', device='cuda')

    print(f"Świetnie model został pomyślnie załadowany na urządzenie {wczytywanie_modelu.device}")
    print(f"Daj mi chwile zmieniam słowa z pliku {PLIK_Z_DZWIEKIEM} na tekst")
    result = wczytywanie_modelu.transcribe(PLIK_Z_DZWIEKIEM, language='pl')

    # --- ZAPIS TRANSTRYPCJI ---
    nazwa_bez_rozszerzenia = os.path.splitext(PLIK_Z_DZWIEKIEM)[0]
    nazwa_pliku_txt = f"{nazwa_bez_rozszerzenia}.txt"

    caly_tekst = result["text"]
    caly_tekst_sformatowany = caly_tekst.replace(". ", ".\n").replace("? ", "?\n").replace("! ", "!\n")

    with open(nazwa_pliku_txt, "w", encoding="utf-8") as plik:
        plik.write(caly_tekst_sformatowany)
    print(f"Zapisano pełną transkrypcję do {nazwa_pliku_txt}")

    # --- GENEROWANIE PODSUMOWANIA DLA MISTRZA GRY ---
    print("\nGeneruję podsumowanie sesji dla Mistrza Gry...")

    # ZMIANA: Dokładna instrukcja formatowania tekstu specjalnie pod pliki .txt / Notatnik
    prompt_dla_ai = (
        "Jesteś asystentem Mistrza Gry w papierowych grach RPG. Przeanalizuj poniższą transkrypcję z sesji "
        "i stwórz czytelne, profesjonalne podsumowanie przeznaczone do odczytu w zwykłym Notatniku (pliku .txt).\n\n"

        "RESTREKCYJNE ZASADY FORMATOWANIA:\n"
        "1. NIE UŻYWAJ żadnych znaków Markdown (zakaz używania **, *, #, __, itp.).\n"
        "2. Tytuły sekcji pisz WIELKIMI LITERAMI i oddzielaj je liniami z myślników, np.:\n"
        "   ========================================\n"
        "   1. GLOWNE WYDARZENIA I ZWROTY AKCJI\n"
        "   ========================================\n"
        "3. Punkty na listach zaczynaj od tradycyjnego myślnika i spacji: '- '\n"
        "4. Stosuj podwójne entery między sekcjami, aby tekst miał dużo przestrzeni.\n\n"

        "TREŚĆ PODSUMOWANIA PODZIEL NA SEKCJE:\n"
        "1. PODSUMOWANIE FABUŁY (krótki opis w kilku zdaniach, o co chodziło)\n"
        "2. GŁÓWNE WYDARZENIA (chronologiczna lista najważniejszych akcji w punktach)\n"
        "3. BOHATEROWIE I NPC (kto brał udział i co ważnego zrobił/powiedział)\n"
        "4. MECHANIKA I RZUTY (kto rzucał, na co i z jakim skutkiem, np. Ekstremalny Sukces)\n"
        "5. NOTATKI NA NASTĘPNĄ SESJĘ (konsekwencje działań, otwarte wątki, o czym MG musi pamiętać)\n\n"

        f"Oto tekst sesji do analizy:\n{caly_tekst}"
    )

    try:
        client = genai.Client(api_key=KLUCZ_API_GOOGLE)
        response = client.models.generate_content(
            model='gemini-3.5-flash-lite',
            contents=prompt_dla_ai,
        )

        nazwa_podsumowania = f"{nazwa_bez_rozszerzenia}_podsumowanie.txt"
        with open(nazwa_podsumowania, "w", encoding="utf-8") as plik_podsumowanie:
            plik_podsumowanie.write(response.text)

        print(f"Sukces! Podsumowanie sesji zostało zapisane w: {nazwa_podsumowania}")

    except Exception as e:
        print(f"Błąd podczas generowania podsumowania: {e}")


transkrypcja()

