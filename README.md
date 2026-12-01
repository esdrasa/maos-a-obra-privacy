# Política de Privacidade — Mãos à Obra (GitHub Pages)

Página estática com a Política de Privacidade oficial do aplicativo Android **Mãos à Obra** (`com.maosaobra.app`), pronta para publicação no **GitHub Pages** e cadastro no **Google Play Console**.

## Antes de publicar (1 ajuste rápido)

Abra o arquivo `index.html`, vá até a seção **9. Contato** (próximo ao final) e substitua `SEU_EMAIL_DE_SUPORTE@exemplo.com` pelo e-mail de suporte que você cadastrou na sua conta do Google Play Console.

## Como subir para o GitHub Pages

1. Crie um repositório **público** no GitHub chamado **`maos-a-obra-privacy`** (em `https://github.com/new`).
2. Dentro desta pasta (`maos-a-obra-privacy`), execute:

```powershell
git add .
git commit -m "docs: adiciona politica de privacidade do app Maos a Obra"
git remote add origin https://github.com/esdrasa/maos-a-obra-privacy.git
git push -u origin main
```

3. No GitHub, abra o repositório `maos-a-obra-privacy` → **Settings** → **Pages**:
   - Em **Build and deployment** → **Source**: selecione **Deploy from a branch**.
   - Em **Branch**: selecione **`main`** e pasta **`/ (root)`**, depois clique em **Save**.
4. Aguarde ~1 minuto e acesse sua página pública:
   - **`https://esdrasa.github.io/maos-a-obra-privacy/`**
5. Cole essa URL no campo **Política de privacidade** do Google Play Console (**Conteúdo do app** → **Política de privacidade**).
