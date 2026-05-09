/**
 * ✨ Character Voice Intro: Mysterious character-voiced introduction.
 */
async function playCharacterIntro(text) {
    const audioBuffer = await geminiTTS.synthesize({
        text: text,
        voiceStyle: "Mysterious / Poetic", // Matches tone of The Last Light of the Hollow
        project: "Holuwadamilare Comics"
    });
    audioPlayer.play(audioBuffer);
}