
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>h.</title>

<style>
* {
    box-sizing: border-box;
}

body {
    background-color: #000000 !important;
    font-family: Georgia, serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    padding: 20px;
}

.container {
    text-align: center;
    max-width: 500px;
    width: 100%;
}

.envelope {
    font-size: 80px;
    cursor: pointer;
}

button {
    background: #b98b78;
    color: white;
    border: none;
    padding: 12px 25px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
}

.letter {
    display: none;
    background: white;
    color: #333333;
    padding: 30px;
    margin-top: 20px;
    text-align: left;
    line-height: 1.8;
    border-radius: 5px;
}

.letter h2 {
    border-bottom: 1px solid #ddd;
    padding-bottom: 10px;
}

</style>
</head>

<body>

<div class="container">

    <div id="opening">
        <div class="envelope">💌</div>
        <h2 style="color:white;">You have a letter.</h2>
        <button onclick="openLetter()">open</button>
    </div>

    <div class="letter" id="letter">

        <h2>Dear You,</h2>

        <p>
        You know, sometimes I catch myself thinking about how different my life would be if I hadn’t met you, and honestly, I wouldn’t want to imagine it. You probably don’t remember writing them, but I still remember that Christmas when you wrote me your 22 reasons. I never really got to tell you how much that meant to me. It is something that has stayed with me through all these years. You might have forgotten the words you wrote, but I never forgot how they made me feel. And that’s what makes it even more special to me, the fact that they came from you.
        </p>

        <p>
        And if you’re wondering why I’m saying this, I just want to let you know that you are one of the best presents life has ever given me. We might not have what everybody else has, we barely see each other, we barely talk, but I can guarantee you that, no matter what happens or where we stand, I'll always be here for you. I love you,
        </p>

        <p>
        I hardly do. Merry Christmas, baby!
        </p>

        <p>
        Sincerely yours,<br>
        Kate
        </p>

    </div>

</div>

<script>
function openLetter() {
    document.getElementById("opening").style.display = "none";
    document.getElementById("letter").style.display = "block";
}
</script>

</body>
</html>
