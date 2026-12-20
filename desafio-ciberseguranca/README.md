# Segurança da Autenticação em Laboratório - Desafio DIO

Projeto desenvolvido para o desafio prático da DIO utilizando Kali Linux, Metasploitable 2 e estudo da ferramenta Medusa. Seguindo a modalidade flexível proposta no enunciado, o foco deste repositório é documentar a montagem do ambiente isolado, o reconhecimento de serviços em rede, a análise de registros de autenticação, a verificação de políticas de senha, os exemplos de comandos para testes com listas de palavras e as medidas de prevenção recomendadas.

## 1. Ambiente do Laboratório

- VirtualBox: virtualização e isolamento em rede local (Host-only)
- Kali Linux: máquina de análise e reconhecimento (IP 192.168.56.102, máscara 255.255.255.0)
- Metasploitable 2: alvo educacional vulnerável (IP 192.168.56.101, máscara 255.255.255.0)
- Medusa 2.3: ferramenta de auditoria de credenciais (instalada e estudada)
- DVWA: aplicação web vulnerável para estudo de autenticação

A rede Host-only do VirtualBox garante que as duas máquinas se comuniquem apenas entre si e com o computador hospedeiro, mantendo o ambiente vulnerável isolado da internet e da rede física.

## 2. Configuração de Rede e Conectividade

O primeiro passo foi confirmar que ambas as máquinas virtuais estavam na mesma rede (192.168.56.0/24) usando `ip a` no Kali Linux e `ifconfig` no Metasploitable 2:

```bash
# No Kali Linux
ip a

# No Metasploitable 2
ifconfig
```

![Endereço IPv4 do Kali Linux](evidencias/01-ip-kali.webp)

![Endereço IPv4 do Metasploitable 2](evidencias/02-ip-metasploitable.png)

Em seguida, validei a comunicação entre as máquinas com um teste de conectividade (`ping`):

```bash
ping -c 4 192.168.56.101
```

Resultado obtido:
- Pacotes enviados / recebidos: 4 / 4
- Perda de pacotes: 0%
- Latência (mínima / média / máxima): 1,025 ms / 1,440 ms / 2,222 ms

![Teste de conectividade](evidencias/03-conectividade.webp)

## 3. Identificação de Serviços e Processos

Com a rede funcionando, verifiquei quais serviços estavam ativos e aguardando conexões (`LISTEN`) usando o `netstat`:

```bash
# Lista portas TCP e UDP abertas sem resolver nomes
netstat -tuln

# Inclui o número do processo e o nome do programa responsável por cada porta
netstat -tulnp
```

![Serviços em escuta, parte 1](evidencias/04-portas-parte-1.png)

![Serviços em escuta, parte 2](evidencias/05-portas-parte-2.png)

![Identificação de processos](evidencias/06-processos.png)

Entre os serviços observados estão FTP, HTTP e SMB, que correspondem aos cenários abordados no desafio. Mapear essas portas é essencial tanto para identificar possíveis pontos de ataque quanto para saber o que precisa ser desativado ou protegido em um servidor real.

## 4. Verificação do DVWA e do Medusa

No Kali Linux, acessei a página inicial do Metasploitable 2 e a tela de entrada do DVWA pelo navegador. Durante a inspeção, foi possível observar dois pontos importantes de segurança:
- O acesso ocorria via HTTP (sem criptografia HTTPS), o que expõe usuário e senha em texto simples na rede.
- A própria tela inicial do ambiente de estudo exibe credenciais de fábrica (não reproduzidas aqui), reforçando o risco de manter senhas padrão em sistemas reais.

![Página inicial do Metasploitable 2 via HTTP](evidencias/11-metasploitable-web.png)

![Tela de entrada do DVWA](evidencias/12-dvwa-login.png)

Também confirmei que o Medusa 2.3 já vem instalado no Kali Linux para testes de autenticação:

```bash
which medusa
medusa -h
```

![Verificação do Medusa 2.3 no Kali Linux](evidencias/10-medusa-instalacao.png)

## 5. Análise de Registros e Política de Senhas

Para entender o lado defensivo (como um administrador enxerga tentativas de acesso), analisei os registros de autenticação no arquivo `/var/log/auth.log`:

```bash
sudo tail -n 30 /var/log/auth.log
```

Nos registros capturados foi possível identificar:
- Falhas de autenticação e tentativas com usuário inexistente;
- Sessões de acesso concluídas com sucesso;
- Abertura e encerramento de sessões administrativas via `sudo`;
- Mensagem de conflito de endereço ou porta no serviço SSH.

![Eventos de falha e sucesso de autenticação](evidencias/07-falha-autenticacao.png)

![Eventos administrativos e de serviços](evidencias/08-eventos-administrativos.png)

Também consultei os parâmetros de validade e tamanho de senha no arquivo `/etc/login.defs`:

```bash
grep ^PASS_ /etc/login.defs
```

Valores encontrados:
- PASS_MAX_DAYS: 99999 (praticamente sem expiração configurada)
- PASS_MIN_DAYS: 0 (permite alterar a senha a qualquer momento)
- PASS_WARN_AGE: 7 (avisa 7 dias antes do vencimento)
- PASS_MIN_LEN: comentado (não define tamanho mínimo por este arquivo)
- PASS_MAX_LEN: comentado (não define tamanho máximo por este arquivo)

![Configurações de validade de senhas](evidencias/09-politica-senhas.png)

Vale destacar que no Linux moderno o `/etc/login.defs` não atua sozinho: módulos de autenticação do sistema (PAM) costumam controlar complexidade, bloqueio por tentativas e tamanho mínimo de senha.

## 6. Exemplos de Listas e Comandos no Medusa

Como parte do estudo prático dos cenários do desafio, foram preparadas duas listas simples de exemplo em `wordlists/usuarios.txt` e `wordlists/senhas.txt`, além da estrutura dos comandos do Medusa para cada serviço:

Principais opções do Medusa:
- `-h`: endereço IP do alvo (192.168.56.101)
- `-u` ou `-U`: usuário único (`-u`) ou arquivo com lista de usuários (`-U`)
- `-p` ou `-P`: senha única (`-p`) ou arquivo com lista de senhas (`-P`)
- `-M`: módulo do protocolo ou serviço testado (`ftp`, `web-form`, `smbnt`)
- `-t`: quantidade de conexões simultâneas

Cenário 1 - Força bruta em FTP (testa todas as combinações entre as listas de usuários e senhas):

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

Cenário 2 - Automação em formulário web no DVWA (envia requisições para a página de entrada e verifica a mensagem de erro para identificar falha):

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form -m FORM:"/dvwa/login.php" -m DENY-SIGNAL:"Login failed" -m FORM-DATA:"post?username=&password=&Login=Login" -t 4
```

Cenário 3 - Pulverização de senhas em SMB (testa uma única senha comum contra vários usuários para evitar bloqueio de conta):

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -p "123456" -M smbnt -t 2
```

## 7. Medidas de Prevenção

Com base nos serviços observados no laboratório, as principais proteções recomendadas são:
- FTP: substituir por SFTP ou FTPS, desativar acesso anônimo e remover credenciais de fábrica.
- Aplicações web: forçar HTTPS, limitar tentativas seguidas de acesso, usar autenticação em dois fatores (MFA) e exibir mensagens de erro genéricas para não revelar quais usuários existem.
- SMB: desativar versões antigas do protocolo (como SMBv1), restringir o acesso pela rede e aplicar o princípio do menor privilégio nos compartilhamentos.
- Senhas e PAM: exigir senhas longas e únicas, configurar bloqueio temporário após falhas repetidas e evitar reutilização de senhas.
- Monitoramento: revisar periodicamente os registros (`/var/log/auth.log`) e criar alertas para picos de falhas de acesso.

## 8. Reflexões e Aprendizados

Montar o laboratório do zero ajudou a conectar conceitos de Redes de Computadores com Segurança da Informação na prática. Configurar a rede isolada deixou claro como separar ambientes de teste com segurança antes de interagir com máquinas vulneráveis.

Além disso, observar as portas abertas com `netstat` e cruzar com o `/var/log/auth.log` mostrou que segurança não é apenas rodar ferramentas de ataque: entender quais serviços estão expostos, como o sistema registra eventos de falha e onde ficam as políticas de senha permite enxergar exatamente o que uma equipe de defesa precisa monitorar e proteger.

## 9. Referências

- DIO: material e enunciado do desafio Criando um Ataque Brute Force de senhas com Medusa e Kali Linux.
- OWASP: guia de boas práticas de autenticação (Authentication Cheat Sheet).
- OWASP: guia de prevenção contra preenchimento de credenciais (Credential Stuffing Prevention).
- Medusa: documentação oficial da ferramenta.
