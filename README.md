# Vai Disparar?

Aplicação web (`www/index.html`) empacotada em Android com Capacitor.

## Compilar o APK
1. Cria um repositório no GitHub e envia estes ficheiros (branch `main`).
2. Vai ao separador **Actions** > **Compilar APK** > **Run workflow** (também corre sozinho a cada push).
3. No fim, abre a execução e descarrega o artefacto **Vai-Disparar-APK**.
4. Descomprime e instala `app-debug.apk` no telemóvel (permitir fontes desconhecidas).

## Alterar a app
Edita `www/index.html` e faz commit; o APK é recompilado automaticamente.

## Ícone
Os ficheiros em `assets/` (`icon-only.png`, `icon-foreground.png`, `icon-background.png`, 1024x1024) geram os ícones Android durante a compilação. Para mudar o ícone, substitui estes PNG mantendo os nomes.
