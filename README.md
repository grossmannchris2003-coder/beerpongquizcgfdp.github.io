# beerpongquizcgfdp.github.io
Bierpongquiz zur Kommunalwahl 2025 von Chris Großmann (FDP)
[!DOCTYPE html.index.html](https://github.com/user-attachments/files/22175678/DOCTYPE.html.index.html)
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anröchte | Deine Frage</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #f0f0f0;
            text-align: center;
            padding: 20px;
        }
        .container {
            background-color: #ffffff;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            max-width: 600px;
            width: 100%;
        }
        h2 {
            font-size: 1.5rem;
            color: #333;
            margin-bottom: 20px;
        }
        .question {
            font-size: 2rem;
            color: #007bff;
            font-weight: bold;
            margin-bottom: 30px;
        }
        .button {
            background-color: #007bff;
            color: #fff;
            padding: 15px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            text-decoration: none;
            transition: background-color 0.3s;
        }
        .button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>Deine Frage an den Kandidaten:</h2>
        <div id="question-text" class="question"></div>
        <a href="javascript:void(0)" class="button" onclick="window.location.reload();">Nächste Frage</a>
    </div>

    <script>
        const questions = [
            "Wenn du eine Sache in unserem Dorf verbessern könntest, was wäre das?",
            "Was ist das Wichtigste, das ein Bürgermeister für junge Leute tun kann?",
            "Was ist das erste, was dir zu Anröchte einfällt, wenn du morgens aufwachst?",
            "Wenn wir heute eine neue Regel für Anröchte einführen könnten, welche wäre das?",
            "Nenne ein Problem, das dich im Alltag nervt, wenn du in Anröchte unterwegs bist.",
            "Welchen Ort oder Service in Anröchte würdest du gerne öfter nutzen, wenn er besser wäre?",
            "Wo siehst du das größte Potenzial für junge Leute in Anröchte?",
            "Was ist das Wichtigste, das ein Ratsmitglied für dich tun kann?",
            "Was ist dein Highlight der Woche in Anröchte gewesen?",
            "Wenn du mir eine Sache mit auf den Weg geben könntest, die ich unbedingt anpacken muss, welche wäre das?",
            "Auf einer Skala von 1 bis 10: Wie wichtig ist dir ein Eigenheim im Dorf?",
            "Auf einer Skala von 1 bis 10: Wie sehr beeinträchtigt die Digitalisierung der Verwaltung deinen Alltag?",
            "Auf einer Skala von 1 bis 10: Wie zufrieden bist du mit dem Freizeitangebot für junge Leute in Anröchte?",
            "Wenn du 10.000 € für deine Gemeinde hättest, in welches Projekt würdest du es am dringendsten investieren?",
            "Stell dir vor, du könntest nur über ein Thema in der Kommunalpolitik mitbestimmen. Welches wäre das?",
            "Was hältst du von den Plänen zur Reaktivierung der WLE-Bahnstrecke?",
            "Wie wichtig sind dir sichere Radwege?",
            "Wie oft hast du den Helmo-Bus im letzten Jahr benutzt?",
            "Was fehlt dir persönlich in Anröchte am meisten?",
            "Was ist die wichtigste Eigenschaft, die ein Ratsmitglied mitbringen muss?",
            "Was ist das größte Potenzial, um Altenmellrich noch attraktiver zu machen?",
            "Was wünschst du dir am meisten für das Ehrenamt und die Vereine in Klieve?",
            "Was macht das DGH zum besten Ort für unseren Spieleabend?",
            "Wie kann die Gemeinde schneller und moderner werden?",
            "Was ist das erste, was dir zu 'Bürokratie' einfällt?",
            "Hast du das Gefühl, dass es in Anröchte genug Arbeitsplätze für junge Leute gibt?",
            "Was fehlt dir an deinem Heimatort?",
            "Was ist das größte Anliegen der Bürger in deinem Wahlbezirk?",
            "Welches Thema sollte in Anröchte deiner Meinung nach von der Politik angepackt werden?",
            "Was ist der größte Wunsch der Bürger in deinem Wahlbezirk?",
            "Was würdest du in Anröchte ändern, wenn du Bürgermeister wärst?",
            "Was macht Anröchte für dich besonders lebenswert?",
            "Was ist dein persönlicher Lieblingsplatz in Anröchte?",
            "Welche Verbesserung im Bereich Mobilität würdest du als Erstes umsetzen?",
            "Was ist deiner Meinung nach das größte Problem, das wir in Anröchte haben?",
            "Was ist deine größte Hoffnung für die Zukunft von Anröchte?",
            "Welche App der Gemeinde würdest du dir wünschen?",
            "Wer ist eine lokale Heldin oder ein lokaler Held, der mehr Anerkennung verdient?",
            "Was ist wichtiger: Freie Fahrt für Autos oder mehr Sicherheit für Fahrradfahrer?",
            "Welches Wort beschreibt die Kommunalpolitik in Anröchte am besten?"
        ];

        function getRandomQuestion() {
            const randomIndex = Math.floor(Math.random() * questions.length);
            return questions[randomIndex];
        }

        document.getElementById('question-text').innerText = getRandomQuestion();
    </script>
</body>
</html>
