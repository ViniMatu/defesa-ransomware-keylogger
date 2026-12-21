# Ransomware

## O que é

Ransomware é um malware que criptografa os arquivos da vítima e cobra um resgate, normalmente em criptomoeda, para devolver o acesso. Nos últimos anos ficou comum a chamada dupla extorsão: antes de criptografar, o atacante copia os dados e ameaça publicá-los caso o pagamento não aconteça. Ou seja, mesmo quem tem backup ainda pode ser pressionado.

## Como um ataque costuma acontecer

Uma coisa que me chamou atenção é que a criptografia é a última etapa, não a primeira. Até chegar nela, o atacante normalmente passa por um caminho parecido com este:

| Etapa | O que acontece | MITRE ATT&CK |
|---|---|---|
| Entrada | Phishing, RDP exposto, VPN desatualizada ou senha vazada | T1566, T1133 |
| Execução e persistência | O código roda e se garante para continuar ativo após reiniciar | T1059, T1547 |
| Movimentação lateral | O atacante explora a rede procurando servidores e backups | T1021 |
| Exfiltração | Cópia dos dados para fora, para a dupla extorsão | T1041, T1567 |
| Bloqueio da recuperação | Backups e cópias de sombra são apagados | T1490 |
| Impacto | Os arquivos são criptografados e aparece a nota de resgate | T1486 |

Cada uma dessas etapas é uma chance de impedir ou perceber o ataque. Quanto mais cedo isso acontece, menor o estrago.

## Prevenção

O controle mais importante, na minha visão, é o backup. Mas não qualquer backup: ele precisa ter uma cópia desconectada da rede ou imutável, senão é criptografado junto com o resto. A regra 3-2-1 (três cópias, em duas mídias diferentes, uma fora do local) ajuda, e o ponto que muita gente esquece é testar a restauração de vez em quando.

Além disso, vale manter os sistemas atualizados, principalmente o que está exposto à internet, como VPN e firewall. MFA em acessos remotos e contas administrativas dificulta muito o uso de senhas vazadas. RDP não deveria ficar aberto direto para a internet. Usuários comuns não precisam de permissão de administrador, e separar a rede em segmentos ajuda a conter o atacante caso ele entre. Por fim, filtro de e-mail e treinamento contra phishing, já que muitos ataques começam por um clique.

## Detecção

Alguns sinais que um time de monitoramento pode observar:

- muitos arquivos sendo alterados ou renomeados em pouco tempo, às vezes com uma extensão estranha;
- comandos que apagam cópias de sombra ou backups (a regra na pasta `deteccao` trata disso);
- antivírus ou logs sendo desativados;
- logins em horários ou locais fora do padrão;
- volume alto de dados saindo da rede para destinos desconhecidos.

Uma ideia que achei interessante são os arquivos-isca: arquivos que ninguém deveria abrir, espalhados em pastas compartilhadas. Se alguém mexer neles, é um forte indício de que algo está errado.

## Resposta

Se o ataque acontecer, o primeiro passo é isolar as máquinas afetadas da rede. O ideal é não desligar, porque informações importantes para a investigação ficam na memória. Depois disso, entra o plano de resposta a incidente (descrito em [03-resposta-a-incidente.md](03-resposta-a-incidente.md)).

Vale identificar qual é a variante do ransomware e checar no site No More Ransom se já existe uma ferramenta gratuita para recuperar os arquivos. Antes de restaurar o backup, é importante descobrir por onde o atacante entrou, senão ele volta. E, se houver dados pessoais envolvidos, a LGPD pode exigir comunicação à ANPD e aos titulares.

Sobre pagar o resgate: órgãos como a CISA e o FBI recomendam não pagar. Não há garantia de que os arquivos serão devolvidos, o dinheiro financia novos ataques e a empresa passa a ser vista como alvo que paga.
