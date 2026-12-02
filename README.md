# Cabeceira App — Releases Oficiais

Repositório dedicado exclusivamente à distribuição das versões instaláveis (**APK Android**) do **Cabeceira App**. *(Sem código-fonte — apenas lançamentos oficiais.)*

---

## Como baixar ou atualizar no Android

1. Acesse a última versão publicada clicando abaixo:
   👉 **[Baixar Última Versão (Releases)](https://github.com/DevolperGdSL/app_cabeceira/releases/latest)**
2. Role até a seção **Assets** no final da página e toque no arquivo `.apk` (ex.: `cabeceira-v5.4.0.apk`).
3. Após o download concluir, abra o arquivo pela barra de notificações ou pelo aplicativo **Arquivos / Downloads** do celular.
4. Caso apareça um aviso de segurança (*"Por segurança, seu telefone não tem permissão para instalar apps desconhecidos desta fonte"*):
   - Toque em **Configurações** na janela do aviso.
   - Ative a opção **Permitir desta fonte**.
   - Volte e toque em **Instalar** (ou **Atualizar**).

> **Importante:** Ao atualizar o aplicativo, **não é necessário desinstalar** a versão antiga antes — basta instalar a nova por cima que seus dados e login serão mantidos.

---

## Como usar no iPhone (iOS) ou Computador

Para iPhone, iPad ou navegador no computador, acesse diretamente o aplicativo Web oficial (não precisa baixar APK):

- **Site Oficial:** https://api-cabeceira.web.app
- **Dica para iPhone (Safari):** abra o link acima, toque no ícone **Compartilhar** (quadrado com seta para cima) e escolha **Adicionar à Tela de Início** para usar como aplicativo.

---

## Recebimento de Notificações de Escalas

Para garantir que nenhuma escala ou aviso seja bloqueado por economia de bateria do celular:
1. Entre no aplicativo e acesse **Gerenciar** (ou o card inicial na **Home**).
2. Toque em **Vincular Telegram** e envie o código para o bot `@CabeceiraAppBot`.

---

## Nota sobre Distribuição

Este repositório funciona como canal temporário de distribuição de versões Android enquanto preparamos a publicação oficial do Cabeceira App na **Google Play Store**.

---

## Guia Rápido do Desenvolvedor (Como lançar uma nova versão aqui)

1. Gere o novo `.apk` no **EAS Build** (`eas build --platform android --profile preview`).
2. Baixe o `.apk` gerado e crie uma nova **Release** aqui em `DevolperGdSL/app_cabeceira` com a tag da versão (ex.: `v5.4.0`), anexando o arquivo `.apk` em **Assets**.
3. No **Cabeceira App** (conta `dev`), abra **Gerenciar → Painel Dev → Versionamento do App**:
   - Informe a **Versão Atual Disponível** (ex.: `5.4.0`) e a **Versão Mínima Obrigatória**.
   - Cole o link direto do `.apk` (ou mantenha `https://github.com/DevolperGdSL/app_cabeceira/releases/latest`).
   - Liste as novidades da versão e clique em **Salvar Versão no Firebase**.
