# Análise SMB

## Alvo
Metasploitable 2: `192.168.56.101`, em rede virtual isolada.

## Comando de enumeração tentado
```bash
nmap -p 139,445 --script smb-enum-users,smb-enum-shares 192.168.56.101
```

Também foi consultada a lista de módulos do Medusa para verificar suporte a SMB.

## Resultado e limitações
A execução dos comandos foi tentada, mas a saída detalhada não foi preservada. Assim, não há confirmação documentada de nomes de usuários, compartilhamentos, módulo SMB disponível ou password spraying concluído. A etapa é classificada como tentativa inconclusiva.

## Mitigações
- Desabilitar SMB quando não for necessário.
- Restringir o acesso às portas 139 e 445.
- Remover contas e compartilhamentos desnecessários.
- Aplicar senhas fortes e monitorar falhas de autenticação.
