# JARVIS Android (v0.1)

Assistente pessoal por voz e texto, em Kotlin + Jetpack Compose, com IA real (API da Anthropic, com uso de ferramentas).

## Como gerar o APK

### Opção A: Android Studio
1. Abra a pasta `Jarvis` no Android Studio (versão Koala ou mais nova) e aguarde o Gradle sincronizar.
2. Conecte o POCO X7 com depurar por USB ligado e clique em Run, ou use Build > Build APK(s).

### Opção B: GitHub (sem instalar nada)
1. Crie um repositório e envie todo o conteúdo desta pasta (incluindo `.github`).
2. Abra a aba Actions > "Build APK" > Run workflow.
3. Quando terminar, baixe o artefato `jarvis-debug-apk`, descompacte e instale o `app-debug.apk` no celular.

## Primeiro uso
1. Crie uma chave em console.anthropic.com e cole em Configurações > Chave de API.
2. Toque no círculo, permita o microfone e fale.
3. Configurações > Permissões: conceda contatos/ligações; ative o acesso a notificações se quiser que ele leia notificações.
4. HyperOS: em Configurações do Android > Apps > JARVIS, ative "Inicialização automática" e deixe a bateria em "Sem restrições".

## O que está implementado
- Voz: SpeechRecognizer (pt-BR) e TextToSpeech; botão central com animações; texto também funciona.
- IA com contexto (últimas 20 mensagens) e ferramentas: abrir app, voltar ao início, abrir configurações, volume, lanterna, abrir site, pesquisar no navegador, controlar música, tocar música no Spotify/YouTube Music, abrir playlist, WhatsApp, ligar, ler notificações, salvar memória, data e hora.
- Confirmação por diálogo e por voz antes de enviar mensagem ou ligar.
- Memória (Room): histórico e fatos salvos, ambos apagáveis nas configurações. Chave de API criptografada no aparelho.

## Limitações conhecidas
- Não fecha outros apps (o Android não permite); só volta para a tela inicial.
- Wi-Fi, Bluetooth e dados: abre a tela certa, mas o toque final é seu.
- WhatsApp: abre a conversa com o texto pronto; o envio automático é opcional e usa acessibilidade (pode quebrar se o WhatsApp mudar a tela).
- Tocar música específica depende do Spotify/YouTube Music aceitarem o comando; se não aceitarem, abre a busca.
- Ainda NÃO tem palavra de ativação (fica para a etapa 8, com Porcupine).
- A lanterna pode apagar quando o Android encerra o app.
