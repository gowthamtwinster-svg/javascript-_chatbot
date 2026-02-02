# javascript-_chatbot
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Simple Chat Bot</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            text-align: center;
            padding-top: 50px;
        }
        #chatbox {
            width: 300px;
            margin: auto;
            background: white;
            padding: 15px;
            border-radius: 10px;
        }
        input {
            width: 80%;
            padding: 8px;
        }
        button {
            padding: 8px 10px;
            margin-top: 10px;
        }
        #response {
            margin-top: 15px;
            color: blue;
        }
    </style>
</head>
<body>

<div id="chatbox">
    <h2>Chat Bot 🤖</h2>
    <input type="text" id="userInput" placeholder="Type a message">
    <br><br>
    <button onclick="chatBot()">Send</button>
    <p id="response"></p>
</div>

<script>
    function chatBot() {
        let input = document.getElementById("userInput").value.toLowerCase();
        let reply = "";

        if (input === "hi" || input === "hello") {
            reply = "Hello! How can I help you?";
        } 
        else if (input === "how are you") {
            reply = "I'm fine! What about you?";
        } 
        else if (input === "what is your name") {
            reply = "I am a simple JavaScript Chatbot.";
        } 
        else if (input === "bye") {
            reply = "Goodbye! Have a nice day 😊";
        } 
        else {
            reply = "Sorry, I don't understand that.";
        }

        document.getElementById("response").innerText = reply;
    }
</script>

</body>
</html>
