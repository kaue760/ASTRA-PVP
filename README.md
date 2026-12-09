# ASTRA PVP — preparador de APK Android

Este repositório está preparado para receber o projeto-fonte em ZIP e tentar compilar um APK de teste usando GitHub Actions.

## Como enviar o ZIP pelo celular

1. Abra a aba **Releases**: https://github.com/kaue760/ASTRA-PVP/releases
2. Crie uma Release com a tag **source**.
3. Anexe o ZIP original com o nome exato **ASTRA-PVP-Launcher-Source.zip**.
4. Publique a Release.
5. Abra **Actions** → **Build ASTRA PVP APK from ZIP** → **Run workflow**.
6. Deixe a tag como **source** e execute.
7. Quando a execução terminar, abra-a e baixe o artefato **ASTRA-PVP-debug-APK**.

> Não envie o ZIP na aba Code como arquivo normal. O pacote tem cerca de 42 MB e o upload de arquivos pela interface web do GitHub tem limite de 25 MB. Use o anexo de uma Release.

## O que a automação faz

- Baixa o ZIP anexado à Release escolhida.
- Extrai o projeto Android em um ambiente temporário.
- Configura Java 17, Android SDK, NDK e CMake.
- Executa `./gradlew assembleDebug`.
- Disponibiliza o APK de depuração como artefato por 14 dias.

## Dados do servidor configurados no projeto

- Nome: ASTRA PVP
- Endereço: `179.198.105.167`
- Porta: `7594`

A configuração do endereço não confirma que o servidor esteja online nem que aceite esse cliente. É necessário testar a conexão no aparelho.

## Avisos importantes

- O fluxo de compilação foi preparado, mas ainda não foi executado com sucesso. A primeira execução pode revelar erros do projeto, dependências ou configuração Firebase.
- O resultado é um APK **debug**, para testes. Não é uma versão final assinada para publicação na Play Store.
- Este repositório é público. Uma Release e seus arquivos anexados também podem ficar públicos. **Não publique o ZIP original antes de revisar permissões, licenças e conteúdo incluído.**
- O código-fonte contém configuração Firebase. Revise o projeto Firebase e as regras antes de disponibilizar o aplicativo.
- Não reutilize chaves ou senhas de assinatura de terceiros. Gere uma chave própria quando houver autorização para distribuir o aplicativo.
- Verifique as licenças e autorizações do cliente SA-MP, bibliotecas, marcas e arquivos do GTA antes de modificar ou redistribuir o aplicativo.
