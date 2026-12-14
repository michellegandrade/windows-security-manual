# Manual de Segurança Básica do Windows

**Passo a passo para verificar se o seu computador está protegido contra invasões**

Autora: Michelle G. Andrade | GRC & Cybersecurity

## Para que serve este manual

Este guia ensina, de forma simples, como fazer uma verificação básica de segurança em um computador com Windows. Não é preciso ser técnico: basta seguir os passos na ordem.

É indicado para quem:

- recebe avisos estranhos na tela, como se alguém tentasse se conectar;
- acha que o computador está lento ou se comportando de um jeito diferente;
- quer apenas manter a máquina segura no dia a dia.

**Dica:** você não precisa terminar um passo para começar o próximo. A verificação de vírus, por exemplo, roda sozinha em segundo plano.

**Atenção:** se aparecer um aviso suspeito, não clique nele e não aceite nenhum pedido de conexão. Tire um print com **Windows + Shift + S** e analise com calma.

## Passo 1 – Fazer uma verificação completa de vírus

O Windows já vem com um antivírus gratuito, o Microsoft Defender. A verificação completa analisa todos os arquivos e programas da máquina.

1. Clique no botão **Iniciar** e digite **Segurança do Windows**. Abra o aplicativo.
2. Clique em **Proteção contra vírus e ameaças**.
3. Clique em **Opções de verificação**.
4. Marque **Verificação completa**.
5. Clique em **Verificar agora**.

A verificação pode levar de 20 minutos a algumas horas. Você pode continuar usando o computador normalmente.

**Resultado esperado:** a mensagem "Nenhuma ameaça atual". Se aparecer alguma ameaça, siga a recomendação do próprio Defender (normalmente, colocar em quarentena ou remover).

## Passo 2 – Conferir se o firewall está ligado

O firewall funciona como um porteiro: ele decide quem pode e quem não pode se conectar ao seu computador.

1. Ainda em **Segurança do Windows**, clique em **Firewall e proteção de rede**.
2. Você verá três tipos de rede: **Rede de domínio**, **Rede privada** e **Rede pública**.
3. Confira se as três aparecem com o firewall **ativado** (com um sinal verde).
4. Se alguma estiver desativada, clique nela e ligue o firewall.

## Passo 3 – Desligar o acesso remoto

A Área de Trabalho Remota permite que outra pessoa controle o seu computador pela internet. Se você não usa esse recurso, ele deve ficar desligado.

1. Clique em **Iniciar** e digite **Configurações**. Abra o aplicativo.
2. Clique em **Sistema**.
3. Role a tela e clique em **Área de Trabalho Remota**.
4. Confira se está **Desativada**. Se estiver ativada e você não usa, desligue.

## Passo 4 – Manter o Windows atualizado

As atualizações corrigem falhas de segurança que hackers poderiam explorar. Um sistema desatualizado é uma porta aberta.

1. Em **Configurações**, clique em **Windows Update**, no menu da esquerda.
2. Clique em **Verificar se há atualizações**.
3. Se aparecerem atualizações, deixe instalar.
4. Se o computador pedir para reiniciar, salve seus arquivos e reinicie.

## Passo 5 – Procurar programas de acesso remoto

Alguns programas permitem controlar o computador à distância. São úteis para suporte técnico, mas também são muito usados em golpes.

1. Em **Configurações**, clique em **Aplicativos** e depois em **Aplicativos instalados**.
2. Procure na lista nomes como:
   - AnyDesk
   - TeamViewer
   - Chrome Remote Desktop
   - UltraViewer
   - RustDesk
3. Se encontrar algum que você não instalou ou não usa, clique nos três pontinhos ao lado e escolha **Desinstalar**.

## Passo 6 – Revisar os programas que abrem junto com o computador

Programas maliciosos costumam se esconder entre os que abrem automaticamente quando o computador liga. Revisar essa lista também deixa a máquina mais rápida.

1. Aperte **Ctrl + Shift + Esc** para abrir o **Gerenciador de Tarefas**.
2. No menu da esquerda, clique em **Aplicativos de inicialização**.
3. Veja a lista e a coluna de status (**Habilitado** ou **Desabilitado**).

**Desativar aqui não apaga o programa.** Ele só deixa de abrir sozinho; você ainda pode abri-lo quando quiser.

**Exemplos que normalmente podem ser desativados:**

- atualizadores de programas (Adobe, Logitech e similares);
- avisos e utilitários do fabricante (HP, Dell, Lenovo);
- jogos e plataformas como Xbox ou Steam;
- navegadores e aplicativos de reunião que você não usa todo dia.

**Exemplos que é melhor deixar ativados:**

- itens de segurança do Windows;
- drivers de som e vídeo (Realtek, Intel);
- VPN;
- serviços de backup na nuvem (OneDrive, iCloud, Google Drive).

**Sinais de alerta:** nomes que você não reconhece, nomes genéricos (como "Update.exe") ou programas sem fabricante identificado. Esses devem ser investigados no Passo 7.

## Passo 7 – Investigar um programa suspeito

Antes de apagar qualquer coisa, descubra o que o programa é. Assim você não remove algo importante por engano.

**7.1 – Ver onde o programa está guardado**

1. No **Gerenciador de Tarefas**, em **Aplicativos de inicialização**, clique com o botão direito no programa.
2. Escolha **Abrir local do arquivo**.
3. Observe o caminho na barra de endereço. O nome da pasta costuma revelar de qual programa ele é.

Pastas como **AppData\Local** são usadas por muitos programas normais, mas também são um esconderijo comum de programas maliciosos.

**7.2 – Conferir a assinatura digital**

A assinatura digital funciona como o documento de identidade do programa: mostra qual empresa o criou.

1. Clique com o botão direito no arquivo e escolha **Propriedades**.
2. Abra a aba **Assinaturas Digitais**.
3. Veja o nome em **Nome do signatário**.

Se essa aba estiver vazia ou nem existir, o programa não tem assinatura. Isso não prova que é vírus, mas é motivo para atenção.

**7.3 – Desativar enquanto investiga**

1. Volte ao **Gerenciador de Tarefas**, em **Aplicativos de inicialização**.
2. Clique com o botão direito no programa e escolha **Desabilitar**.

**7.4 – Analisar o arquivo com o Defender**

1. Na pasta do programa, clique com o botão direito no arquivo.
2. Clique em **Mostrar mais opções**.
3. Escolha **Verificar com o Microsoft Defender**.

**7.5 – Pedir uma segunda opinião no VirusTotal**

O VirusTotal é um site gratuito que analisa um arquivo com dezenas de antivírus ao mesmo tempo.

1. Entre em **virustotal.com**.
2. Clique em **Choose file**.
3. Para chegar a pastas escondidas, clique na barra de endereço da janela, digite **%LOCALAPPDATA%** e aperte **Enter**.
4. Selecione o arquivo e clique em **Abrir**.
5. Veja o resultado, por exemplo "0/70" ou "3/70".

**Como interpretar:**

- **0 ou 1 antivírus acusando:** quase sempre é seguro ou um alarme falso.
- **Vários antivírus acusando:** trate como ameaça e remova o programa.

**Cuidado:** os arquivos enviados ao VirusTotal podem ficar visíveis para outras pessoas. Envie apenas arquivos de programas, nunca documentos pessoais ou de clientes.

**7.6 – Decidir**

- Se for seguro e você usa: pode reativar.
- Se for seguro mas você não usa: desinstale em **Aplicativos instalados**.
- Se for perigoso: desinstale e rode outra verificação completa (Passo 1).

## Passo 8 – Limpar as notificações do navegador

Muitos "alertas de invasão" que aparecem na tela são, na verdade, notificações de sites que ganharam permissão para mandar avisos. Eles costumam imitar mensagens de segurança para enganar.

**No Google Chrome:**

1. Na barra de endereço, digite **chrome://settings/content/notifications** e aperte **Enter**.
2. Veja a lista de sites que **podem enviar notificações**.
3. Mantenha apenas os que você conhece e usa, como e-mail, agenda ou ferramentas de reunião.
4. Para os desconhecidos, clique nos três pontinhos ao lado e escolha **Remover** ou **Bloquear**.

## Passo 9 – Revisar as extensões do navegador

Extensões são pequenos programas que rodam dentro do navegador. Algumas têm acesso a tudo o que você faz na internet.

1. Na barra de endereço do Chrome, digite **chrome://extensions** e aperte **Enter**.
2. Veja cada extensão instalada.
3. Para remover, clique em **Remover**.

**Exemplos de extensões que merecem atenção:**

- extensões que mexem com cookies ou senhas;
- aplicativos de terceiros para redes sociais (que pedem acesso à sua conta);
- tradutores ou conversores de PDF online, que podem enviar seus arquivos para servidores externos;
- extensões de provas online que você não usa mais;
- qualquer extensão que você não lembra de ter instalado.

**Exemplos que costumam ser seguros:** extensões oficiais de empresas conhecidas, como Google, Adobe, Microsoft ou o seu provedor de VPN.

**Atenção:** se você removeu uma extensão suspeita que mexia com cookies ou senhas, troque as senhas das contas mais importantes e ative a verificação em duas etapas.

## Resumo – Lista de verificação rápida

- [ ] Verificação completa de vírus feita, sem ameaças
- [ ] Firewall ativado nas três redes
- [ ] Área de Trabalho Remota desativada
- [ ] Windows atualizado
- [ ] Nenhum programa de acesso remoto desconhecido
- [ ] Programas de inicialização revisados
- [ ] Programas suspeitos investigados
- [ ] Notificações do navegador limpas
- [ ] Extensões do navegador revisadas

## Boas práticas para o dia a dia

- Repita esta verificação a cada três meses ou sempre que notar algo estranho.
- Instale programas apenas de sites oficiais.
- Desconfie de avisos na tela pedindo para clicar, ligar ou instalar algo com urgência.
- Use senhas diferentes para cada conta e ative a verificação em duas etapas.
- Mantenha backup dos arquivos importantes.
