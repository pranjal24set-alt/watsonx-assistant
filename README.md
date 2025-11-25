# watsonx-assistant
<!DOCTYPE html>
<html lang=”en”>
<head>
       <meta charset=”UTF-8”>
       <title>IBM Watson Assistant Tutorial</title>
       <style>
             Body {
                        Background-color: 0f4f4f9;
                        Font-family: Arial, sans-serif;
                        Text-allign: center;
                        Padding-top: 100px;
                 }
               h1 {
                       color: 00b62a4;
                       font-size: 40px;
                     }
       </style>
</head>
<body>
<script>
  window.watsonAssistantChatOptions = {
    integrationID: "bf797f88-32dd-46ea-ba65-7d7e1a77f8c3", // The ID of this integration.
    region: "eu-de", // The region your integration is hosted in.
    serviceInstanceID: "f3448d89-2304-49d9-87ab-b12ae3143d98", // The ID of your service instance.
    onLoad: async (instance) => { await instance.render(); }
  };
  setTimeout(function(){
    const t=document.createElement('script');
    t.src="https://web-chat.global.assistant.watson.appdomain.cloud/versions/" + (window.watsonAssistantChatOptions.clientVersion || 'latest') + "/WatsonAssistantChatEntry.js";
    document.head.appendChild(t);
  });
</script>
      <h1>Welcome to IBM Class Watson Assistant Tutorial</h1>
</body>
</html>
