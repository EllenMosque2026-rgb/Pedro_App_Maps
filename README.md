# Pedro e o Mundo

Jogo infantil para aprender bandeiras, continentes e mapas.

## Gerar o APK (sem instalar nada no computador)
1. Crie um repositório novo no GitHub e suba todos os arquivos desta pasta (inclusive a pasta oculta `.github`).
2. No GitHub, abra a aba **Actions**. O workflow "Gerar APK" roda sozinho a cada envio (ou clique em **Run workflow**).
3. Quando ficar verde (uns 5 a 8 minutos), abra a execução e baixe **pedro-e-o-mundo-apk** em Artifacts.
4. Descompacte o zip, passe o `app-debug.apk` para o celular e abra o arquivo.
5. Se o Android pedir, permita "instalar apps de fontes desconhecidas".

## Alterar o jogo
Edite `www/index.html` e envie ao GitHub: um novo APK é gerado.
