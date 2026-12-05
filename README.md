# WhatsApp → Watusi Automation

Projeto para iPhone sem jailbreak.

## Objetivo

Quando a automação pessoal do iOS detectar que o WhatsApp foi aberto, abrir o Watusi somente quando o controle estiver ligado.

- App monitorado: WhatsApp
- App de destino: Watusi
- Bundle ID: `com.fouadraheb.watusi`
- Estado persistente: `watusi_enabled` (Shortcuty Storage)

## Atalhos-fonte

- `shortcuts/Alternar-Watusi.shortcuty`: alterna o estado ligado/desligado.
- `shortcuts/Verificar-Watusi.shortcuty`: consulta o estado e abre o Watusi se estiver ligado.

## Compilar

O workflow `Build and sign Watusi shortcuts` valida, compila e assina os dois atalhos usando o segredo do repositório `SHORTCUTY_API_KEY`. O resultado é publicado como artefato do GitHub Actions chamado `Watusi-Shortcuts`.

Para executar manualmente: GitHub → Actions → Build and sign Watusi shortcuts → Run workflow.

## Configuração no iPhone

Depois de baixar e importar os dois arquivos:

1. Execute **Alternar Watusi** uma vez para ativar ou desativar a abertura automática.
2. Crie uma automação pessoal: **App → WhatsApp → Está aberto**.
3. Configure a automação para executar **Verificar Watusi**.
4. Ative a execução imediata/sem confirmação, se essa opção estiver disponível.

A automação do iOS não informa se o WhatsApp foi aberto pelo ícone ou por uma notificação. O controle apenas habilita ou bloqueia a abertura do Watusi.

## Estado da validação

Os fontes e o workflow foram adicionados ao repositório. A compilação e o teste no iPhone ainda precisam ser concluídos; não considerar os atalhos prontos até o workflow gerar os artefatos e o teste no dispositivo ser aprovado.
