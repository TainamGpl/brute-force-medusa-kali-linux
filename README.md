# Brute Force com Medusa e Kali Linux

Laboratorio pratico de ataques de forca bruta (FTP, formulario web DVWA e SMB) usando Kali Linux e a ferramenta Medusa contra uma maquina intencionalmente vulneravel (Metasploitable 2), com documentacao dos testes e recomendacoes de mitigacao.

Projeto desenvolvido para o Bootcamp de Ciberseguranca (DIO / Santander).

AVISO: Todos os testes foram realizados em ambiente isolado e controlado (rede host-only no VirtualBox), apenas contra maquinas proprias criadas para fins de estudo. Nenhum sistema de terceiros foi acessado.

## Objetivo

Compreender, na pratica, como funcionam ataques de forca bruta em diferentes servicos e aplicar o Kali Linux e o Medusa para simular esses cenarios, documentando processo, comandos, evidencias e medidas de mitigacao.

## Ambiente utilizado

Virtualizacao: VirtualBox. Maquina atacante: Kali Linux. Maquina alvo: Metasploitable 2. Rede: interna / host-only, isolada da internet. Ferramenta principal: Medusa. Ferramentas auxiliares: Nmap e smbclient.

## Estrutura do repositorio

O repositorio contem o arquivo README.md, a pasta wordlists com os arquivos usuarios.txt e senhas.txt, e opcionalmente uma pasta images com capturas de tela dos testes.

## 1. Reconhecimento do alvo

Antes de qualquer ataque, foi feita a varredura de portas e servicos com Nmap para identificar os alvos possiveis (FTP, HTTP, SMB).

Comando utilizado: nmap -sV IP_DO_ALVO

Resultado (preencher com a saida real do nmap apos executar o laboratorio).

## 2. Cenario 1: forca bruta em FTP

Servico alvo: FTP, porta 21. Wordlists utilizadas: wordlists/usuarios.txt e wordlists/senhas.txt.

Comando utilizado: medusa -h IP_DO_ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp

Resultado (preencher com a saida real do medusa e a combinacao valida encontrada).

## 3. Cenario 2: forca bruta em formulario web (DVWA)

Servico alvo: login do DVWA, via HTTP.

Comando utilizado: medusa -h IP_DO_ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form -m FORM:/dvwa/login.php -m DENY-SIGNAL:login_failed

Resultado (preencher com a saida real do ataque ao formulario web).

## 4. Cenario 3: enumeracao SMB e password spraying

Servico alvo: SMB, porta 445.

Etapa 1, enumeracao de usuarios: smbclient -L IP_DO_ALVO -N

Etapa 2, password spraying, poucas senhas comuns testadas contra varios usuarios: medusa -h IP_DO_ALVO -U wordlists/usuarios.txt -p senha_comum -M smbnt

Resultado (preencher com a saida real da enumeracao e do password spraying).

## Wordlists criadas

Explicar aqui como as wordlists de usuarios e senhas foram montadas, por exemplo nomes comuns, senhas padrao e combinacoes previsiveis como admin e 123456.

## Recomendacoes de mitigacao

Implementar bloqueio de conta apos varias tentativas de login malsucedidas. Habilitar autenticacao multifator (MFA). Exigir senhas fortes e com rotacao periodica. Monitorar e alertar sobre tentativas repetidas de login, por exemplo com rate limiting ou fail2ban. Desabilitar servicos desnecessarios, como FTP anonimo, e manter os sistemas atualizados. Restringir o acesso SMB apenas a hosts e usuarios que realmente precisam dele.

## Aprendizados

Escrever aqui uma reflexao pessoal sobre o que foi aprendido no laboratorio: conceitos de forca bruta, diferencas entre os servicos atacados e dificuldades encontradas.

## Recursos

Kali Linux, site oficial: https://www.kali.org/
Medusa, documentacao: http://foofus.net/goons/jmk/medusa/medusa.html
Nmap, manual oficial: https://nmap.org/book/man.html
DVWA, repositorio oficial: https://github.com/digininja/DVWA
