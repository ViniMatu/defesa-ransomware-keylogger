# Defesa contra Ransomware e Keylogger

Este repositório faz parte do desafio de Segurança da Informação da DIO. Em vez de focar em como esses malwares são construídos, eu quis olhar para o outro lado: o que dá para fazer para evitar que eles causem estrago, como perceber que algo está acontecendo e o que fazer quando já aconteceu.

Não há código malicioso aqui, apenas documentação, uma regra de detecção e um checklist.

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
└── checklists/
    └── checklist-hardening.md
```

Sugiro começar pelos textos sobre [ransomware](docs/01-ransomware.md) e [keylogger](docs/02-keylogger.md), depois passar pelo [plano de resposta a incidente](docs/03-resposta-a-incidente.md) e terminar nas [reflexões](docs/04-reflexoes.md), que é onde junto o que mais me marcou durante o estudo. A pasta [deteccao](deteccao/) tem uma regra Sigma comentada e o [checklist](checklists/checklist-hardening.md) resume as medidas de proteção em formato prático.

## Em poucas palavras

O que eu levo desse desafio é que não existe uma ferramenta que resolva tudo. Backup offline e testado, MFA, atualização dos sistemas, monitoramento e pessoas bem orientadas funcionam juntos, e cada um cobre uma brecha que o outro deixa.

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
