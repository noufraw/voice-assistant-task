# Voice Assistant Task
I fixed the voice assistant connection problem by making these changes:
Renamed chat.php to g.php because the word chat caused a problem on InfinityFree.
In app.js, I changed:
const BACKEND_URL = "api/chat.php";
to:
const BACKEND_URL = "g.php";
In config.php, I added my Gemini API key.
In g.php, I changed:
$model = 'gemini-2.0-flash';
to:
$model = 'gemini-3.6-flash';
I also changed:
require __DIR__ . '/../config.php';
to:
require DIR . '/config.php';
After these changes, I uploaded the files to InfinityFree and tested the website. The voice assistant worked successfully and Gemini returned a response.
For security, the real Gemini API key is not included in this GitHub repository.
