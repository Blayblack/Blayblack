[← Perfil](https://github.com/Blayblack) · [Todos os downloads](https://github.com/Blayblack/Blayblack/releases/tag/apps-2026.12) · [Quadro de projetos](https://github.com/users/Blayblack/projects/1)

# Projetos de Blayblack

[Porto](#porto) · [Lance](#lance) · [Pulso Mobile](#pulso-mobile-security) · [Pulso Desktop](#pulso-desktop) · [Flight Paradise](#flight-paradise-3d) · [Pulso Definitions](#pulso-malware-definitions)

## Como instalar

**Android** · Escolha o APK do aplicativo e abra-o em **Downloads**. Se o Android pedir permissão para instalar por essa fonte, autorize apenas se confiar na origem e revogue a permissão depois. As versões de 64 bits incluem ARM64 e x86-64. Se uma instalação anterior tiver assinatura diferente, preserve os dados antes de fazer qualquer mudança.

**Windows** · Leia as [limitações do instalador](#pulso-desktop). A primeira instalação precisa de internet para baixar o Python e as dependências. Mantenha as proteções do sistema ativas.

**Verificação** · Compare o SHA-256 do arquivo baixado com o valor correspondente em [SHA256SUMS.txt](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/SHA256SUMS.txt). No PowerShell, use `Get-FileHash .\PULSO_TI_Setup_6.0_Windows_x64.exe -Algorithm SHA256` na pasta de download. Se os valores forem diferentes, descarte o arquivo.

Os APKs tiveram a assinatura verificada. A instalação em aparelhos físicos ainda não foi validada nesta publicação. Os ZIPs com “Fontes” servem para recompilar os aplicativos.

## Porto

**[↓ Baixar Porto 1.0 para Android](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/Porto-1.0.apk)** · APK de 4,9 MiB · Android 9+

Criei o Porto para organizar os arquivos do meu servidor pelo celular. Ele permite abrir pastas compartilhadas, enviar arquivos e mover documentos sem passar pelo computador.

1. Conecte o celular à mesma rede de confiança do servidor e habilite o compartilhamento SMB.
2. Informe o endereço do servidor e toque em **Testar conexão**.
3. Use as credenciais do compartilhamento e toque em **Conectar**. As permissões de cada pasta são definidas no servidor.

[Código-fonte do Porto 1.0](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/Porto-1.0-Fontes.zip) · Inclui os scripts de compilação, os avisos de licença e os fontes da biblioteca jcifs-ng.

## Lance

**[↓ Baixar Lance 3.3 para Android](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/Lance-3.3.apk)** · APK de 81,6 MiB · Android 10+ de 64 bits

O Lance permite treinar offline e rever lances com o Stockfish 19. Reserve pelo menos 120 MB livres depois da instalação para os arquivos de análise.

Abra **Revisar partida → Colar PGN**, importe uma partida encerrada e toque em **Analisar**. A revisão dispensa captura de tela. Use a assistência apenas em treinos que a permitam.

[Código-fonte do Lance 3.3 e do Stockfish modificado](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/Lance-3.3-Fontes.zip) · GNU GPLv3 · Inclui a rede neural, as tabelas, as licenças e as instruções de compilação.

## Pulso Mobile Security

**[↓ Baixar Pulso Mobile 22 para Android](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/PulsoMobileSecurity22.apk)** · APK de 44,9 MiB · Android 10+ de 64 bits

**Prévia de depuração.** Abra **Antivírus** e escolha a verificação rápida para comparar os aplicativos visíveis com os indicadores locais. Confira se houve itens incompletos no relatório. A versão 22 usa armazenamento separado da versão 21.

A VPN automática usa servidores voluntários que podem registrar conexões. O e-mail temporário depende de um provedor externo. Evite dados sensíveis nesta versão e mantenha a proteção do dispositivo ativa.

## Pulso Desktop

**[↓ Baixar Pulso TI 6.0 para Windows](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/PULSO_TI_Setup_6.0_Windows_x64.exe)** · EXE de 9,8 MiB · Windows 10 ou 11 x64

**Prévia sem assinatura digital.** O instalador ainda não foi validado em um computador Windows. Se o sistema bloquear a instalação, mantenha as proteções ativas.

Feche a versão anterior, confira o hash e abra o instalador com acesso à internet. Após a instalação, entre em **Ferramentas → Central Pro** e execute o autodiagnóstico. O painel reúne inventário, diagnóstico de rede e comparação de arquivos. Os backups ZIP desta edição não têm criptografia.

## Flight Paradise 3D

**[↓ Baixar Flight Paradise 3D 0.1.0 para Android](https://github.com/Blayblack/Blayblack/releases/download/apps-2026.12/FlightParadise-0.1.0.apk)** · APK de 48,8 MiB · Android 7+ de 64 bits

Protótipo de voo em uma ilha com quatro aeronaves. Use o celular na horizontal, escolha o avião e a qualidade gráfica e toque em **Voar solo**. Use o acelerador e os controles de direção. **Cabine / Externa** alterna a câmera.

Para testar a rede local, conecte os dois aparelhos ao mesmo Wi-Fi de confiança. Em um deles, escolha **Criar host Wi-Fi**. No outro, digite o IP local do anfitrião e toque em **Entrar no host**. O modo usa UDP na porta 24567. O voo solo e a conexão entre duas instâncias foram testados no Godot, sem validação entre dois celulares.

## Pulso Malware Definitions

**[Abrir o repositório e a documentação](https://github.com/Blayblack/pulso-malware-definitions)** · Dados e automação

A base de indicadores SHA-256 do Pulso dispensa instalação separada. A sincronização depende da configuração do serviço. Confira a data da última atualização. Um arquivo sem correspondência ainda pode ser malicioso.

[Voltar ao índice](#projetos-de-blayblack) · [Ver todos os downloads](https://github.com/Blayblack/Blayblack/releases/tag/apps-2026.12)
