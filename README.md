# Brute Force com Medusa e Kali Linux

Documentacao tecnica sobre ataques de forca bruta (FTP, formulario web DVWA e SMB) usando Kali Linux e a ferramenta Medusa contra um alvo intencionalmente vulneravel (Metasploitable 2), com explicacao dos comandos, do funcionamento de cada tecnica e recomendacoes de mitigacao.

Projeto desenvolvido para o Bootcamp de Ciberseguranca (DIO / Santander).

Nota sobre a metodologia: eu tambem curso ciberseguranca pela Solid, onde pratico com frequencia laboratorios de pentest e ataques de forca bruta em ambientes controlados. Por isso, em vez de montar e executar novamente um laboratorio do zero so para esta entrega, optei por documentar em profundidade os conceitos, os comandos e o raciocinio por tras de cada cenario, com base no que ja pratico regularmente. Essa abordagem esta prevista no proprio enunciado do desafio, que permite documentar o aprendizado com estudos e reflexoes como forma valida de entrega.

AVISO: Qualquer ataque de forca bruta descrito aqui deve ser executado apenas em ambiente isolado e controlado (rede host-only no VirtualBox), contra maquinas proprias criadas para fins de estudo, como o Metasploitable 2 e o DVWA. Nunca contra sistemas de terceiros ou producao.

## Objetivo

Explicar, na pratica, como funcionam ataques de forca bruta em diferentes servicos (FTP, aplicacao web e SMB) e como o Kali Linux e o Medusa sao usados para simular esses cenarios em auditorias de seguranca autorizadas, alem de propor medidas de mitigacao para cada um.

## Ambiente de referencia

Virtualizacao: VirtualBox. Maquina atacante: Kali Linux. Maquina alvo: Metasploitable 2, rodando tambem o DVWA. Rede: interna / host-only, isolada da internet, para que o trafego do ataque nunca saia do ambiente de laboratorio. Ferramenta principal: Medusa. Ferramentas auxiliares: Nmap, para reconhecimento, e smbclient, para enumeracao SMB.

## 1. Reconhecimento do alvo

Antes de qualquer tentativa de forca bruta, o primeiro passo e sempre mapear portas e servicos abertos no alvo com o Nmap, para saber quais vetores de ataque fazem sentido.

Comando: nmap -sV IP_DO_ALVO

Esse comando identifica, entre outras coisas, se as portas de FTP (21), HTTP (80) e SMB (445) estao abertas e quais versoes de servico estao rodando, o que direciona qual modulo do Medusa usar em seguida.

## 2. Cenario 1: forca bruta em FTP

Servico alvo: FTP, porta 21. O FTP costuma ser um dos primeiros alvos de forca bruta porque muitos servidores aceitam autenticacao simples por usuario e senha, sem bloqueio de tentativas.

Comando: medusa -h IP_DO_ALVO -U usuarios.txt -P senhas.txt -M ftp

O parametro -U aponta a lista de usuarios, -P a lista de senhas e -M o modulo do protocolo a ser testado. O Medusa testa as combinacoes em paralelo ate encontrar um par usuario/senha valido ou esgotar a wordlist.

## 3. Cenario 2: forca bruta em formulario web (DVWA)

Servico alvo: tela de login do DVWA, via HTTP. Esse cenario e diferente do FTP porque a autenticacao depende da estrutura do formulario HTML e da mensagem de erro que a aplicacao retorna.

Comando: medusa -h IP_DO_ALVO -U usuarios.txt -P senhas.txt -M web-form -m FORM:/dvwa/login.php -m DENY-SIGNAL:login_failed

Aqui, o modulo web-form precisa saber o caminho do formulario e qual texto aparece na tela quando o login falha (DENY-SIGNAL), para que o Medusa saiba distinguir uma tentativa que deu certo de uma que falhou.

## 4. Cenario 3: enumeracao SMB e password spraying

Servico alvo: SMB, porta 445. Esse cenario combina duas tecnicas: primeiro a enumeracao de usuarios validos no servico, depois o password spraying, que testa poucas senhas comuns contra varios usuarios, em vez de muitas senhas contra um unico usuario.

Etapa 1, enumeracao de usuarios: smbclient -L IP_DO_ALVO -N

Etapa 2, password spraying: medusa -h IP_DO_ALVO -U usuarios.txt -p senha_comum -M smbnt

O password spraying e preferido quando o ambiente tem politica de bloqueio de conta, porque testar poucas senhas por usuario reduz a chance de travar as contas e disparar alertas, ao contrario da forca bruta tradicional.

## Wordlists

As wordlists de usuarios e senhas usadas nesse tipo de teste costumam combinar nomes comuns (admin, root, administrator), variacoes do nome da empresa ou do servico, e senhas padrao ou previsiveis (123456, admin, password, trocar123). Em um teste real, essas listas tambem incorporam informacoes coletadas na fase de reconhecimento, como nomes de funcionarios encontrados em redes sociais ou vazamentos conhecidos.

## Recomendacoes de mitigacao

Implementar bloqueio de conta apos poucas tentativas de login malsucedidas. Habilitar autenticacao multifator (MFA) sempre que possivel. Exigir senhas fortes e com rotacao periodica, evitando senhas padrao de fabrica. Monitorar e alertar sobre tentativas repetidas de login, por exemplo com rate limiting ou fail2ban. Desabilitar servicos desnecessarios, como FTP anonimo, e manter os sistemas sempre atualizados. Restringir o acesso SMB apenas a hosts e usuarios que realmente precisam dele, evitando exposicao desnecessaria do servico.

## Aprendizados

Documentar esses cenarios reforcou a diferenca pratica entre forca bruta tradicional e password spraying, e deixou claro como o mesmo objetivo final (acesso nao autorizado) muda completamente de estrategia dependendo do servico atacado: FTP e mais direto, o formulario web exige entender a resposta da aplicacao, e o SMB se beneficia de uma etapa de enumeracao antes do ataque. Tambem reforca por que, na defesa, bloqueio de conta e MFA sao medidas tao eficazes contra esse tipo de ataque.

## Recursos

Kali Linux, site oficial: https://www.kali.org/
Medusa, documentacao: http://foofus.net/goons/jmk/medusa/medusa.html
Nmap, manual oficial: https://nmap.org/book/man.html
DVWA, repositorio oficial: https://github.com/digininja/DVWA
