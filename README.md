# WhatsApp → Watusi Automation

Projeto para iPhone sem jailbreak.

## Objetivo

Quando a automação pessoal do iOS detectar que o WhatsApp foi aberto, abrir o Watusi somente quando um controle estiver ligado.

- App monitorado: WhatsApp
- App de destino: Watusi
- Bundle ID do destino: `com.fouadraheb.watusi`
- Controle lógico: `AbrirSegundoApp` (ligado/desligado)

## Limitação importante do iOS

O gatilho nativo **App → Está aberto** não informa se o WhatsApp foi aberto pelo ícone ou por uma notificação. Portanto, esta automação não diferencia a origem da abertura.

O controle liga/desliga apenas habilita ou bloqueia a abertura do Watusi.

## Estado do projeto

Este repositório é a base do projeto. Um arquivo `.shortcut` só deve ser publicado depois de validado com as ações nativas corretas e testado no iOS. Não distribuir atalhos apenas renomeando arquivos ou usando um plist incompleto.

## Instalação pretendida

1. Adicionar o atalho de controle ao iPhone.
2. Criar uma automação pessoal: **App → WhatsApp → Está aberto**.
3. Na automação, verificar o estado do controle.
4. Se estiver ligado, abrir Watusi; se estiver desligado, não fazer nada.

A criação/importação do atalho e a configuração da automação são etapas separadas: o iOS não permite que um atalho comum cadastre silenciosamente uma automação pessoal.