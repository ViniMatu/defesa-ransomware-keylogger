# Regras de detecção

Aqui está uma regra escrita no formato [Sigma](https://github.com/SigmaHQ/sigma), um padrão aberto para regras de detecção que pode ser convertido para várias ferramentas de monitoramento, como Splunk, Elastic, Microsoft Sentinel e Wazuh.

## sigma-exclusao-shadow-copies.yml

A regra alerta quando alguém tenta apagar as Volume Shadow Copies do Windows, que são cópias usadas para restaurar arquivos.

Escolhi esse comportamento porque é um passo bem típico de ransomware: antes de criptografar, ele apaga essas cópias para que a vítima não consiga recuperar os arquivos sozinha (técnica T1490 no MITRE ATT&CK). Se esse alerta disparar a tempo, ainda existe uma chance de agir antes da criptografia.

Nem todo alerta será um ataque. Administradores e softwares de backup também podem mexer nessas cópias. Por isso é preciso olhar o contexto: quem executou, em qual máquina e em que horário.

## Como converter

Com o [sigma-cli](https://github.com/SigmaHQ/sigma-cli), por exemplo para Splunk:

```bash
pip install sigma-cli
sigma plugin install splunk
sigma convert -t splunk -p splunk_windows sigma-exclusao-shadow-copies.yml
```
