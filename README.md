# Copilot Harness - releases

Instaladores e metadados de atualização automática do Copilot Harness para Windows x64.

## Instalar

Baixe e execute o instalador da versão mais recente:

**[copilot-harness-setup.exe](https://github.com/actus7/copilot-harness-releases/releases/latest/download/copilot-harness-setup.exe)**

A instalação é por usuário (não pede administrador). O instalador ainda não tem assinatura de código, então o Windows
SmartScreen pode avisar "editor desconhecido": clique em **Mais informações** e depois em **Executar assim mesmo**.

Se o app Electron antigo estiver instalado, feche-o antes: o instalador remove o programa antigo e mantém os seus dados
em `%USERPROFILE%\.copilot-harness`.

## Atualizações

Depois de instalado, o app procura atualizações sozinho ao abrir e a cada 6 horas. Quando há uma versão nova, ele a
baixa e confere a assinatura em segundo plano e mostra **Instalar e reiniciar** na barra lateral.
