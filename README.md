🏹 Saarthi AI: The Divine Charioteer of Interviews
Saarthi AI is an advanced, multilingual interview preparation suite designed to guide candidates through the "battlefield" of recruitment. By combining the ancient wisdom of the Mahabharata with cutting-edge Generative AI and Murf AI’s High-Fidelity Voice Synthesis, Saarthi provides a realistic, immersive, and personalized mock interview experience.

🌟 Key Features
Multilingual Support: Conduct interviews in English, Hindi, Telugu, or French with native-sounding AI voices.

Siri-Inspired UI: A modern, animated voice visualizer that reacts to AI speech.

Three Specialized Modes:

Mock Interview: Full Voice-to-Voice real-time simulation.

TTS Practice: Text-based prompts with divine audio guidance.

Coding Battle: Algorithmic "Chakravyuh" challenges (Logic Display).

Deep Feedback System: Post-interview analysis detailing specific answers, detected mistakes, and actionable suggestions for improvement.

Cosmic Aesthetics: A professional, glassmorphism-based UI with an animated galaxy background.

🚀 Setup Instructions
Prerequisites
A modern web browser (Google Chrome is highly recommended for Speech Recognition stability).

A valid Murf AI API Key.

Live Server (VS Code / Cursor Extension).

Installation
Clone the Repository:

Bash
git clone https://github.com/your-username/saarthi-ai.git
cd saarthi-ai
Add Images:
Create a folder named images in the root directory and add your assets:

k1.jpg, k2.jpg, k3.jpg, k4.jpeg, k5.jpg (Krishna/Arjuna visuals).

Configure API Key:
Open index.html and replace the MURF_KEY constant with your key:

JavaScript
const MURF_KEY = "YOUR_MURF_API_KEY_HERE";
Run the Project:
Right-click index.html in Cursor/VS Code and select "Open with Live Server".

Note: Using a local server is required for Microphone permissions and API security.

🧠 API Integration: Murf AI
The core "soul" of Saarthi AI is powered by the Murf AI Text-to-Speech API. This project utilizes the /v1/speech/generate endpoint to transform textual interview questions into high-quality, human-like audio.

Implementation Details
The project uses a centralized speak() function to handle all audio generation:

JavaScript
async function speak(text) {
    const res = await fetch("https://api.murf.ai/v1/speech/generate", {
        method: "POST",
        headers: { 
            "Content-Type": "application/json", 
            "api-key": MURF_KEY 
        },
        body: JSON.stringify({ 
            text: text, 
            voiceId: selectedVoice, // Dynamically set by Language Selection
            format: "mp3" 
        })
    });
    // ... logic to play audio stream ...
}
Dynamic Voice Mapping
To ensure professional multilingual quality, Saarthi maps user language choices to specific Murf Voice IDs:

English: en-US-terrell (Professional/Authoritative)

Hindi: hi-IN-madhur (Clear/Traditional)

Telugu: te-IN-manoj (Native/Fluent)

French: fr-FR-denis (Sophisticated)

🛠️ Technology Stack
Frontend: HTML5, CSS3 (Glassmorphism, Keyframe Animations).

Logic: Vanilla JavaScript (ES6+).

Voice Synthesis: Murf AI API.

Speech-to-Text: Web Speech API (webkitSpeechRecognition).

 Acknowledgments
Murf AI for providing the high-fidelity voices that bring Saarthi to life.

Inspired by the timeless dialogues of the Bhagavad Gita.
