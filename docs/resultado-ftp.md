# Teste controlado de FTP com Medusa

## Alvo
Metasploitable 2 na rede Host-only: `192.168.56.101`.

## Preparação
Foi criada uma lista pequena de senhas em `wordlists/senhas.txt`:
- 123456
- password
- msfadmin

## Comando
```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/projeto-ciberseguranca/wordlists/senhas.txt -M ftp -t 1
```

## Resultado
A execução foi relatada como concluída conforme esperado. A saída bruta do terminal não foi guardada, então este documento não afirma qual linha específica foi exibida nem registra uma senha descoberta como evidência independente.

## Aprendizado
Serviços de autenticação expostos podem ser alvo de tentativas automatizadas. Senhas padrão ou fracas aumentam o risco. Em ambientes reais, é importante limitar tentativas, monitorar logs e remover credenciais padrão.
