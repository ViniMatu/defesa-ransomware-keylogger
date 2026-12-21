# Plano de Resposta a Incidente

Montei este plano com base no ciclo do NIST SP 800-61, que divide a resposta em fases. A ideia é ter um roteiro simples para seguir quando algo acontecer, em vez de decidir tudo no susto.

## 1. Preparação

É tudo o que precisa estar pronto antes de um incidente:

- saber quais são os sistemas e dados mais críticos;
- ter backups offline ou imutáveis, com a restauração testada;
- ter uma lista de quem acionar (TI, jurídico, comunicação, diretoria);
- manter os logs centralizados, guardados por tempo suficiente;
- ter proteção de endpoint em todas as máquinas;
- fazer simulações de vez em quando, para o time não ver o plano pela primeira vez durante uma crise.

## 2. Detecção e análise

Aqui a pergunta é: o que disparou o alerta, e ele é real? Confirmado o incidente, é preciso entender o tamanho dele (quais máquinas, contas e dados foram afetados), definir a gravidade e começar a registrar tudo com data e hora. Essa linha do tempo ajuda muito depois.

## 3. Contenção

O objetivo é impedir que o problema se espalhe.

| Ransomware | Keylogger |
|---|---|
| Isolar as máquinas afetadas | Isolar a máquina |
| Bloquear contas comprometidas | Trocar as senhas usando outro dispositivo |
| Proteger e desconectar os backups | Encerrar sessões e tokens ativos |
| Bloquear endereços e arquivos maliciosos conhecidos | Bloquear os destinos para onde os dados estavam indo |

## 4. Erradicação

Remover o malware e tudo o que ele criou para se manter ativo, corrigir a falha que permitiu a entrada e, se necessário, reinstalar as máquinas. Também é hora de procurar se outras máquinas foram afetadas.

## 5. Recuperação

Restaurar os sistemas a partir de backups limpos, voltar à operação aos poucos e manter um monitoramento mais atento nas semanas seguintes.

## 6. Depois do incidente

Talvez a fase mais importante para não repetir o problema. Vale reunir o time e conversar sobre o que funcionou, o que falhou, quanto tempo se levou para perceber e para responder e quais alertas novos precisam ser criados. Também é o momento de verificar se a LGPD exige comunicação à ANPD e às pessoas afetadas.
