# Guss-the-word<!DOCTYPE html>
<html>
<head>
    <title>Word Guessing Game</title>

    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #f19ce6, #ffbfe0);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .box {
            background: linear-gradient(135deg, #ffffff, #f3f4ff);
            padding: 100px;
            width: 370px;
            border-radius: 18px;
            text-align: center;
            box-shadow: 0 12px 25px rgba(0,0,0,0.3);
            animation: pop 0.6s ease;
        }

        @keyframes pop {
            from { transform: scale(0.9); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        h2 {
            color: #ff9071;
            margin-bottom: 10px;
        }

        .hint {
            background-color: #ffeaa7;
            color: #2d3436;
            padding: 8px;
            border-radius: 8px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .word {
            font-size: 26px;
            letter-spacing: 10px;
            color: #2c3e50;
            margin: 20px 0;
        }

        input {
            padding: 8px;
            width: 85px;
            font-size: 16px;
            border: 2px solid #f67266;
            border-radius: 8px;
            outline: none;
        }

        button {
            padding: 8px 18px;
            margin-left: 5px;
            font-size: 16px;
            background: linear-gradient(135deg, #f4bd75, #f3f869);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        button:hover {
            transform: scale(1.05);
        }

        #msg {
            font-weight: bold;
            color: #00b894;
            margin-top: 10px;
        }

        .footer {
            margin-top: 15px;
            color: #636e72;
            font-size: 14px;
        }
    </style>
</head>

<body>

<div class="box">
    <h2>🎯 Word Guessing Game  </h2>

    <div class="hint">Hint: <span id="hint"></span></div>

    <div class="word" id="display"></div>

    <input type="text" id="letter" maxlength="1" placeholder="A-Z">
    <button onclick="guess()">Guess</button>

    <p id="msg"></p>

    <div class="footer">Have fun guessing! 🎉</div>
</div>

<script>
    const words = [
        {word: "apple", hint: "A tasty fruit"},
        {word: "coding", hint: "Programming activity"},
        {word: "Crome", hint: "A browser"},
        {word: "javascript", hint: "Language of the web"},
        {word:"python", hint: "snake programing languge"}
    ];

    let selected = words[Math.floor(Math.random() * words.length)];
    let word = selected.word;
    let guessed = [];

    document.getElementById("hint").innerText = selected.hint;

    function update() {
        let output = "";
        for (let i = 0; i < word.length; i++) {
            output += guessed.includes(word[i]) ? word[i] + " " : "_ ";
        }
        document.getElementById("display").innerText = output;
    }

    update();

    function guess() {
        let input = document.getElementById("letter");
        let letter = input.value.toLowerCase();
        input.value = "";

        if (letter === "") {
            alert("Please enter a letter 😊");
            return;
        }

        if (guessed.includes(letter)) {
            alert("Already guessed!");
            return;
        }

        guessed.push(letter);
        update();

        if (!document.getElementById("display").innerText.includes("_")) {
            document.getElementById("msg").innerText = "🎉 Congratulations! You Won!";
        }
    }
</script>

</body>
</html>
