# Auditoria de autenticação em laboratório: Medusa, Nmap e serviços vulneráveis

## 1. Objetivo

Este projeto apresenta uma atividade prática de estudos em cibersegurança, utilizando um laboratório virtual isolado para compreender a identificação de serviços e os riscos relacionados a tentativas de autenticação por força bruta.

## 2. Ambiente utilizado

- Sistema hospedeiro: Windows 11.
- Virtualização: Oracle VirtualBox 7.2.22.
- Máquina de testes: Kali Linux.
- Máquina vulnerável: Metasploitable 2.
- Ferramentas: Nmap, Medusa e FTP.
- Rede: Host-only, isolada da rede externa.

### Endereços IP utilizados

| Máquina | Endereço IP |
|---|---|
| Windows (adaptador Host-only) | 192.168.56.1 |
| Metasploitable 2 | 192.168.56.101 |
| Kali Linux | 192.168.56.102 |

## 3. Validação da conectividade

Foi realizado um teste de comunicação entre as máquinas virtuais utilizando o comando `ping`.

O resultado apresentou comunicação bem-sucedida, com 4 pacotes enviados e 4 recebidos, sem perda de pacotes.

## 4. Identificação de serviços com Nmap

Foi utilizado o Nmap para identificar serviços disponíveis na máquina Metasploitable 2.

Comando utilizado:

```bash
nmap -sV -p 21,139,445 192.168.56.101
```

Também foi realizada uma verificação do serviço HTTP:

```bash
nmap -sV -p 80 192.168.56.101
```

O serviço HTTP foi identificado na porta 80, utilizando Apache.

## 5. Teste de autenticação FTP com Medusa

Foi criada uma pequena lista de senhas para fins educacionais, contendo exemplos de senhas comuns e a credencial de laboratório.

O teste foi realizado com o seguinte comando:

```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/projeto-ciberseguranca/wordlists/senhas.txt -M ftp -t 1
```

O objetivo foi observar o funcionamento da ferramenta Medusa em um serviço FTP dentro de um ambiente controlado.

## 6. Análise SMB

Foi realizada uma tentativa de enumeração de usuários e compartilhamentos SMB utilizando o Nmap:

```bash
nmap -p 139,445 --script smb-enum-users,smb-enum-shares 192.168.56.101
```

A análise foi iniciada, porém os resultados não foram conclusivos. Portanto, não foi possível confirmar a enumeração de usuários ou realizar um teste de password spraying.

## 7. Análise HTTP e DVWA

Foi identificada a disponibilidade do serviço Apache na porta 80.

Também foi realizada uma requisição ao endereço:

```bash
curl -I http://192.168.56.101/dvwa/
```

O servidor retornou o código HTTP 302, indicando redirecionamento para a página de login.

Entretanto, não foi possível concluir a interação com o formulário DVWA pelo navegador. Por esse motivo, não foi realizado um teste de força bruta HTTP.

## 8. Medidas de prevenção

Algumas medidas que ajudam a reduzir os riscos de ataques de força bruta são:

- Utilizar senhas fortes e exclusivas.
- Implementar autenticação multifator (MFA).
- Limitar tentativas consecutivas de login.
- Monitorar registros de autenticação.
- Desativar serviços desnecessários.
- Manter sistemas e aplicações atualizados.

## 9. Conclusão

A atividade permitiu compreender, na prática, a configuração de um laboratório virtual isolado, a comunicação entre máquinas, a identificação de serviços com Nmap e o funcionamento da ferramenta Medusa em testes controlados.

Também foi possível observar limitações durante as análises SMB e HTTP, reforçando a importância de registrar resultados reais e não considerar testes inconclusivos como resultados confirmados.

O projeto contribuiu para o aprendizado de conceitos fundamentais de segurança da informação, análise de serviços e prevenção de tentativas indevidas de autenticação.

## 10. Aviso de uso

Todos os testes descritos foram realizados com finalidade educacional, em máquinas virtuais próprias e em ambiente isolado. Não devem ser executados contra sistemas ou serviços sem autorização.
