# Análise HTTP / DVWA

## Reconhecimento
Comando:
```bash
nmap -sV -p 80 192.168.56.101
```
Resultado informado: porta 80/tcp aberta, serviço Apache HTTP Server.

## Verificação do caminho DVWA
Foi feita uma requisição para:
```bash
curl -I http://192.168.56.101/dvwa/
```
O retorno informado foi HTTP 302 Found, com redirecionamento para `login.php`.

## Limitação
Apesar do redirecionamento, a página de login não foi carregada com sucesso no navegador. Por esse motivo, não foi realizado teste de força bruta no formulário web e não há resultado de autenticação a relatar.

## Mitigações
- Não expor painéis de teste ou administração à internet.
- Alterar credenciais padrão e usar senhas fortes.
- Implementar limitação de tentativas e monitoramento.
- Manter aplicações e dependências atualizadas.
