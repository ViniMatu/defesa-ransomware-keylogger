# Keylogger

## O que é

Keylogger é um tipo de spyware que registra o que a pessoa digita, como senhas, mensagens e dados de cartão, e envia isso para o atacante. Ele pode ser um programa escondido no computador ou até um dispositivo físico colocado entre o teclado e a máquina.

Na prática, é comum ele vir como parte de algo maior, como os infostealers (malwares que roubam credenciais) ou trojans de acesso remoto.

## Como se encaixa no MITRE ATT&CK

| Etapa | Técnica |
|---|---|
| Entrega | T1566 (phishing), além de programas piratas e downloads duvidosos |
| Captura | T1056.001 (Input Capture: Keylogging) |
| Persistência | T1547 (execução automática ao iniciar) |
| Envio dos dados | T1041, T1567 |

## Prevenção

O que mais faz diferença aqui é o MFA. Se a senha for capturada mas o acesso ainda exigir um segundo fator, o atacante fica com uma informação de pouco valor. Chaves físicas e passkeys são ainda melhores, porque não dependem de nada que a pessoa digite.

Um gerenciador de senhas com preenchimento automático também ajuda, já que reduz o quanto a senha é digitada. Fora isso, valem os cuidados de sempre: antivírus ou EDR atualizado, não usar conta de administrador no dia a dia, evitar software pirata e extensões de navegador desconhecidas. Em computadores compartilhados ou públicos, vale olhar a conexão do teclado, por causa dos keyloggers físicos.

## Detecção

Keyloggers tentam ser discretos, mas deixam rastros:

- programas desconhecidos que iniciam junto com o sistema;
- executáveis sem assinatura rodando de pastas como `AppData` ou `Temp`;
- conexões de saída em intervalos regulares para endereços suspeitos;
- máquinas de usuários enviando dados para webhooks, bots de mensagem ou servidores de e-mail;
- logins com a senha correta vindos de lugares incomuns, o que pode indicar que a senha já foi capturada.

## Resposta

Ao confirmar um keylogger, a máquina deve ser isolada e todas as senhas usadas nela precisam ser trocadas, e isso tem que ser feito a partir de outro dispositivo, senão a senha nova também é capturada. Também é preciso encerrar sessões ativas, entender o que pode ter sido exposto e por quanto tempo e, geralmente, reinstalar o sistema. Vale procurar os mesmos sinais em outras máquinas da rede.

O keylogger deixa bem claro que depender só de senha é frágil. Encontrar o malware é importante, mas o que mais protege é fazer com que a senha roubada não sirva para nada sozinha.
