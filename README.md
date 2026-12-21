# Defesa contra Ransomware e Keylogger

Este repositório faz parte do desafio de Segurança da Informação da DIO. A proposta do desafio é construir pequenas provas de conceito de um ransomware e de um keylogger para entender como essas ameaças funcionam por dentro. A partir daí, eu quis olhar principalmente para o outro lado: o que dá para fazer para evitar que elas causem estrago, como perceber que algo está acontecendo e o que fazer quando já aconteceu.

## Aviso

O código aqui é apenas educacional e foi feito para rodar de forma controlada, no meu próprio ambiente de teste. O ransomware atua somente dentro da pasta `test_files/` e tem seu par de descriptografia; o keylogger grava apenas em um arquivo local e não envia nada para lugar nenhum. Nada disso deve ser usado em máquinas ou dados de terceiros. O objetivo de estudar o funcionamento é conseguir defender melhor.

## Como está organizado

```
.
├── README.md
├── docs/
│   ├── 01-ransomware.md
│   ├── 02-keylogger.md
│   ├── 03-resposta-a-incidente.md
│   └── 04-reflexoes.md
├── deteccao/
│   ├── README.md
│   └── sigma-exclusao-shadow-copies.yml
├── checklists/
│   └── checklist-hardening.md
├── ransonware/
│   ├── ransoware.py
│   ├── descriptografar.py
│   └── test_files/
└── keylogger/
    ├── keylogger.py
    └── keylogger.pyw
```

## O que foi implementado

### Ransomware (pasta `ransonware/`)

Uma prova de conceito escrita em Python usando a biblioteca `cryptography` (Fernet, que é criptografia simétrica AES). O script `ransoware.py` faz o ciclo completo de um ransomware em pequena escala:

- gera uma chave simétrica e a salva em `chave.key`;
- percorre a pasta `test_files/` em busca de arquivos;
- criptografa cada arquivo no lugar, pulando o próprio script e a chave;
- escreve uma nota de resgate (`LEIA ISSO.txt`) simulando a cobrança.

O `descriptografar.py` é o par inverso: com a mesma chave, ele restaura os arquivos da pasta de teste. Implementar os dois lados deixou claro, na prática, por que a etapa de criptografia é rápida e por que, sem a chave ou sem backup, a recuperação fica inviável.

### Keylogger (pasta `keylogger/`)

Uma prova de conceito usando a biblioteca `pynput`. O `keylogger.py` registra um listener de teclado que escreve as teclas digitadas em um arquivo de log, tratando teclas especiais (espaço, enter, tab) e ignorando modificadores como shift e ctrl. O `keylogger.pyw` é a mesma lógica salva com a extensão `.pyw`, que no Windows roda sem abrir janela de console — o que ajudou a entender por que esse tipo de ameaça costuma passar despercebido pela vítima.

### Documentação defensiva (pastas `docs/`, `deteccao/`, `checklists/`)

É onde está o foco principal do estudo:

- [docs/01-ransomware.md](docs/01-ransomware.md) e [docs/02-keylogger.md](docs/02-keylogger.md): como cada ameaça funciona, mapeada no MITRE ATT&CK, com prevenção, detecção e resposta;
- [docs/03-resposta-a-incidente.md](docs/03-resposta-a-incidente.md): um plano de resposta a incidente baseado no ciclo do NIST SP 800-61;
- [docs/04-reflexoes.md](docs/04-reflexoes.md): o que mais me marcou durante o estudo;
- [deteccao/](deteccao/): uma regra no formato Sigma que alerta sobre a exclusão de Volume Shadow Copies, um passo típico de ransomware (técnica T1490);
- [checklists/checklist-hardening.md](checklists/checklist-hardening.md): as medidas de proteção resumidas em formato prático.

## Em poucas palavras

O que eu levo desse desafio é que não existe uma ferramenta que resolva tudo. Backup offline e testado, MFA, atualização dos sistemas, monitoramento e pessoas bem orientadas funcionam juntos, e cada um cobre uma brecha que o outro deixa. Entender como o ataque é construído foi o que me ajudou a enxergar onde cada uma dessas defesas se encaixa.

## Referências

- [MITRE ATT&CK](https://attack.mitre.org/)
- [CISA - #StopRansomware Guide](https://www.cisa.gov/stopransomware)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-61 - Incident Response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [SigmaHQ](https://github.com/SigmaHQ/sigma)
- [No More Ransom](https://www.nomoreransom.org/)

## Autor

Vinicius Matumoto Diogo, estudante de Ciência da Computação na UNIFESP.

[LinkedIn](#) · [GitHub](#)
