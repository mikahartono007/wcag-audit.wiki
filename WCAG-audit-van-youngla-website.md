
1. Lighthouse Toegankelijkheidtest

• Wat is er gedaan: Ik heb de computer automatisch de website van YoungLA laten controleren op fouten.
• Wat ging er mis: De letters op de knoppen van "SALE" en "New Drop" zijn slecht te lezen omdat de kleur van de tekst te veel lijkt op de achtergrondkleur (slecht contrast). Ook hebben de pijltjes om naar het volgende kledingstuk te klikken geen naam in de code, waardoor de computer niet weet wat de knop doet.
• Oplossing: Maak de letters donkerder en geef de pijltjesknoppen een onzichtbaar label in de code (zoals aria-label="Volgende").

2. Toetsenbord Navigatie Test

• Wat is er gedaan: Ik heb geprobeerd om met de Tab-toets en de Enter-toets door de website te klikken zonder de muis te gebruiken.
• Wat ging er mis: De knop "Skip to content" werkt goed. Maar als je met het toetsenbord bij de menu's "For Him" of "For Her" komt, klappen de lijstjes met kleding (zoals shirts of broeken) niet open. Je kunt er met het toetsenbord dus niet bij.
• Oplossing: Zorg ervoor dat het menu ook openklapt als er via het toetsenbord op geklikt of gefocust wordt, en niet alleen met de muis.

3. Screenreader (Voorlees) Test

• Wat is er gedaan: Ik heb de website laten voorlezen door software die blinde mensen gebruiken.
• Wat ging er mis: Als de software de maten en kleuren voorleest, zegt de computer rare dingen zoals "[x] Black Wash" of "[-] Heather Grey". De computer begrijpt niet dat dit knoppen zijn om een kleur te kiezen. Ook de melding om de app te downloaden popt zomaar op en praat er heel irritant doorheen.
• Oplossing: Haal de rare tekens zoals [x] weg uit de code en vertel de computer dat het om keuzeknoppen gaat.

4. Interactieve Elementen Test

• Wat is er gedaan: Ik heb gekeken of alle knoppen, invulvakken en linkjes goed werken.
• Wat ging er mis: Bij het vakje waar je je e-mailadres kunt invullen voor de nieuwsbrief, staat geen officiële titel in de code. De computer weet daardoor niet wat er in het vak ingevuld moet worden. Ook als je een maat kiest (S, M, L), leest de voorleessoftware niet voor welke maat je op dat moment hebt aangeklikt.
• Oplossing: Geef het invulvak een duidelijke label-code en zorg dat de computer hardop zegt welke maat is gekozen.

5. Koppen en Landmark Test

• Wat is er gedaan: Ik heb gekeken of de website logisch is ingedeeld met koppen (zoals Hoofdstuk 1, 1.1, etc.).
• Wat ging er mis: De indeling van de website klopt niet. De tekst "Over 165,137+ Reviews" is ingesteld als een grote tussenkop, terwijl de belangrijke namen van de kledingstukken daarboven helemaal geen koptekst hebben. Hierdoor raak je de weg kwijt als je de website via koppen probeert te lezen.
• Oplossing: Maak van de productnamen echte koppen en zet de reviews in een logische volgorde daaronder.
