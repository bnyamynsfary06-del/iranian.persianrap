<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GPT Pro + Gemini Pro</title>

<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700&display=swap" rel="stylesheet">

<style>
body{
    margin:0;
    font-family:'Vazirmatn',sans-serif;
    background:linear-gradient(135deg,#6366f1,#9333ea);
    min-height:100vh;
    display:flex;
    flex-direction:column;
}
.header{
    background:white;
    padding:15px;
    text-align:center;
    font-weight:700;
    font-size:18px;
}
.chat-box{
    flex:1;
    padding:15px;
    overflow-y:auto;
}
.message{
    margin-bottom:15px;
    padding:12px 15px;
    border-radius:15px;
    max-width:80%;
    line-height:1.6;
}
.user{
    background:#e0e7ff;
    align-self:flex-end;
}
.bot{
    background:white;
}
.input-area{
    display:flex;
    gap:10px;
    padding:15px;
    background:white;
}
input,select{
    padding:10px;
    border-radius:10px;
    border:1px solid #ddd;
    font-family:inherit;
}
input{
    flex:1;
}
button{
    background:#6366f1;
    color:white;
    border:none;
    padding:10px 18px;
    border-radius:10px;
    cursor:pointer;
}
button:active{
    transform:scale(0.95);
}
.loading{
    opacity:0.6;
    font-size:14px;
}
</style>
</head>

<body>

<div class="header">
🧠 GPT Pro + Gemini Pro
</div>

<div class="chat-box" id="chat"></div>

<div class="input-area">
<select id="model">
<option value="gpt">GPT Pro</option>
<option value="gemini">Gemini Pro</option>
</select>

<input type="text" id="userInput" placeholder="سوالت رو بپرس...">

<button onclick="sendMessage()">ارسال</button>
</div>

<script>

async function sendMessage(){
    const input=document.getElementById("userInput");
    const chat=document.getElementById("chat");
    const model=document.getElementById("model").value;

    if(!input.value.trim()) return;

    const userMsg=document.createElement("div");
    userMsg.className="message user";
    userMsg.textContent=input.value;
    chat.appendChild(userMsg);

    const loading=document.createElement("div");
    loading.className="message bot loading";
    loading.textContent="در حال پردازش...";
    chat.appendChild(loading);

    chat.scrollTop=chat.scrollHeight;

    try{
        const response=await fetch("https://YOUR_SERVER_API/ask",{
            method:"POST",
            headers:{
                "Content-Type":"application/json"
            },
            body:JSON.stringify({
                message:input.value,
                model:model
            })
        });

        const data=await response.json();
        loading.remove();

        const botMsg=document.createElement("div");
        botMsg.className="message bot";
        botMsg.textContent=data.reply;
        chat.appendChild(botMsg);

    }catch(error){
        loading.textContent="خطا در اتصال به سرور";
    }

    input.value="";
    chat.scrollTop=chat.scrollHeight;
}

</script>

</body>
</html>
