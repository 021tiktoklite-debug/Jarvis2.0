<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS DANIEL</title>
<style>
body{
    margin:0;
    background:black;
    color:#00d9ff;
    font-family:Arial;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    overflow:hidden;
}
.container{
    text-align:center;
    border:2px solid #00d9ff;
    padding:30px;
    border-radius:20px;
    box-shadow:0 0 20px #00d9ff;
    background:rgba(0,0,0,0.8);
}
h1{
    font-size:50px;
    text-shadow:0 0 20px #00d9ff;
}
button{
    padding:15px 30px;
    font-size:20px;
    border:none;
    border-radius:10px;
    cursor:pointer;
    background:#00d9ff;
    color:black;
    font-weight:bold;
}
#resposta{
    margin-top:20px;
    font-size:20px;
}
</style>
</head>
<body>

<div class="container">
    <h1>JARVIS DANIEL</h1>
    <button onclick="ativarJarvis()">🎤 Falar</button>
    <div id="resposta">Aguardando comando...</div>
</div>

<script>
function falar(texto){
    const voz = new SpeechSynthesisUtterance(texto);
    voz.lang = "pt-BR";
    speechSynthesis.speak(voz);
}

function ativarJarvis(){
    const reconhecimento = new(window.SpeechRecognition || window.webkitSpeechRecognition)();
    reconhecimento.lang = "pt-BR";

    reconhecimento.onstart = () =>{
        document.getElementById("resposta").innerText = "Escutando...";
    }

    reconhecimento.onresult = (event)=>{
        const comando = event.results[0][0].transcript.toLowerCase();
        document.getElementById("resposta").innerText = "Você disse: " + comando;

        if(comando.includes("youtube")){
            falar("Abrindo YouTube");
            window.open("https://youtube.com");
        }
        else if(comando.includes("google")){
            falar("Abrindo Google");
            window.open("https://google.com");
        }
        else if(comando.includes("horas")){
            const hora = new Date().toLocaleTimeString();
            falar("Agora são " + hora);
        }
        else if(comando.includes("olá") || comando.includes("oi")){
            falar("Olá Daniel, como posso ajudar?");
        }
        else{
            falar("Comando não reconhecido");
        }
    }

    reconhecimento.start();
}
</script>

</body>
</html>
