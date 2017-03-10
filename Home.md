using System;
using System.Collections.Generic;
using System.Linq;
using System.Speech.Synthesis;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            // Initialize a new instance of the SpeechSynthesizer.
            SpeechSynthesizer synth = new SpeechSynthesizer();

            // Configure the audio output. 
            synth.SetOutputToDefaultAudioDevice();

            // Speak a string.

            synth.SelectVoiceByHints(VoiceGender.Female);
            synth.Rate = -1;
            synth.Speak("This example demonstrates a basic use of Speech Synthesizer");


            string s = "A voice is an installed speech synthesis engine, which is also referred to as a text - to - speech engine or a TTS engine.The SpeechSynthesizer object uses a voice to generate speech from text.The properties of the VoiceInfo object identify a voice and describe its characteristics. The most defining characteristic of a voice is its Culture, which defines the single language that a voice can speak." +
                        "The Voice property returns a VoiceInfo object that contains information about the current voice in use by the SpeechSynthesizer. You can also use a VoiceInfo object to get information about any of the voices that are installed on the system, as returned by the GetInstalledVoices() method.See InstalledVoice for more information.";

            synth.Speak(s);



            Console.WriteLine();
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey();
        }
    }
}
